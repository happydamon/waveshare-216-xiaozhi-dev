# 模块 3：480×480 方屏 60FPS 渲染与防撕裂规范

> 480×480 RGB565 单帧 = **460,800 字节（~450KB）**。在 ESP32-S3 OPI PSRAM（实测持续读写约 35~50MB/s）与 80MHz QSPI（理论 40MB/s，单帧传输 ~12~19ms）下，任何逐像素重计算都会瞬间把帧率拖垮至 <15FPS。

---

## 1. 性能红线（严禁触碰）

1. **严禁逐像素浮点运算**：480×480 循环内禁止调用 `sqrtf`、`sinf`、`cosf`、`powf`、`atan2f`、`expf` 或浮点除法。需要圆形/光晕/渐变时，改用整数扫描线跨度、启动期烘焙 LUT/Sprite，或仅在 1~2px 抗锯齿边界做一次边界计算。
2. **严禁每帧大面积全屏半透明叠加（Additive Glow / Alpha Blend）**：每读-改-写 1 遍 480×480 PSRAM 画布消耗 ~0.92MB 带宽；每帧全屏叠 3 层半透明就会直接掉帧。
3. **严禁全屏清屏重绘静态区域**：
   - **LVGL 路线**：优先使用 LVGL 局部脏矩形（只更新变化的数字/进度/滑块对象），避免每帧 `lv_obj_invalidate(lv_screen_active())`。
   - **离屏自绘路线**：纯黑背景用 `memset` 极速清屏（仅清脏区更佳）；复杂图标/发光球体/粒子在启动时**一次性烘焙进 PSRAM Sprite Bank**，运行时仅做定点 5-bit 整数 RGB565 混合或直拷。
4. **严禁单 DMA 条带旋转直传**：单条内部 SRAM 缓冲在 `esp_lcd_panel_draw_bitmap` 异步 DMA 尚未发送完时被下一条 CPU 旋转覆写，会在 AMOLED 上产生**明显黑色水平撕裂横条**！

---

## 2. 两条已验证高帧管线选型

### 路线 A：LVGL 9.2 局部刷新（适合表盘、工具、卡片、仪表、轻交互；星期八 & 浮光节令验证）
- 保持 `SpiLcdDisplay` 默认小条带内部 DMA 缓冲 + LVGL 9.2 内置 PSRAM TLSF 池。
- 必挂 CO5300 2 像素对齐回调 `rounder_event_cb`；需要旋转时直接走 CO5300 + CST9217 硬件零 CPU 旋转（见模块 1）。
- **零模糊阴影（`shadow_width = 0`）、零毛玻璃滤镜、禁整屏滑入切页动画**；渐变背景采用 **8×8 Bayer 有序抖动 8×480 RGB565 静态平铺图（仅占 7.5KB）** 彻底消除 16 位色带（星期八实测）。
- 如需局部绘图/写字/粒子舞台（`lv_canvas`）：像素缓冲优先从 `MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT` 分配，并用编译期预混合 RGB565 调色板实现零除法像素写入（星期八 `hanzi_canvas.cc` 实测）。

### 路线 B：PSRAM 双帧缓冲 + Ping-Pong 16 行内部 DMA 条带（适合 45~60FPS 物理/街机游戏）
已在本板实机验证稳定零撕裂、零黑条（全屏含 90° 旋转刷屏 ~19ms，零旋转 ~12ms）：

1. **SPI2 初始化钉在 Core 1 且不加 `ESP_INTR_FLAG_IRAM`**：
   - `pclk_hz = 80 * 1000 * 1000`（80MHz QSPI），`trans_queue_depth = 2`，`flags = SPICOMMON_BUSFLAG_QUAD`。
   - `max_transfer_sz = 480 * 16 * sizeof(uint16_t)`（15,360 B，整屏恰好 30 条）。
   - **致命防坑**：严禁设置 `ESP_INTR_FLAG_IRAM`！`esp_lcd_panel_io_spi` 的发送完成回调位于 Flash，开启 IRAM 中断后一调用 `nvs_commit()` 就会 Cache-Disabled Panic 崩溃。
2. **双 PSRAM 帧缓冲 + Ping-Pong 双内部 DMA 条带**：
   ```cpp
   // 2 块 480x480 RGB565(Big-Endian) 帧缓冲放 PSRAM (64B 对齐)
   fb_[i] = (uint16_t*)heap_caps_aligned_alloc(64, 480 * 480 * 2, MALLOC_CAP_SPIRAM | MALLOC_CAP_8BIT);
   // 2 条 480x16 内部 DMA SRAM 条带 (2 x 15.36KB，降级备选 2 x 8 行)
   dma_strip_[i] = (uint16_t*)heap_caps_aligned_alloc(32, 480 * 16 * 2, MALLOC_CAP_DMA | MALLOC_CAP_INTERNAL);
   ```
3. **双任务流水线重叠（Core 1）**：
   - `render_task`（prio 5）绘制 `fb_[back]`，同时 `present_task`（prio 7）交替使用 `dma_strip_[0]` / `dma_strip_[1]` 旋转并调用 `esp_lcd_panel_draw_bitmap` 发送 `fb_[front]`。
   - 两个任务通过 `blit_ready_sem_` + `blit_done_sem_` 同步翻转，CPU 渲染与 QSPI DMA 并行执行。
4. **高速 5-bit RGB565 整数混合（无浮点、无跨通道借位下溢）**：
   ```cpp
   // a5 ∈ [0..32]，src/dst 为原生小端 RGB565（写入 CO5300 前做高低字节交换）
   // 注意：必须用加法形式 s*a5 + d*(32-a5)，禁止写成 (s-d)*a5 否则暗色盖亮色会跨通道借位偏色！
   static inline uint16_t Blend565(uint16_t dst, uint16_t src, uint32_t a5) {
       uint32_t s = (src | (static_cast<uint32_t>(src) << 16)) & 0x07E0F81FU;
       uint32_t d = (dst | (static_cast<uint32_t>(dst) << 16)) & 0x07E0F81FU;
       uint32_t r = (((s * a5) + (d * (32u - a5))) >> 5) & 0x07E0F81FU;
       return static_cast<uint16_t>(r | (r >> 16));
   }
   ```

---

## 3. 标配可开关性能监视条（新功能验收必带）

任何新固件必须预留可开关（默认关闭，NVS 保存，网页/设置可一键开启）的轻量性能调试浮标与接口：
- **屏幕角落显示**：`FPS`（0.5s 滑动窗口，≥45 绿色 / 30~44 黄色 / <30 红色），可扩展显示 `render_ms` 与 `blit_ms`。
- **HTTP `/api/config` 暴露字段**：`fps`、`render_ms`、`blit_ms`，便于电脑端自动化验收而无需遮挡画面。
- **验收目标**：
  - 静态/仪表/卡片页：`render_ms < 6ms`，交互流畅无掉帧；
  - 物理/街机全屏动画：`render_ms < 14ms`，满载实机稳定 `≥ 45 FPS`（小智 TTS 播报期间允许主动限帧至 `~25 FPS` 保音频流畅）。
