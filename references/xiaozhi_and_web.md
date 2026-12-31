# 模块 5：小智 AI（MCP）联动与局域网 Web 工坊模板

> 提取自实机验证的 `main/eggo/eggo_manager.cc`、`main/eggo/web_server.cc`、`main/eggo/settings_store.cc`。

---

## 1. 小智本地 MCP 工具注册规范

### 核心原则
1. **必带「自我认知」总览工具**：必须注册一个如 `<app>.list_features` / `eggobox.list_apps` 的工具，在描述中明确指示 LLM“当用户问‘你会什么 / 有什么功能 / 当前状态’时必须调用”，返回当前活跃页、全部可用功能清单和关键实时数据，确保小智真正认识你做的新固件。
2. **中英文别名容错解析**：大模型经常传中文名（如 `"打地鼠"`、`"番茄钟"`）而不是英文 ID，切换类工具必须在端侧做 `ResolveId()` 别名与子串匹配，避免返回“未找到”。
3. **跨线程安全投递**：MCP 回调运行在 Core 0 主/网络任务中，**严禁在回调内直接操作 Core 1 UI 对象**；必须通过 `PostAction()` 队列或 `Application::Schedule()` 异步投递，只读取原子快照或加锁短拷贝。
4. **控制工具数量与描述精炼**：单固件建议注册 `4~8` 个高内聚工具（总览、切页面、页内互动、改主题/设置、下发动态数据），每个参数用 `PropertyList` 设好合理默认值与上下界。

### 可直接套用的 C++ 注册模板
```cpp
void MyManager::RegisterMcpTools() {
    auto& mcp = McpServer::GetInstance();

    // 1. 自我认知工具（让小智知道自己能干嘛）
    mcp.AddTool(
        "myapp.list_features",
        "查询本设备内置的全部功能、当前打开的页面和实时状态。当用户问「你会什么」「有什么功能」时必须调用。",
        PropertyList(),
        [this](const PropertyList&) -> ToolResult {
            return BuildStatusJson();
        });

    // 2. 切屏工具（支持中英文名）
    mcp.AddTool(
        "myapp.switch",
        "切换屏幕到指定页面（支持中文名或ID：home, clock, focus, game...）。",
        PropertyList({Property("page", kPropertyTypeString)}),
        [this](const PropertyList& props) -> ToolResult {
            std::string id = ResolvePageId(props["page"].value<std::string>());
            if (id.empty() || !SwitchToPage(id)) {
                return std::unexpected("未找到对应页面");
            }
            return std::string("已切换到：") + id;
        });

    // 3. 动态数据/参数工具示例（支持整数边界与字符串数组）
    mcp.AddTool(
        "myapp.start_timer",
        "打开专注倒计时并开始指定分钟数。",
        PropertyList({
            Property("minutes", kPropertyTypeInteger, 25, 1, 180),
            Property("label", kPropertyTypeString, std::string("专注时刻")),
        }),
        [this](const PropertyList& props) -> ToolResult {
            int mins = props["minutes"].value<int>();
            auto label = props["label"].value<std::string>();
            StartTimer(mins, label);
            return true;
        });
}
```

---

## 2. 硬件事件反向触发小智（防刷屏模板）

当设备发生关键物理/业务事件（如计时结束、吹灭烛火、摇出结果、持续猛摇）需主动让小智开口时，必须加 **4 道门禁**：
1. 仅在联网联动模式（非静默模式）且未休眠时触发；
2. 按用户 `talkativeness` 档位过滤（`OFF` / `RESULT_ONLY` / `ACTIVE`）；
3. 全局最小冷却 `≥ 5s`，高频趣味事件（如晃晕吐槽）独立冷却 `≥ 20s`；
4. 拼入人设上下文后经 `Application::GetInstance().WakeWordInvoke(prompt)`（官方原版接口）或封装后的 `SendEventPrompt(prompt)` 发送（先核对目标仓库 `application.h` 实际签名）。

