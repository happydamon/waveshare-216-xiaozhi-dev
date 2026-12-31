# 模块 1：硬件引脚表与共享 I2C 铁律

> 所有引脚与寄存器均直接提取自实机验证通过的 `main/boards/waveshare/esp32-s3-touch-amoled-2.16/` 与 `main/eggo/imu_service.cc`。新工程优先直接复用该板级目录，严禁凭记忆猜测引脚。

---

## 1. 已验证完整硬件引脚与地址表

| 子系统 | 芯片 / 规格 | 引脚 / I2C 地址 | 实机注意点 |
| :--- | :--- | :--- | :--- |
| **主控与存储** | ESP32-S3 | 16MB Flash (QIO/DIO 80MHz) · 8MB Octal PSRAM (80MHz) | 240MHz；仅支持 2.4GHz Wi-Fi |
| **AMOLED 屏** | CO5300 (QSPI, 480×480) | `CS=12`, `PCLK=38`, `D0=4`, `D1=5`, `D2=6`, `D3=7`, `RST=39` | 物理圆角安全内缩 `DISPLAY_CORNER_INSET=48`；亮度走命令 `0x51`，`BACKLIGHT_PIN=GPIO_NUM_NC` |
| **触摸屏** | CST9217 / CST9220 | `INT=11`, `RST=40`, `I2C_NUM_0` @ 400kHz | 使用 `ESP_LCD_TOUCH_IO_I2C_CST9217_CONFIG()` |
| **共享 I2C0** | `I2C_NUM_0` | `SDA=15`, `SCL=14`（启用内部上拉） | 触摸、IMU、PMIC、RTC、音频编解码器共用此总线 |
| **六轴 IMU** | QMI8658 | `I2C_NUM_0`, 地址 `0x6B`（备选 `0x6A`）, `WHO_AM_I(0x00)=0x05` | 相对原生 `MADCTL=0x00`（按键在左）存在 X/Y 轴交换（见第 3 节） |
| **PMU 电源** | AXP2101 | `I2C_NUM_0`, 地址 `0x34` | DC1=3.3V, ALDO1=3.3V(MIC)；短按 PWR 通过 IRQ 寄存器 `0x41/0x49` 轮询 |
| **RTC 时钟** | PCF85063 | `I2C_NUM_0`, 地址 `0x51` | 与其他设备共享 I2C 锁 |
| **音频编解码** | ES8311 + ES7210 + PA | `MCLK=42`, `WS=45`, `BCLK=9`, `DIN=10`, `DOUT=8`, `PA=46` | 24kHz 输入/输出，`AUDIO_INPUT_REFERENCE=true`，PA 电压 `3.3f` |
| **物理按键** | 顶部三键 | `BOOT=GPIO0` · `USER/KEY=GPIO18` · `PWR=AXP2101` | `GPIO18` 低有效；`PWR` 长按 4s 硬件关机（`Reg 0x27=0x10`） |

---

## 2. 共享 I2C 线程安全铁律

### 强制规则
1. **统一递归互斥锁**：整个工程所有访问 `I2C_NUM_0` 的模块（IMU、触摸、AXP2101 电量/按键、PCF85063）必须使用同一把递归互斥锁（`xSemaphoreCreateRecursiveMutex`）+ RAII 守卫 `I2cBusGuard`。
2. **禁止在渲染线程碰 I2C**：Core 1 渲染任务严禁直接调用 `esp_lcd_touch_read_data` 或 QMI8658 读写；必须由 Core 0 独立低开销传感器任务（100Hz，优先级 2）统一在 `I2cBusGuard` 内串行轮询触摸、IMU、PMIC，再通过无锁双缓冲快照 / SPSC 环形队列传给 Core 1。
   - **LVGL 路线特别提醒**：官方 `lvgl_port_add_touch()` 会在 Core 1 的 LVGL 任务里直接裸调 I2C 读触摸，**不经过 `I2cBusGuard`**。如果新项目既用 LVGL 又要开 QMI8658 轮询，必须改用自定义 `lv_indev_set_read_cb` 读取 Core 0 传感器任务的无锁触摸快照，严禁两边同时裸调 `I2C_NUM_0`！
3. **超时即降级，严禁死等**：I2C 锁与 `i2c_master_transmit_receive` 超时统一设为 `20~30ms`；获取失败时复用上次缓存值（如电量缓存），绝不阻塞或触发看门狗。

