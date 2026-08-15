# tgcf 中文说明

## 项目定位
Telegram 消息转发自动化工具，支持历史/实时转发、机器人或用户账号、过滤和消息变换。

## 安装
项目使用 Poetry 和 pyproject.toml，也提供 Docker/Make 入口：`poetry install && poetry run tgcf --help`。先在测试频道验证方向、媒体、回复和重复消息，再扩大范围。仅处理有权访问的聊天，保护 session 和凭据，避免循环转发并监控限流。
