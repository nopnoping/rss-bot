# rss-bot

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Go](https://img.shields.io/badge/Go-1.21%2B-00ADD8?logo=go&logoColor=white)](go.mod)

一个使用 Go 编写的轻量级 Telegram RSS 订阅机器人。用户可以直接在 Telegram
会话中添加订阅，机器人会定时拉取 Feed，并将新内容推送到对应会话。

## 功能

- 通过 Telegram 命令添加、删除和查看 RSS 订阅
- 支持 RSS 0.9–2.0 与 Atom 0.3/1.0
- 支持 XML Feed，以及项目约定结构的 RSS/Atom JSON Feed
- 每 5 分钟检查一次订阅更新
- 使用 SQLite 持久化订阅和推送进度
- Telegram API 与 Feed 请求可分别配置 HTTP 代理

## 环境要求

- Go 1.21 或更高版本
- 可用的 C 编译器（SQLite 驱动依赖 CGO）
- Telegram Bot Token

## 快速开始

### 1. 获取源码

```bash
git clone https://github.com/nopnoping/rss-bot.git
cd rss-bot
```

### 2. 下载依赖并构建

```bash
go mod download all
go build -o rss-bot .
```

### 3. 启动机器人

```bash
./rss-bot -token="<your-telegram-bot-token>"
```

默认情况下，程序会在当前目录创建 `rssbot.db`，并每 5 分钟检查一次订阅。

如果 Telegram API 或 Feed 需要通过代理访问，可以分别设置：

```bash
./rss-bot \
  -token="<your-telegram-bot-token>" \
  -botproxy="http://127.0.0.1:7890" \
  -rssproxy="http://127.0.0.1:7890" \
  -db="./data/rssbot.db"
```

> 指定自定义数据库路径时，请先确保其父目录已经存在。

## 启动参数

| 参数 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `-token` | 是 | 无 | Telegram Bot Token |
| `-botproxy` | 否 | 空 | Telegram API 使用的 HTTP 代理地址 |
| `-rssproxy` | 否 | 空 | 拉取 Feed 时使用的 HTTP 代理地址 |
| `-db` | 否 | `./rssbot.db` | SQLite 数据库文件路径 |

查看完整参数说明：

```bash
./rss-bot -h
```

## Telegram 命令

| 命令 | 说明 | 示例 |
| --- | --- | --- |
| `/start` | 显示帮助信息 | `/start` |
| `/sub <url>` | 添加订阅 | `/sub https://example.com/feed.xml` |
| `/unsub <url>` | 删除订阅 | `/unsub https://example.com/feed.xml` |
| `/rss` | 查看当前会话的订阅列表 | `/rss` |
| `/batch` | 批量订阅，占位命令，暂未实现 | `/batch` |

添加订阅时，机器人会先尝试拉取并解析该地址；只有校验成功后才会保存订阅。

## 工作原理

```text
Telegram 用户
    │ 订阅命令
    ▼
Bot 命令处理 ──────► SQLite
    ▲                  │
    │ 推送消息         │ 读取订阅
    │                  ▼
定时推送任务 ──────► Feed 拉取与解析
```

程序启动后会自动初始化数据库表和默认任务。定时任务按 Feed URL 合并拉取请求，
解析发布时间并筛选尚未推送的条目，最后由 Bot 将标题和链接发送到对应的 Telegram
会话。

## 项目结构

```text
.
├── bot/          # Telegram Bot 初始化、命令处理与消息推送
├── config/       # 运行参数和默认配置
├── db/           # SQLite 连接、数据模型与查询
├── push-task/    # 定时拉取和推送调度
├── rsspull/      # Feed 请求、格式识别与解析
├── main.go       # 程序入口
└── go.mod        # Go 模块与依赖
```

## 开发

运行测试：

```bash
go test ./...
```

格式化代码：

```bash
gofmt -w .
```

## License

本项目基于 [MIT License](LICENSE) 开源。
