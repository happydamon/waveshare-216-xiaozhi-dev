---
name: waveshare-216-xiaozhi-dev
description: >-
  Development playbook, verified pinout, RTOS/memory/audio guardrails, 480x480 AMOLED
  60FPS rendering rules, UI design system, and optional Xiaozhi MCP + embedded Web UI
  templates for custom firmware on Waveshare ESP32-S3-Touch-AMOLED-2.16 (480x480),
  supporting both xiaozhi-esp32 derivatives and standalone ESP-IDF v6.x projects. Use
  whenever creating, refactoring, or debugging any firmware, UI, game, sensor feature,
  MCP tool, or local Web config page targeting Waveshare ESP32-S3-Touch-AMOLED-2.16.
---

# Waveshare ESP32-S3-Touch-AMOLED-2.16 × 小智 AI 二次开发规范

本 Skill 沉淀自微雪 `ESP32-S3-Touch-AMOLED-2.16`（480×480 圆角方屏，16MB Flash / 8MB Octal PSRAM）+ `xiaozhi-esp32`（ESP-IDF v6.0.1+/v6.1）上 **3 款已实机量产验证固件**的真实经验：**星期八**（LVGL 9 暖调纸感卡片与多应用）、**浮光节令**（硬件零 CPU 旋转/镜像、PCF85063 RTC、3D 全息粒子与语音降频）、**微趣匣 EggoBox**（100Hz 六轴重力、双核 60FPS Ping-Pong DMA、实时音效混音与网页工坊）。**所有规则均为已验证硬性约束，禁止凭空猜引脚、禁止跳过验证堆砌半成品。**

## 适用模式自动分流（先判断工程类型）

- **模式 A：微雪 2.16 + `xiaozhi-esp32` 二次开发**：全套模块 1~5 全部适用，严格复用工程现有 `main/boards/waveshare/esp32-s3-touch-amoled-2.16/`、`AudioService` 与 `McpServer`。
- **模式 B：纯微雪 2.16 独立 ESP-IDF 固件（不含小智）**：
  - 直接复用模块 1（完整引脚/I2C 锁/QMI8658/CO5300/AXP2101/PCF85063）、模块 2（SRAM/PSRAM/双核亲和力/看门狗，跳过 `AudioService` 音频焦点段）、模块 3（480×480 高帧渲染与 Ping-Pong DMA）、模块 4（视觉规范与圆角安全区）、以及模块 5 中的局域网 Web 工坊与 NVS 模板（跳过 MCP 段）。
  - 独立固件若使用 ESP-IDF 标准 SNTP 校时，需按常规设置 `setenv("TZ", "CST-8", 1); tzset();`（详见模块 1 第 4 节）。

## 按需加载参考文档（Progressive Disclosure）

按当前任务读取对应模块，不一次性全量灌入上下文：

| 模块 | 文件 | 何时必读 |
| :--- | :--- | :--- |
| 1. 硬件与共享 I2C 铁律 | [hardware_and_i2c.md](./references/hardware_and_i2c.md) | 改板级驱动、触摸、QMI8658 重力、AXP2101 电源/按键、背光 |
| 2. RTOS、内存与音频红线 | [stability_and_audio.md](./references/stability_and_audio.md) | 建任务、分配 PSRAM/SRAM、接音效/音频、切页面防崩溃、调分区 |
| 3. 480×480 高帧渲染规范 | [rendering_perf.md](./references/rendering_perf.md) | 写屏幕刷新、DMA、LVGL 局部刷新、离屏绘制、排卡顿与撕裂 |
| 4. 防廉价视觉设计规范 | [ui_design_system.md](./references/ui_design_system.md) | 设计任何界面、字体、配色、布局、圆角安全区 |
| 5. 小智 MCP 与网页工坊 | [xiaozhi_and_web.md](./references/xiaozhi_and_web.md) | 注册语音 MCP 工具、硬件反向通知小智、加局域网配置后台 |

---

## 核心开发铁律（全局生效）

