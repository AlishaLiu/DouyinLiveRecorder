# DouyinLiveRecorder 项目Code Wiki

## 1. 项目概述

### 1.1 项目简介

**DouyinLiveRecorder**（抖音直播录制器）是一款简易的可循环值守的直播录制工具，基于FFmpeg实现多平台直播源录制，支持自定义配置录制以及直播状态推送。该项目当前版本为 **v4.0.7**，支持超过 **60个直播平台**。

### 1.2 项目特点

- **多平台支持**：支持抖音、TikTok、快手、虎牙、斗鱼、B站、小红书、YouTube等国内外60+直播平台
- **循环值守**：可长时间运行，自动检测直播状态并开始录制
- **多线程并发**：支持同时录制多个直播间
- **灵活配置**：支持自定义录制画质、格式、保存路径等
- **消息推送**：支持钉钉、微信、邮箱、Telegram、Bark、NTFY、PushPlus等多种推送渠道
- **跨平台运行**：支持Windows、Linux、macOS系统，支持Docker部署

### 1.3 技术栈

| 技术类别 | 技术选型 |
|---------|---------|
| 编程语言 | Python 3.10+ |
| HTTP客户端 | httpx、requests |
| 加密签名 | PyExecJS（执行JavaScript签名算法） |
| 日志记录 | loguru |
| 视频处理 | FFmpeg |
| 异步编程 | asyncio |

---

## 2. 项目架构

### 2.1 整体架构图

```
DouyinLiveRecorder/
├── main.py                    # 程序入口，主逻辑调度
├── src/                       # 核心源代码包
│   ├── __init__.py           # 包初始化，Node.js环境检查
│   ├── spider.py             # 直播数据爬取模块
│   ├── stream.py             # 直播流地址解析模块
│   ├── room.py               # 直播间信息获取模块
│   ├── ab_sign.py            # 抖音签名算法实现
│   ├── proxy.py              # 系统代理检测模块
│   ├── utils.py              # 通用工具函数
│   ├── logger.py             # 日志配置模块
│   ├── initializer.py         # Node.js安装初始化模块
│   └── http_clients/         # HTTP客户端模块
│       ├── async_http.py      # 异步HTTP请求
│       └── sync_http.py       # 同步HTTP请求
├── javascript/                # JavaScript签名脚本
│   ├── x-bogus.js            # X-Bogus签名算法
│   ├── taobao-sign.js        # 淘宝签名算法
│   └── ...
├── config/                    # 配置文件目录
│   ├── config.ini            # 主配置文件
│   └── URL_config.ini        # 直播间URL列表配置
├── msg_push.py               # 消息推送模块
├── ffmpeg_install.py         # FFmpeg安装脚本
├── i18n.py                   # 国际化支持
└── docker-compose.yaml        # Docker编排配置
```

### 2.2 模块依赖关系

```
┌─────────────────────────────────────────────────────────────┐
│                         main.py                             │
│                    (主程序入口，调度中心)                     │
└─────────────────────┬───────────────────────────────────────┘
                      │
          ┌───────────┴───────────┐
          │                       │
          ▼                       ▼
    ┌──────────┐           ┌──────────┐
    │  spider  │           │  stream  │
    │ (数据爬取) │           │(流地址解析)│
    └────┬─────┘           └────┬─────┘
         │                      │
         │           ┌─────────┴─────────┐
         │           │                   │
         ▼           ▼                   ▼
    ┌────────┐  ┌──────────┐        ┌────────┐
    │ room   │  │http_clients│      │ab_sign │
    │(房间信息)│  │ (HTTP请求) │        │(签名算法)│
    └────────┘  └──────────┘        └────────┘
         │           │                    │
         └───────────┴────────────────────┘
                      │
                      ▼
              ┌──────────────┐
              │    utils     │
              │ (工具函数库)  │
              └──────────────┘
```

---

## 3. 核心模块详解

### 3.1 main.py - 主程序入口

**职责**：程序的主调度中心，负责初始化配置、启动录制线程、管理录制状态。

#### 主要功能