### 标准 RAII 锁模板
```cpp
class I2cBusLock {
public:
    static SemaphoreHandle_t GetMutex() {
        static SemaphoreHandle_t mtx = xSemaphoreCreateRecursiveMutex();
        return mtx;
    }
    static bool Lock(uint32_t timeout_ms = 30) {
        return xSemaphoreTakeRecursive(GetMutex(), pdMS_TO_TICKS(timeout_ms)) == pdTRUE;
    }
    static void Unlock() { xSemaphoreGiveRecursive(GetMutex()); }
};

class I2cBusGuard {
public:
    explicit I2cBusGuard(uint32_t timeout_ms = 30) : locked_(I2cBusLock::Lock(timeout_ms)) {}
    ~I2cBusGuard() { if (locked_) I2cBusLock::Unlock(); }
    explicit operator bool() const { return locked_; }
    I2cBusGuard(const I2cBusGuard&) = delete;
    I2cBusGuard& operator=(const I2cBusGuard&) = delete;
private:
    bool locked_;
};
```

---

## 3. QMI8658 重力轴向、低延迟滤波与在线校准规范

### 3.1 硬件初始化关键寄存器（杜绝迟钝与 50ms 相位滞后）
- 复位：`0x60 = 0xB0`，延时 `20ms`。
- `CTRL1 (0x02) = 0x40`（地址自增 `ADDR_AI=1`，小端）。
- `CTRL2 (0x03) = 0x14`（加速度 `±4g` -> `8192 LSB/g`，ODR `500Hz`）。
- `CTRL3 (0x04) = 0x54`（陀螺仪 `±512dps` -> `64 LSB/dps`，ODR `500Hz`）。
- `CTRL5 (0x06) = 0x00`（**关闭重度硬件低通滤波**，否则会有明显拖影迟滞）。
- `CTRL7 (0x08) = 0x03`（开启 Accel + Gyro），**初始化后等待 `160ms` 稳定**再读首帧。
- 数据起始寄存器：`0x35`（连续读 12 字节 `ax,ay,az,gx,gy,gz`）。

### 3.2 已验证的板级轴向对齐（严格区分 `MADCTL=0x00` 与按键朝上 `0xA0`）
- 微雪 2.16 寸板在 `esp_lcd_panel_mirror(panel, false, false)` 后处于原生 `MADCTL=0x00`（按键在左），此时 QMI8658 原始轴与屏幕 X/Y 互换：
```cpp
// 1. 先对齐到原生 MADCTL=0x00（按键在左）屏幕坐标，保证用户校准全 0 即方向正确
float ax = raw_ay, ay = raw_ax, az = raw_az;
float gx = raw_gy, gy = raw_gx, gz = raw_gz;
// 2. 若屏幕已旋至“按键朝上”（硬件 MADCTL=0xA0 或软旋 rot=1 顺时针 90°），再做顺时针 90° 旋转：
//    float top_ax = -ay, top_ay = ax;   // 即 (-raw_ax, raw_ay)
// 3. 再叠加 NVS 可配在线微调，零重刷校准兜底
if (axis_cfg.swap_xy)  { std::swap(ax, ay); std::swap(gx, gy); }
if (axis_cfg.invert_x) { ax = -ax; gx = -gx; }
if (axis_cfg.invert_y) { ay = -ay; gy = -gy; }
if (axis_cfg.invert_z) { az = -az; gz = -gz; }
```
- **NVS 持久化字段**：`imu_swap_xy`、`imu_invert_x`、`imu_invert_y`、`imu_invert_z`、`imu_sens`（0.5~2.0，默认 1.0）。
- 若固件含体感玩法，强烈建议保留在线「水银球校准」页 + 网页端 3 个轴向开关。

### 3.3 手持响应曲线（解决不跟手/像在水里拖）
- **100Hz 轮询 + 自适应 1 阶 EMA**（避免陀螺仪符号打架与零漂）：
  - 静态/慢倾（`||a| - 1g| < 0.45g`）：`alpha = 0.30f`（τ ≈ 28ms，丝滑且无滞后）；
  - 甩动冲击态：`alpha = 0.12f`，并用 `linear_a = a - grav` 独立提取瞬时甩动/轻敲脉冲。
- **人手倾斜增益**：死区压到 `0.008g`（< 0.5°），将 `±0.65g / sensitivity`（约 35°~40° 自然手腕倾角）映射至满量程 `[-1.0, 1.0]`。

---

## 4. CO5300 屏幕、PCF85063 RTC 与 AXP2101 实机防坑（三款固件合集）