1. **硬件零盲猜**：优先复用工程内已验证的 `main/boards/waveshare/esp32-s3-touch-amoled-2.16/` 引脚与驱动，严禁改坏既有引脚；新建变体遵循 `AGENTS.md` 板级链。
2. **共享 I2C 必加锁**：触摸（CST9217/9220）、QMI8658、AXP2101、PCF85063、ES8311/ES7210 共用 `I2C_NUM_0`（SDA=15, SCL=14）。任何新增 I2C 访问必须经全局递归互斥锁 `I2cBusGuard`，且**严禁在渲染循环内同步阻塞读 I2C**。
3. **直写实机固件**：默认直接编写 ESP-IDF / LVGL 真实固件代码，**不主动生成 HTML 预览或网页模拟器**（避免与实机观感脱节、增加返工）；仅当用户明确要求预览图/模拟器时才按需提供。
4. **编译期硬约束**：工程开启 `-fno-exceptions`、`-fno-rtti`、`-Werror=frame-larger-than=1536`；严禁大局部变量放栈上、严禁手改 `sdkconfig*` / `build/` / `managed_components/`。
5. **音频让行**：录音监听/配网/测试态必须静音本地音效；严禁 UI 代码直接抢占 I2S/ES8311，所有播放经 `AudioService`。

---

## 标准开发与编译自检闭环（6 步强制执行）

开启任何新固件或大功能，严格按以下阶段推进，**禁止一口气堆砌十几个粗糙页面**：

### 第 1 步：扫描真实工程
- **模式 A（小智工程）**：检查 `main/boards/waveshare/esp32-s3-touch-amoled-2.16/{config.h,config.json,esp32-s3-touch-amoled-2.16.cc}`、`partitions/v2/16m.csv`、`sdkconfig.defaults*`、`main/CMakeLists.txt`、`main/Kconfig.projbuild`。
- **模式 B（独立 ESP-IDF 工程）**：检查现有 `partitions.csv`、`sdkconfig.defaults`、`idf_component.yml` 与显示屏/触摸驱动初始化，硬件引脚严格按模块 1 核对。
- 确认当前 ESP-IDF 版本（小智工程需 `v6.0.1+` / `v6.1.x`，不支持 IDF 5.x）。

### 第 2 步：确认分区与内存预算
- 核对 `ota_0` 单槽上限（`0x3f0000` ≈ 3.93MB）、内部 SRAM 预留（`CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=102400`）与 8MB OPI PSRAM 分配方案。
- 明确大缓冲（帧缓冲/精灵/JSON/字体缓存）走 PSRAM，DMA 描述符/16 行 DMA 条带/高频栈留内部 SRAM。

### 第 3 步：先搭核心底座并实测稳态
- 先完成：共享 I2C 锁 + Core 0 独立传感器采样任务 + 显示管线（含可开关 FPS/draw_ms/flush_ms 监视条）+ 字体/圆角安全区验证 + NVS 配置存取。
- 确认：**无开机白屏闪烁、I2C 零超时、UI 稳定高帧、中文/大字清晰无横条**，再进入业务层。

### 第 4 步：分阶段接入业务与 AI 联动
- 每次只打磨 1~3 个核心页面/玩法，确保交互手感、视觉留白、页面退出销毁（定时器/对象清理）与音频焦点全部过关后再扩展下一个。
- 接入小智本地 MCP 工具与局域网 Web 配置页（零外网 CDN）。

### 第 5 步：编译与打包零报错验收
```powershell
# 增量或全量编译（先加载 ESP-IDF v6.1 环境）
idf.py build
# 模式 A（小智工程）合并单文件烧录固件（起始地址 0x0；模式 B 独立工程按自身 partitions.csv 替换 bin 名称）
python -m esptool --chip esp32s3 merge-bin -o build/<name>-merged.bin --flash-mode dio --flash-freq 80m --flash-size 16MB 0x0 build/bootloader/bootloader.bin 0x8000 build/partition_table/partition-table.bin 0xd000 build/ota_data_initial.bin 0x20000 build/xiaozhi.bin 0x800000 build/generated_assets.bin
```
- 必须零编译/链接错误通过，且 `xiaozhi.bin` 在 `ota_0` 分区内保留安全余量。

### 第 6 步：输出硬核验收报告
每次交付必须明确汇报：
1. 新增/修改的关键文件清单；
2. 实测体积与内存占用：`xiaozhi.bin` 大小与 `ota_0` 剩余百分比、静态 DRAM/IRAM/PSRAM 评估；
3. 已验证项（编译通过 / 实机验证）与**仍需实机验证项**（编译通过不等于硬件验收）。