1. **配置初始化**：读取并解析`config.ini`和`URL_config.ini`配置文件
2. **线程管理**：为每个直播间创建独立的录制线程
3. **状态监控**：实时显示录制状态、错误统计等信息
4. **视频录制**：调用FFmpeg进行直播流录制
5. **消息推送**：在开播/关播时发送通知

#### 关键函数

| 函数名 | 功能描述 | 代码位置 |
|--------|----------|----------|
| `start_record()` | 录制单个直播间的核心函数，处理平台判断、流地址获取、录制逻辑 | [main.py#L545-1645](file:///workspace/main.py#L545-L1645) |
| `check_subprocess()` | 监控FFmpeg录制进程，处理录制完成或中断 | [main.py#L420-491](file:///workspace/main.py#L420-L491) |
| `display_info()` | 实时显示录制状态信息（后台线程） | [main.py#L90-134](file:///workspace/main.py#L90-L134) |
| `adjust_max_request()` | 动态调整并发请求数量（错误率控制） | [main.py#L298-324](file:///workspace/main.py#L298-L324) |
| `push_message()` | 发送直播状态推送消息 | [main.py#L327-353](file:///workspace/main.py#L327-L353) |
| `converts_mp4()` | 录制完成后转换为MP4格式 | [main.py#L219-251](file:///workspace/main.py#L219-L251) |
| `segment_video()` | 视频分段处理 | [main.py#L189-216](file:///workspace/main.py#L189-L216) |
| `backup_file_start()` | 配置文件自动备份（每10分钟） | [main.py#L1671-1690](file:///workspace/main.py#L1671-L1690) |

#### 全局变量

| 变量名 | 类型 | 说明 |
|--------|------|------|
| `recording` | set | 当前正在录制的直播间名称集合 |
| `error_count` | int | 瞬时错误计数器 |
| `max_request` | int | 最大并发请求数 |
| `monitoring` | int | 监测中的直播间数量 |
| `running_list` | list | 正在运行的URL列表 |
| `exit_recording` | bool | 退出标志位 |

### 3.2 src/spider.py - 直播数据爬取模块

**职责**：负责从各直播平台获取直播间信息和直播流数据。

#### 平台支持函数

每个直播平台都有对应的数据获取函数，采用统一的异步设计模式：

| 平台 | 函数名 | 功能 |
|------|--------|------|
| 抖音 | `get_douyin_stream_data()` | 获取抖音直播数据 |
| TikTok | `get_tiktok_stream_data()` | 获取TikTok直播数据 |
| 快手 | `get_kuaishou_stream_data()` | 获取快手直播数据 |
| 虎牙 | `get_huya_stream_data()` / `get_huya_app_stream_url()` | 获取虎牙直播数据 |
| 斗鱼 | `get_douyu_info_data()` | 获取斗鱼直播信息 |
| B站 | `get_bilibili_room_info()` | 获取B站直播间信息 |
| 小红书 | `get_xhs_stream_url()` | 获取小红书直播流 |
| YouTube | `get_youtube_stream_url()` | 获取YouTube直播流 |
| 淘宝 | `get_taobao_stream_url()` | 获取淘宝直播流 |

#### 关键函数

```python
# 获取M3U8播放列表
async def get_play_url_list(m3u8: str, proxy: OptionalStr = None, ...) -> List[str]
```

#### 数据获取流程

```
请求直播间URL → 解析HTML/JSON → 提取流地址信息 → 返回结构化数据
```

### 3.3 src/stream.py - 直播流地址解析模块

**职责**：解析直播数据，获取可用的直播流地址（FLV/M3U8）。

#### 关键函数

| 函数名 | 功能描述 | 代码位置 |
|--------|----------|----------|
| `get_douyin_stream_url()` | 解析抖音直播流地址，支持多画质选择 | [stream.py#L41-78](file:///workspace/src/stream.py#L41-L78) |
| `get_tiktok_stream_url()` | 解析TikTok直播流地址 | [stream.py#L82-153](file:///workspace/src/stream.py#L82-L153) |
| `get_huya_stream_url()` | 解析虎牙直播流地址，含anti-code计算 | [stream.py#L210-299](file:///workspace/src/stream.py#L210-L299) |
| `get_stream_url()` | 通用直播流地址解析函数 | [stream.py#L411-446](file:///workspace/src/stream.py#L411-L446) |
| `get_quality_index()` | 获取画质索引映射 | [stream.py#L29-37](file:///workspace/src/stream.py#L29-L37) |

#### 画质映射

```python
QUALITY_MAPPING = {"OD": 0, "BD": 0, "UHD": 1, "HD": 2, "SD": 3, "LD": 4}
# OD: 原画, BD: 蓝光, UHD: 超清, HD: 高清, SD: 标清, LD: 流畅
```

### 3.4 src/ab_sign.py - 签名算法模块

**职责**：实现抖音/X-Bogus签名算法，用于绕过反爬虫机制。

#### 核心算法实现

1. **RC4加密**：`rc4_encrypt()` - 用于数据加密
2. **SM3哈希**：`SM3`类 - 国密SM3算法实现
3. **A-B签名**：`ab_sign()` - 生成抖音API请求签名

#### 签名流程

```
URL参数 → SM3哈希(两次) → RC4加密 → 构造字节数组 → RC4加密 → Base64编码
```

### 3.5 src/room.py - 直播间信息模块

**职责**：获取直播间相关辅助信息，如房间ID、用户secUID等。

#### 关键函数

| 函数名 | 功能描述 |
|--------|----------|
| `get_sec_user_id()` | 获取抖音房间ID和用户secUID |
| `get_unique_id()` | 通过用户主页获取抖音号 |
| `get_live_room_id()` | 获取直播间webID |
| `get_xbogus()` | 生成X-Bogus签名 |

### 3.6 src/proxy.py - 代理检测模块

**职责**：检测系统代理设置，支持Windows/Linux/macOS。

#### 核心类

```python
class ProxyDetector:
    def is_proxy_enabled() -> bool       # 检测代理是否启用
    def get_proxy_info() -> ProxyInfo    # 获取代理信息
```

### 3.7 src/utils.py - 工具函数模块

**职责**：提供各类通用工具函数。

#### 关键函数

| 函数名 | 功能描述 | 代码位置 |
|--------|----------|----------|
| `trace_error_decorator()` | 错误处理装饰器，统一异常捕获和日志记录 | [utils.py#L38-51](file:///workspace/src/utils.py#L38-L51) |
| `check_md5()` | 计算文件MD5值 | [utils.py#L54-57](file:///workspace/src/utils.py#L54-L57) |
| `update_config()` | 更新配置文件 | [utils.py#L85-107](file:///workspace/src/utils.py#L85-L107) |
| `remove_emojis()` | 去除文本中的Emoji表情 | [utils.py#L118-135](file:///workspace/src/utils.py#L118-L135) |
| `check_disk_capacity()` | 检查磁盘剩余空间 | [utils.py#L149-159](file:///workspace/src/utils.py#L149-L159) |
| `handle_proxy_addr()` | 处理代理地址格式 | [utils.py#L162-168](file:///workspace/src/utils.py#L162-L168) |
| `get_query_params()` | 解析URL查询参数 | [utils.py#L197-205](file:///workspace/src/utils.py#L197-L205) |

#### Color类 - 终端彩色输出

```python
class Color:
    RED = "\033[31m"      # 红色
    GREEN = "\033[32m"    # 绿色
    YELLOW = "\033[33m"   # 黄色
    BLUE = "\033[34m"     # 蓝色
    # ...
```

### 3.8 src/logger.py - 日志配置模块

**职责**：配置日志记录器，使用loguru库。

#### 日志配置

```python
# 控制台输出：DEBUG级别，带颜色
logger.add(sink=sys.stderr, level="DEBUG", colorize=True)

# 文件输出1：详细日志
logger.add(f"{script_path}/logs/streamget.log", 
           filter=lambda i: i["level"].name != "INFO")

# 文件输出2：URL日志
logger.add(f"{script_path}/logs/PlayURL.log", 
           filter=lambda i: i["level"].name == "INFO")
```

### 3.9 src/initializer.py - 初始化模块

**职责**：检测并自动安装Node.js运行环境（用于执行JavaScript签名脚本）。

#### 平台适配

| 平台 | 安装函数 |
|------|----------|
| Windows | `install_nodejs_windows()` |
| CentOS/RHEL | `install_nodejs_centos()` |
| Ubuntu/Debian | `install_nodejs_ubuntu()` |
| macOS | `install_nodejs_mac()` |

### 3.10 src/http_clients/ - HTTP客户端模块

#### async_http.py - 异步HTTP客户端

```python
async def async_req(
    url: str,
    proxy_addr: OptionalStr = None,
    headers: OptionalDict = None,
    data: dict | bytes | None = None,
    json_data: dict | list | None = None,
    timeout: int = 20,
    http2: bool = True
) -> OptionalDict | OptionalStr | tuple
```

#### sync_http.py - 同步HTTP客户端

提供与异步版本对应的同步接口。

### 3.11 msg_push.py - 消息推送模块

**职责**：实现多渠道消息推送功能。

#### 支持的推送渠道

| 渠道 | 函数名 | 配置项 |
|------|--------|--------|
| 钉钉 | `dingtalk()` | 钉钉推送接口链接 |
| 微信 | `xizhi()` | 微信推送接口链接 |
| 邮箱 | `send_email()` | SMTP服务器配置 |
| Telegram | `tg_bot()` | tgapi令牌、聊天id |
| Bark | `bark()` | bark推送接口链接 |
| NTFY | `ntfy()` | ntfy推送地址 |
| PushPlus | `pushplus()` | pushplus推送token |

### 3.12 ffmpeg_install.py - FFmpeg安装模块

**职责**：检测并自动安装FFmpeg视频处理工具。

#### 功能特性

- 支持Windows（通过蓝奏云下载）、Linux（apt/yum）、macOS（Homebrew）
- 自动检测已安装版本
- 下载进度显示

---

## 4. JavaScript签名脚本

### 4.1 javascript/ 目录结构

| 文件名 | 功能描述 |
|--------|----------|
| `x-bogus.js` | X-Bogus签名算法（用于部分平台请求验证） |
| `taobao-sign.js` | 淘宝平台签名算法 |
| `haixiu.js` | 嗨秀直播签名算法 |
| `laixiu.js` | 来秀直播签名算法 |
| `liveme.js` | LiveMe直播签名算法 |
| `migu.js` | 咪咕直播签名算法 |
| `crypto-js.min.js` | CryptoJS加密库（RC4/MD5等） |

### 4.2 使用方式

通过PyExecJS执行JavaScript代码：

```python
import execjs

# 加载JavaScript脚本
with open(f'{JS_SCRIPT_PATH}/x-bogus.js', 'r') as f:
    ctx = execjs.compile(f.read())

# 调用签名函数
xbogus = ctx.call('sign', query_params, user_agent)
```

---

## 5. 配置文件说明

### 5.1 config/config.ini

主配置文件，包含四大配置区块：

#### [录制设置]

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `language(zh_cn/en)` | string | zh_cn | 语言设置 |
| `是否跳过代理检测` | bool | 否 | 是否跳过代理检测 |
| `直播保存路径` | path | (默认) | 录制文件保存路径 |
| `保存文件夹是否以作者区分` | bool | 是 | 按主播名创建文件夹 |
| `保存文件夹是否以时间区分` | bool | 否 | 按日期创建文件夹 |
| `保存文件夹是否以标题区分` | bool | 否 | 按直播标题创建文件夹 |
| `视频保存格式` | enum | ts | ts/mkv/flv/mp4/mp3音频/m4a音频 |
| `原画|超清|高清|标清|流畅` | enum | 原画 | 录制画质 |
| `是否使用代理ip` | bool | 是 | 是否启用代理 |
| `代理地址` | string | - | 代理服务器地址 |
| `同一时间访问网络的线程数` | int | 3 | 最大并发录制数 |
| `循环时间(秒)` | int | 300 | 循环检测间隔 |
| `分段录制是否开启` | bool | 否 | 是否启用分段录制 |
| `录制完成后自动转为mp4格式` | bool | 否 | 录制完成后转码 |
| `使用代理录制的平台` | string | - | 需要代理的平台列表 |

#### [推送配置]

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `直播状态推送渠道` | string | 可选：微信\|钉钉\|tg\|邮箱\|bark\|ntfy\|pushplus |
| `钉钉推送接口链接` | string | 钉钉Webhook地址 |
| `微信推送接口链接` | string | 微信推送接口地址 |
| `bark推送接口链接` | string | Bark推送地址 |
| `ntfy推送地址` | string | NTFY主题地址 |
| `pushplus推送token` | string | PushPlus令牌 |

#### [Cookie]

各平台Cookie配置，用于保持登录状态。

#### [Authorization]

特殊平台的授权Token，如PopkonTV。

### 5.2 config/URL_config.ini

直播间URL列表配置文件，每行一个直播间地址。

#### 格式说明

```
# 基础格式
https://live.douyin.com/745964462470

# 指定画质和主播名
超清，https://v.douyin.com/xxx，主播: 张三

# 注释（停止监测）
# https://live.douyin.com/xxx
```

---

## 6. 依赖关系

### 6.1 Python依赖

```toml
[project]
name = "DouyinLiveRecorder"
version = "4.0.7"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.31.0",        # HTTP请求库
    "loguru>=0.7.3",           # 日志库
    "pycryptodome>=3.20.0",    # 加密库
    "distro>=1.9.0",           # Linux发行版检测
    "tqdm>=4.67.1",            # 进度条
    "httpx[http2]>=0.28.1",    # 异步HTTP客户端
    "PyExecJS>=1.5.1"          # JavaScript执行引擎
]
```

### 6.2 外部依赖

| 依赖 | 版本 | 说明 |
|------|------|------|
| FFmpeg | - | 视频录制和处理（必须安装） |
| Node.js | - | 执行JavaScript签名脚本（必须安装） |

---

## 7. 运行方式

### 7.1 源码运行

#### 环境要求

- Python 3.10+
- FFmpeg（Windows系统会自动下载）
- Node.js（Windows系统会自动下载）

#### 运行步骤

```bash
# 1. 克隆项目
git clone https://github.com/ihmily/DouyinLiveRecorder.git

# 2. 创建虚拟环境（推荐）
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# 或 .venv\Scripts\activate  # Windows

# 3. 安装依赖
pip install -r requirements.txt

# 4. 运行程序
python main.py
```

#### 使用uv（推荐）

```bash
# 安装uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# 使用uv运行
uv sync
uv run main.py
```

### 7.2 Docker运行

```bash
# 快速启动
docker-compose up

# 后台运行
docker-compose up -d

# 停止
docker-compose stop
```

### 7.3 配置文件准备

1. 在`config/URL_config.ini`中添加要录制的直播间URL
2. 根据需要修改`config/config.ini`中的配置项

---

## 8. 录制流程详解

### 8.1 录制主流程

```
1. 程序启动
   ├── 检查FFmpeg环境
   ├── 检查Node.js环境
   ├── 读取配置文件
   └── 加载直播间列表

2. 线程启动
   └── 为每个直播间创建 start_record() 线程

3. 循环检测
   ├── 判断平台类型
   ├── 调用对应平台的 spider.get_*_stream_data()
   ├── 解析直播状态 is_live
   │   ├── 未开播：等待后重新检测
   │   └── 已开播：进入录制流程
   └── 异常处理：错误计数、超时重试

4. 录制执行
   ├── 调用 stream.get_*_stream_url() 获取流地址
   ├── 构造FFmpeg命令
   ├── 启动FFmpeg进程
   └── 监控录制状态

5. 录制完成
   ├── 发送关播通知（如配置）
   ├── 转码处理（如配置）
   └── 保存视频文件
```

### 8.2 FFmpeg录制命令构造

```python
ffmpeg_command = [
    'ffmpeg', "-y",
    "-v", "verbose",
    "-rw_timeout", "15000000",      # 超时时间(微秒)
    "-user_agent", user_agent,
    "-protocol_whitelist", "rtmp,crypto,file,http,https,tcp,tls,udp,rtp,httpproxy",
    "-re",                           # 按实时速率读取
    "-i", real_url,                  # 输入流地址
    "-bufsize", "8000k",
    "-reconnect_delay_max", "60",    # 重连延迟
    "-reconnect_streamed",
    "-reconnect_at_eof",
    "-correct_ts_overflow", "1",
    "-avoid_negative_ts", "1"
]
```

---

## 9. 扩展开发指南

### 9.1 新增平台支持

1. 在`src/spider.py`中添加平台数据获取函数
2. 在`src/stream.py`中添加流地址解析函数
3. 在`main.py`的`start_record()`函数中添加平台判断分支
4. 更新配置文件中的Cookie配置项
5. 添加国际化文本（如需要）

#### 示例模板

```python
# src/spider.py
@trace_error_decorator
async def get_newplatform_stream_data(url: str, proxy_addr: OptionalStr = None, 
                                       cookies: OptionalStr = None) -> dict:
    headers = {...}  # 请求头
    # 获取直播数据...
    return {
        "anchor_name": anchor_name,
        "is_live": live_status,
        "title": title,
        # 直播流地址
    }

# main.py
elif record_url.find("newplatform.com/") > -1:
    platform = '新平台'
    with semaphore:
        json_data = await spider.get_newplatform_stream_data(...)
        port_info = await stream.get_stream_url(json_data, record_quality)
```

### 9.2 新增推送渠道

在`msg_push.py`中添加推送函数：

```python
def new_platform_push(api_url: str, title: str, content: str) -> Dict[str, Any]:
    """新平台推送实现"""
    # 推送逻辑...
    return {"success": [...], "error": [...]}
```

### 9.3 新增签名算法

将JavaScript签名脚本放置在`src/javascript/`目录，然后在`src/room.py`或`src/spider.py`中调用：

```python
import execjs
from . import JS_SCRIPT_PATH

def generate_signature(params: str, user_agent: str) -> str:
    script_path = JS_SCRIPT_PATH / 'new-sign.js'
    ctx = execjs.compile(open(script_path).read())
    return ctx.call('sign', params, user_agent)
```

---

## 10. 常见问题

### 10.1 录制失败排查

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 无法获取直播流 | Cookie过期/无效 | 更新Cookie配置 |
| 录制中断 | 网络不稳定 | 检查网络/代理设置 |
| FFmpeg报错 | 流地址失效 | 检查直播是否结束 |
| 签名验证失败 | Node.js未安装 | 安装Node.js环境 |

### 10.2 性能优化建议

1. **降低并发数**：减少"同一时间访问网络的线程数"
2. **使用TS格式**：TS格式录制比MP4更稳定
3. **启用分段录制**：避免长视频文件损坏
4. **合理设置循环时间**：避免请求过于频繁

---

## 11. 项目结构速查表

| 文件/目录 | 职责 | 重要性 |
|-----------|------|--------|
| `main.py` | 主程序入口 | ★★★★★ |
| `src/spider.py` | 直播数据爬取 | ★★★★★ |
| `src/stream.py` | 流地址解析 | ★★★★★ |
| `src/ab_sign.py` | 签名算法 | ★★★★ |
| `config/config.ini` | 主配置 | ★★★★★ |
| `config/URL_config.ini` | URL配置 | ★★★★★ |
| `msg_push.py` | 消息推送 | ★★★ |
| `src/utils.py` | 工具函数 | ★★★ |
| `src/javascript/` | JS签名脚本 | ★★★★ |
| `ffmpeg_install.py` | FFmpeg安装 | ★★★ |

---

## 12. 更新日志

| 版本 | 日期 | 主要更新 |
|------|------|----------|
| v4.0.7 | 2025-10-24 | 修复抖音风控问题、新增SOOP录制支持 |
| v4.0.6 | 2025-01-27 | 新增淘宝/京东/Faceit录制、重构为异步函数 |
| v4.0.5 | 2024-11-30 | 新增Shopee/YouTube录制、支持自定义m3u8/flv地址 |
| v4.0.4 | 2024-10-30 | 新增嗨秀/VV星球/17Live等10+平台 |
| v4.0.3 | 2024-09-28 | 新增知乎/CHZZK直播录制 |

---

> **文档信息**
> - 生成日期：2026-06-02
> - 项目版本：v4.0.7
> - 文档版本：1.0.0
> - 作者：基于项目源码自动分析生成
