# waveshare-216-xiaozhi-dev

> **微雪 `Waveshare ESP32-S3-Touch-AMOLED-2.16`（480×480 方屏）× `xiaozhi-esp32` / 独立 ESP-IDF 固件开发 Agent Skill**

本 Skill 沉淀自微雪 **ESP32-S3-Touch-AMOLED-2.16** 上 3 款已实机量产验证的开源固件经验，面向 **Antigravity**（以及兼容 `SKILL.md` 规范的 AI 编程 Agent），帮助开发者在新开固件项目时直接避开共享 I2C 锁冲突、480×480 刷屏卡顿/黑条撕裂、内存爆栈、音频抢占、时区偏差与廉价 UI 等高频坑。

### 实机验证来源项目
- **[星期八 · EighthDay](https://github.com/happydamon/eighthday-ai-companion)** — LVGL 9 纸感票据暖调卡片风、多应用管理与黑屏保唤醒待机
- **[浮光节令 · HoloFest](https://github.com/happydamon/holofest-ai-prism)** — CO5300 + CST9217 零 CPU 硬件四向旋转/棱镜镜像、PCF85063 离线 RTC 与语音期动态降帧
- **[微趣匣 · EggoBox](https://github.com/happydamon/eggobox-ai-fidget)** — QMI8658 100Hz 六轴重力校准、双核 60FPS Ping-Pong DMA 零撕裂渲染、实时音效混音、小智 MCP 互动与局域网 Web 工坊

---

## 适用范围

- **硬件**：**仅适配微雪 `Waveshare ESP32-S3-Touch-AMOLED-2.16`**（480×480 圆角 AMOLED、16MB Flash、8MB Octal PSRAM），其他尺寸开发板请勿照搬引脚与分辨率参数。
- **框架**：ESP-IDF（C/C++），同时支持两种开发模式自动分流：
  - **模式 A**：基于 [`xiaozhi-esp32`](https://github.com/78/xiaozhi-esp32)（ESP-IDF v6.0.1+ / v6.1.x）二次开发；
  - **模式 B**：不带小智的纯微雪 2.16 寸独立 ESP-IDF 固件开发。

---

## 目录结构（渐进式按需加载）

```text
waveshare-216-xiaozhi-dev/
├── SKILL.md                         # 精简主指令（双模式分流、5条全局铁律、6步开发验收闭环）
└── references/
    ├── hardware_and_i2c.md          # 已验证完整引脚/I2C地址、递归锁、QMI8658校准、CO5300硬件旋转、PCF85063与AXP2101防坑
    ├── stability_and_audio.md       # 16MB分区/PSRAM红线、Core 0/1亲和力、音频焦点让行/混音、LVGL页面生命周期
    ├── rendering_perf.md            # 480×480 60FPS性能红线、LVGL局部刷新与Ping-Pong 16行DMA零撕裂管线
    ├── ui_design_system.md          # 48px圆角安全区、暗黑极简工业风与柔和暖调卡片风设计规范
    └── xiaozhi_and_web.md           # 小智本地MCP注册与防刷屏事件模板、零CDN单文件局域网Web工坊与零撕裂抓图
```

---

## 安装与使用

### 方式 1：Antigravity 全局安装（推荐，所有新固件仓库自动生效）

**Windows（PowerShell）：**
```powershell
git clone https://github.com/happydamon/waveshare-216-xiaozhi-dev.git "$HOME\.gemini\config\skills\waveshare-216-xiaozhi-dev"
```

**macOS / Linux：**
```bash
git clone https://github.com/happydamon/waveshare-216-xiaozhi-dev.git ~/.gemini/config/skills/waveshare-216-xiaozhi-dev
```

### 方式 2：单项目工作区安装

```bash
git clone https://github.com/happydamon/waveshare-216-xiaozhi-dev.git .agents/skills/waveshare-216-xiaozhi-dev
```

### 触发方式

在任意微雪 2.16 寸固件项目中直接告诉 AI：

> 「按 `waveshare-216-xiaozhi-dev` 规范，基于微雪 ESP32-S3-Touch-AMOLED-2.16 开发一个【你的固件主题】。」

或者在提示中提到 `Waveshare ESP32-S3-Touch-AMOLED-2.16`，Antigravity 会自动匹配并按当前任务按需加载对应 `references/` 模块。

---

## 免责说明与开源协议

- 本 Skill 旨在沉淀硬件参数、避坑清单与工程架构规范；**编译通过不等于硬件验证**，任何新固件均需在实机上完成屏幕、触摸、I2C、音频与功耗测试。
- 遵循 [MIT License](LICENSE) 开源，欢迎复用、提交 Issue 与分享改进。