```cpp
void MyManager::EmitAiEvent(const std::string& tag, const std::string& prompt, bool active_only) {
    auto cfg = SettingsStore::GetInstance().GetConfig();
    if (cfg.run_mode != RunMode::LINKED || asleep_.load()) return;
    if (cfg.talkativeness == Talkativeness::OFF) return;
    if (active_only && cfg.talkativeness != Talkativeness::ACTIVE) return;

    int64_t now = esp_timer_get_time();
    if (now - last_ai_event_us_ < 5000000LL) return;  // 5s 全局防刷屏
    last_ai_event_us_ = now;

    // 原版 xiaozhi-esp32 使用 WakeWordInvoke(...)，如已扩展则用 SendEventPrompt(...)
    Application::GetInstance().WakeWordInvoke("[" + tag + "][人设:" + cfg.personality + "] " + prompt);
}
```

---

## 3. 轻量级内嵌局域网 Web 工坊（`esp_http_server` + mDNS + NVS）

### 设计铁律
- **单文件内嵌 Flash（`constexpr const char kHtml[] = R"HTML(...)HTML";`）**，**零外网 CDN**（禁止引用 Google Fonts / unpkg / jsdelivr），局域网断外网也能秒开。
- **固定在 Core 0 运行**：`config.core_id = 0`、`config.stack_size = 6144`、`config.lru_purge_enable = true`（防手机浏览器长连接占满 socket）。
- **同时支持 mDNS + 设备端显示纯 IP**：部分安卓/路由器不转发 mDNS，务必在设备「控制中心/设置」底部显示实际局域网 IP（如 `192.168.x.x`）。
- **接收请求体严控上限**（如 `len == 0 || len > 8192` 直接拒收），解析 `cJSON` 后务必 `cJSON_Delete()` 释放内存。

### 标准服务启动模板
```cpp
void WebStudio::Start() {
    if (server_ != nullptr) return;
    httpd_config_t cfg = HTTPD_DEFAULT_CONFIG();
    cfg.server_port = 80;
    cfg.max_uri_handlers = 10;
    cfg.stack_size = 6144;
    cfg.core_id = 0;
    cfg.lru_purge_enable = true;

    if (httpd_start(&server_, &cfg) != ESP_OK) return;

    auto reg = [this](const char* uri, httpd_method_t m, esp_err_t (*h)(httpd_req_t*)) {
        httpd_uri_t u = {.uri = uri, .method = m, .handler = h, .user_ctx = this};
        httpd_register_uri_handler(server_, &u);
    };
    reg("/", HTTP_GET, HandleIndex);
    reg("/api/config", HTTP_GET, HandleGetConfig);
    reg("/api/config", HTTP_POST, HandlePostConfig);
    reg("/api/action", HTTP_POST, HandlePostAction);
    reg("/api/screenshot", HTTP_GET, HandleGetScreenshot);  // 强烈推荐保留用于真机无损抓图

    if (mdns_init() == ESP_OK) {
        mdns_hostname_set("mydevice");
        mdns_service_add("MyDevice Studio", "_http", "_tcp", 80, nullptr, 0);
    }
}
```

### 附：零撕裂实机截图接口 `/api/screenshot`（开发验收神器）
**严禁在 HTTP 回调里直接推流正在被 Core 1 改写的帧缓冲**（250ms 传输期间会被清屏覆写导致横条撕裂）。正确做法：
1. HTTP 回调临时在 PSRAM 申请一块 `480×480×2` 快照缓冲；
2. 置原子指针 `shot_dst_` 并等待信号量 `shot_done_sem_`；
3. Core 1 在整帧绘制完成后、翻转前原子 `memcpy` 到 `shot_dst_` 并 `xSemaphoreGive(shot_done_sem_)`；
4. HTTP 回调分 16KB 块推流完毕后立即 `heap_caps_free()` 释放。

### NVS 配置持久化规范
- 模式 A（小智工程）使用自带 `Settings` 封装类，模式 B（独立 ESP-IDF 工程）直接用标准 `nvs_open / nvs_get_* / nvs_set_* / nvs_commit`（均建议建独立命名空间如 `"myapp_cfg"`）；所有 Key 长度 ≤ 15 字符且视为持久化 API，改结构需向后兼容默认值。
- 避免高频写入 Flash（如滑块拖动时前端做 `150~300ms` debounce，或仅松手时 `POST` 落盘，实时调节走内存生效）。
