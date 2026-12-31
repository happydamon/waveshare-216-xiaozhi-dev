# 模块 2：RTOS、内存红线与音频焦点规范

> 遵循本模块可杜绝 90% 的 ESP32-S3 重启、堆耗尽、看门狗复位与语音卡顿/抢占崩溃。

---

## 1. 分区表与 `sdkconfig` 基线（已验证）

### 分区表（`partitions/v2/16m.csv`，16MB Flash）
```csv
nvs,      data, nvs,     0x9000,    0x4000,
otadata,  data, ota,     0xd000,    0x2000,
phy_init, data, phy,     0xf000,    0x1000,
ota_0,    app,  ota_0,   0x20000,   0x3f0000,
ota_1,    app,  ota_1,   ,          0x3f0000,
assets,   data, spiffs,  0x800000,  8M
```
- **App 红线**：单槽 `ota_0 = 0x3f0000`（3,932,160 B），目标控制在 `≤ 85%`（约 3.3MB 内），避免后续加资源爆槽。

### 关键 `sdkconfig.defaults` / `sdkconfig.defaults.esp32s3` 项
- `CONFIG_ESP_DEFAULT_CPU_FREQ_MHZ_240=y`
- `CONFIG_SPIRAM=y` + `CONFIG_SPIRAM_MODE_OCT=y` + `CONFIG_SPIRAM_SPEED_80M=y`
- `CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL=1024`（>1KB 自动优先走 PSRAM）
- `CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=102400`（强制给内部 SRAM 保留 100KB 给 Wi-Fi/DMA/WakeNet）
- `CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y`（TLS 缓冲区挪到 PSRAM）
- `CONFIG_LV_USE_BUILTIN_MALLOC=y` + `CONFIG_LV_MEM_SIZE_KILOBYTES=1024`（8MB PSRAM 板 `lcd_display.cc` 会追加 2.5MB PSRAM 池 + 2MB 图像缓存）
- `CONFIG_COMPILER_CXX_EXCEPTIONS=n`、`CONFIG_COMPILER_CXX_RTTI=n`、`CONFIG_ESP_TASK_WDT_TIMEOUT_S=10`

---

## 2. 内部 SRAM vs 8MB OPI PSRAM 分配红线

| 内存区域 | 强制放入对象 | 严禁放入对象 |
| :--- | :--- | :--- |
| **内部 SRAM** (`MALLOC_CAP_INTERNAL \| MALLOC_CAP_DMA`) | SPI/I2S DMA 描述符、Ping-Pong 16 行刷屏条带（`2×15.36KB`）、高频 RTOS 任务栈、音频 AFE/WakeNet 核心缓冲 | 480×480 整帧画布（460KB）、精灵图库、长字符串/HTML、大 JSON |
| **8MB OPI PSRAM** (`MALLOC_CAP_SPIRAM \| MALLOC_CAP_8BIT`) | 离屏 RGB565 双帧缓冲（`2×460.8KB`）、预烘焙精灵图/字形缓存、原子截屏临时快照、LVGL 图像缓存、长配置 JSON | DMA 源缓冲直传（必须经内部 DMA 条带中转，否则 QSPI 带宽暴跌或分配失败） |

### 栈帧与堆安全红线
- 工程开启 `-Werror=frame-larger-than=1536`：**任何函数内禁止声明 > 1KB 的局部数组/结构体**（大数组改放类成员或 PSRAM）。
- 播放动态合成 PCM 等瞬时分配前，先检查 `heap_caps_get_largest_free_block(MALLOC_CAP_8BIT)`，余量不足宁可丢弃本次音效，绝不 OOM abort。

---

## 3. 双核亲和力与任务优先级模板

| 核心 | 任务 | 推荐栈 / 优先级 | 职责与通信 |
| :--- | :--- | :--- | :--- |
| **Core 0** | Wi-Fi / LwIP / WebSocket / Opus / `Application` | 系统默认 | 网络、语音编解码、小智状态机 |
| **Core 0** | `esp_http_server` (局域网后台) | `6144` / 默认 | `config.core_id = 0`, `lru_purge_enable = true` |
| **Core 0** | 独立传感器任务 (`sensor_task`) | `4096` / **prio 2** | 100Hz 加 `I2cBusGuard` 串行读 IMU/触摸/电量，写双缓冲原子快照 + 16 槽 SPSC 触摸环形队列 |
| **Core 1** | QSPI 刷屏任务 (`present_task`) | `4096` / **prio 7** | 独占 QSPI DMA 刷屏（使用离屏直绘管线时） |
| **Core 1** | UI / 物理渲染任务 (`render_task`) 或 LVGL Port | `8192` / **prio 5**（LVGL 默认 prio 1, Core 1） | 零 I2C；读原子快照步进与渲染；应用状态变更通过 `PostAction()` 或 `Application::Schedule()` 跨核投递 |

