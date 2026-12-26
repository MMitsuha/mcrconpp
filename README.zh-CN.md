<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="mcrconpp — 带有命令补全的 Minecraft RCON 交互式终端" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

<p>
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-%E2%89%A5%203.22-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-10B981?style=flat-square&logo=linux&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-Source%20RCON-F59E0B?style=flat-square)

<p>
  <strong>面向 Linux 的 C++23 Minecraft RCON 交互式控制端</strong><br>
  受 <a href="https://github.com/Tiiffi/mcrcon">Tiiffi/mcrcon</a> 启发，结合 GNU Readline、<code>sockpp</code> 与 ANSI 彩色输出提供更接近原生 Shell 的操作体验。
</p>

<p>
  <a href="#项目背景">项目背景</a> ·
  <a href="#核心特性">核心特性</a> ·
  <a href="#架构与协议">架构与协议</a> ·
  <a href="#构建与使用">构建与使用</a> ·
  <a href="#后续计划">后续计划</a>
</p>

</div>

---

## 项目背景

传统的 C 语言客户端 [`Tiiffi/mcrcon`](https://github.com/Tiiffi/mcrcon) 缺少命令补全，交互体验较弱。**mcrconpp** 使用现代 C++23 重新实现了 Source RCON 客户端，集成 GNU Readline 行编辑、历史记录与基于服务端 `help` 页面的动态 Tab 补全。

## 核心特性

| 能力 | 实现细节 |
| :--- | :--- |
| **动态命令补全** | 登录成功后自动请求 `help` 并分页拉取全部 `help <页码>` 内容，解析 `/命令:` 列表写入 `command_map`，接入 GNU Readline（`rl_attempted_completion_function`）实现 Tab 补全。 |
| **交互式 Shell 与历史记录** | 提供 `<addr>:<port> > ` 提示符，支持 `readline` 行编辑、历史命令回溯（`add_history`）以及输入首尾空白裁剪。 |
| **Minecraft 颜色代码渲染** | 自动解析服务端返回的 UTF-8 分节符颜色代码（`§`，字节序列 `0xC2 0xA7`，支持 `0`–`9`、`a`–`f`、下划线 `n` 与重置 `r`）并转换为终端 ANSI 转义序列。 |
| **启动自动查看在线玩家** | 同步帮助页后自动执行一次 `list` 命令，进入终端即可直观查看当前在线玩家。 |
| **现代 C++23 工具链** | 使用 `sockpp` 处理 TCP 通信、`argparse` 解析命令行参数、`spdlog` 输出结构化连接日志。 |

## 架构与协议

```mermaid
flowchart LR
    CLI["参数解析 (argparse)"] --> RCON["mcrcon 客户端 (sockpp TCP)"]
    RCON -->|"AUTHENTICATE (3)"| Server["Minecraft RCON 服务端"]
    Server -->|"AUTH_RESPONSE (2)"| Sync["启动同步: help 1..N + list"]
    Sync --> Map["command_map 命令表"]
    Map --> RL["GNU Readline REPL 与 Tab 补全"]
    RL -->|"EXEC_COMMAND (2)"| RCON
    RCON -->|"VALUE_RESPONSE (0)"| ANSI["分节符 (§) 转 ANSI 渲染器"]
```

### RCON 数据包结构（`mcrcon.h`）

```cpp
enum class rcon_command : uint {
  VALUE_RESPONSE = 0,
  EXEC_COMMAND   = 2,
  AUTH_RESPONSE  = 2,
  AUTHENTICATE   = 3
};

struct rc_packet {
  uint         size;     // 负载字节数（不含自身 4 字节）
  int          id;       // 请求标识（固定 0xBADC0DE；鉴权失败时服务端返回 -1）
  rcon_command cmd;      // Source RCON 指令类型
  u_char       data[1];  // 以空字节结尾的 UTF-8 数据
};
```

## 构建与使用

### 环境依赖

- Linux 环境、支持 C++23 的编译器（`g++` / `clang++`）以及 **CMake >= 3.22**
- 需提前安装以下 CMake / 系统开发库：
  - [`sockpp`](https://github.com/fpagliughi/sockpp)
  - [`argparse`](https://github.com/p-ranav/argparse)
  - [`spdlog`](https://github.com/gabime/spdlog)
  - GNU `readline`（如 `libreadline-dev` / `readline-devel`）

### 编译

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### 命令行参数

| 短参数 | 长参数 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `-a` | `--addr` | `127.0.0.1` | Minecraft RCON 服务器地址 |
| `-p` | `--port` | `25575` | RCON 服务端口 |
| `-pw` | `--password` | `""` | RCON 登录密码 |

### 使用示例

```bash
./build/mcrconpp -a 127.0.0.1 -p 25575 -pw your_rcon_password
```

连接成功后在 `127.0.0.1:25575 > ` 提示符下输入命令，按 `Tab` 触发命令补全，使用方向键切换历史记录，输入 `exit` 退出。

## 项目结构

```text
mcrconpp/
├── CMakeLists.txt   # C++23 CMake 构建配置（sockpp、argparse、spdlog、readline）
├── main.cpp         # 命令行解析、help 分页解析、Readline 补全与主循环
├── mcrcon.h         # Source RCON 协议定义与 mcrcon 类声明
├── mcrcon.cpp       # TCP 连接、封包收发、鉴权与 § 颜色代码转 ANSI 实现
└── keycode.h        # 键码常量定义（预留文件，当前未引用）
```

## 后续计划

- [ ] 加入在线玩家用户名补全
- [ ] 加入方块 / 物品名称补全
- [ ] 支持隐藏密码输入（避免通过 `-pw` 明文传入）
- [ ] 完善断线与异常处理逻辑

## 致谢

- 灵感与前身参考：[`Tiiffi/mcrcon`](https://github.com/Tiiffi/mcrcon)