1. **CO5300 2 像素对齐**：CO5300 窗口坐标必须偶数起点、奇数终点。LVGL 路径务必挂 `rounder_event_cb`：
   ```cpp
   area->x1 = (area->x1 >> 1) << 1;
   area->y1 = (area->y1 >> 1) << 1;
   area->x2 = ((area->x2 >> 1) << 1) + 1;
   area->y2 = ((area->y2 >> 1) << 1) + 1;
   ```
2. **CO5300 + CST9217 零 CPU 硬件四向旋转与棱镜镜像（来自浮光节令实测）**：
   - 原生物理轴（`MADCTL=0x00`，注意 `esp_lcd_panel_mirror(panel, false, false)` 会清除 MV 位退回 `0x00`）：`u=0(按键边)→479(Type-C)`，`v=0(扬声器)→479(TF卡)`。
   - CO5300 与 `esp_lcd_touch` 均按 `mirror_x → mirror_y → swap_xy` 顺序生效，**两者传完全相同的 `(swap, mx, my)` 即可硬件同步旋转/镜像，零 CPU 损耗**：
     - `0°（默认按键朝上）`：`swap=true, mx=mirror_y, my=!mirror_x`（不镜像即 `true, false, true` = `MADCTL 0xA0`）
     - `90°（TF卡朝上）`：`swap=false, mx=!mirror_x, my=!mirror_y`
     - `180°（Type-C朝上）`：`swap=true, mx=!mirror_y, my=mirror_x`
     - `270°（扬声器朝上）`：`swap=false, mx=mirror_x, my=mirror_y`
   - 切换后调用 `esp_lcd_panel_swap_xy/mirror` + `esp_lcd_touch_set_swap_xy/mirror_x/mirror_y` + `lv_obj_invalidate(lv_screen_active())`。
   - *(若走离屏自绘软旋转管线且保留原生 `MADCTL=0x00`，按键朝上对应顺时针 90° 即 `rot = 1`；若初始化已设硬件 `MADCTL=0xA0`，则 `rot = 0` 即按键朝上。)*
3. **杜绝开机闪白屏 & 真黑屏省电息屏（来自微趣匣 + 星期八实测）**：
   - `SpiLcdDisplay` 构造函数会刷白屏：自定义纯黑开机 Logo 前，先通过 `0x51` 将亮度置 `0`，首帧画完再升亮。
   - `CustomBacklight` 在 `brightness == 0` 时顺带调用 `esp_lcd_panel_disp_on_off(panel_, false)` 彻底关面板驱动；唤醒亮度 > 0 前先 `disp_on_off(panel_, true)`。
   - **禁止在 Board 构造函数中调用 `Board::GetInstance()`**（局部静态变量初始化死锁！`CustomBacklight` 必须直接保存 `Display*` 指针）。
4. **PCF85063 离线 RTC 与小智时区防双加 `+8h` 大坑（来自浮光节令实测）**：
   - 地址 `0x51`，时间起始寄存器 `0x04`（7 字节 BCD：秒/分/时/日/周/月/年）；读出后先检 `raw[0] & 0x80`（OS 掉电标志），未置位且年份 ≥ 2024 才 `settimeofday()` 恢复本地时间；联网获校时后再写回 PCF85063。
   - **致命时区坑（区分是否带小智）**：
     - **带 `xiaozhi-esp32` 时**：`Ota::CheckVersion()` 已把服务器 `+8h` 偏移直接加进 `tv_sec` 并保持 `TZ=UTC0`，**严禁再设 `TZ=CST-8`**，否则时间会快 8 小时！
     - **纯 ESP-IDF 独立固件（标准 SNTP）时**：SNTP 写入的是纯 UTC 时间戳，需按标准写法设置 `setenv("TZ", "CST-8", 1); tzset();` 才能得到正确的东八区本地时间。
5. **AXP2101 电源键短/长按 & 桌面待机防自动关机（三款固件共同验证）**：
   - `Reg 0x27 = 0x10`（长按关机 `OFFLEVEL=4s`，长按中断 `IRQLEVEL=1.5s`）；同时使能短按 + 长按 IRQ：`WriteReg(0x41, ReadReg(0x41) | 0x0C); WriteReg(0x49, 0x0F);`；Core 0 传感器任务轮询 `ReadReg(0x49) & 0x0C`（`0x08`=短按，`0x04`=1.5s 长按），读后写回清标。
   - 桌面助手/带计时器固件禁止默认 5 分钟硬件断电：参考星期八用 `PowerSaveTimer(-1, 60, -1)`（`cpu_max_freq=-1` 保持 WakeNet9 语音唤醒在线，`shutdown=-1` 禁用空闲关机，且在闹钟/计时器/音乐活跃时调 `WakeUp()` 阻止息屏）或由自研管理器接管休眠。