### 看门狗、计时精度与语音期防卡顿
- **所有倒计时/秒表/番茄钟/沙漏必须用 64 位挂钟时间 `esp_timer_get_time()` 计算流逝时长**，严禁靠每帧累加 `dt` 计时（帧率波动会导致走时明显偏慢）。
- Core 1 满载循环若连续 > `250ms` 未阻塞在信号量上，必须主动 `vTaskDelay(1)` 喂 `IDLE1` 看门狗。
- 小智处于 `kDeviceStateSpeaking` 播报期时，Core 1 渲染可轻微限帧至 ~25FPS（每帧末尾留 `4~12ms` 喘息），防止内存总线争抢导致 Opus 解码卡音。
- 若使用离线唤醒，监听态连续静音超过 `4s` 建议主动退出监听（原版 `xiaozhi-esp32` 可调 `Application::StopListening()`，或新增轻量的 `ExitListeningNow()` 辅助方法），避免设备长期卡在 Listening 状态耗电与静音本地音效。

---

## 4. 音频焦点与防冲突规则

### 铁律
1. **严禁直接操作 ES8311 / I2S**：所有自定义提示音/短音效必须经 `AudioService` 播放（原版 `xiaozhi-esp32` 自带 `AudioService::PlaySound(ogg)`；若需程序化合成 PCM 短音效，在 `AudioService` 中新增 `PlayPcm(std::vector<int16_t>&&)` 入队播放，并严格按 `codec->output_sample_rate()` 即 24000Hz 合成）。
2. **强制让行态**：当 `Application::GetDeviceState()` 为以下状态时，**所有本地音效必须立即静默返回**：
   - `kDeviceStateListening`（录音中，避免自激干扰识别）
   - `kDeviceStateAudioTesting` / `kDeviceStateConnecting`
3. **播报态（`kDeviceStateSpeaking` / `kDeviceStateNotifying`）二选一策略**：
   - **默认保守模式（零改动核心）**：播报态与 `!IsPlaybackIdle()` 时本地音效自动静音让行，100% 不干扰 TTS。
   - **游戏交互混音模式（已验证）**：若产品需要“边聊边玩保留点击音效”，在 `AudioService::AudioOutputTask()` 调用 `codec_->OutputData(task.pcm)` 前加入 `sfx_mix_mutex_` 保护的原地饱和叠混（`<40µs`/帧），并将交互音效衰减至 `65%`；连续环境白噪（雨声/流沙）在播报态仍强制静音。
4. **节流防拥塞**：交互短音效最小触发间隔 `≥ 16ms`，环境音 `≥ 180ms`，防高频连点塞爆播放队列。

---

## 5. 页面生命周期与显示所有权切换

### 若使用 LVGL 页面栈（星期八 / 浮光节令实测最佳实践）
- **独立覆盖层防穿透 & 防原生手势抢占**：在 `lv_screen_active()` 上建全屏 `pages_layer_` 时必须同时设置：
  - `lv_obj_add_flag(layer, LV_OBJ_FLAG_CLICKABLE)`（拦住触摸不穿透到底层小智界面）；
  - `lv_obj_clear_flag(layer, LV_OBJ_FLAG_GESTURE_BUBBLE)`（LVGL 9 默认冒泡手势，不清除会被 screen 原生手势抢走）。
- **页面切换单帧直切，禁用 480×480 整屏滑入动画**：整屏滑入会在 150ms 内触发 5~8 次整屏 QSPI/PSRAM 重绘，拖慢响应并与语音抢带宽；单帧直切最干脆。
- **继承小智自带中文字体**：在 `CustomLcdDisplay::SetupUI()` 中通过 `lv_obj_get_style_text_font(status_label_, LV_PART_MAIN)` 直接复用内置中文字体，避免重复编入几 MB 字体爆 Flash。
- **彻底销毁非活跃重页 & 禁父滚动**：切离页面时 `lv_timer_delete()` + `lv_anim_delete(obj, nullptr)` + 销毁临时重页容器（如画布/游戏页），在游戏/手绘/滑块页务必 `lv_obj_clear_flag(page, LV_OBJ_FLAG_SCROLLABLE)`。
- **LVGL 动效语音态降频（浮光节令实测）**：若在 LVGL 上跑全息/粒子定时器动画，Idle 态 `20ms`（50FPS），一旦进入 `Listening / Speaking` 语音态立即切换为 `67ms`（~15FPS），保证语音流畅零卡顿。

### 若使用离屏直绘接管屏幕（与小智 LVGL 共存）
- 仅在 `kDeviceStateWifiConfiguring`、`kDeviceStateUpgrading`、`kDeviceStateAudioTesting`，或 `kDeviceStateActivating && app.HasActivationCodeToShow()` 时将屏幕交还给小智 LVGL；平时在 `CustomLcdDisplay` 覆写 `UpdateStatusBar/SetStatus/SetChatMessage/ShowNotification/SetEmotion` 早退，并暂停 `lv_display_get_refr_timer()`，**杜绝小智静默检查更新或弹字幕时把自绘画面冲白**。
- 所有自定义页面统一实现 `onEnter()` / `onUpdate()` / `onTouch()` / `onRender()` / `onExit()`；`onExit()` 必须停止麦克风监听（如吹气检测 `EnableMicMonitor(false)`）并释放瞬时缓冲。
