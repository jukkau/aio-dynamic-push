# 动态推送工具

- [GitHub 仓库](https://github.com/jukkau/aio-dynamic-push)
- 程序从 [main.py](main.py) 启动。查询任务在 `query_task/`，推送渠道在 `push_channel/`，公共逻辑在 `common/`。
- 依赖见 [pyproject.toml](pyproject.toml) 和 `uv.lock`。容器启动方式见 [Dockerfile](Dockerfile) 与 [entrypoint.sh](entrypoint.sh)，运行时挂载配置到容器内的 `/mnt/config.yml`。
- 调试前核对目标渠道，避免向真实收件人发送测试消息。
