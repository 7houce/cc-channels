# cc-channels

Claude Code 的 Telegram / 飞书通道插件，安装和配对步骤见 [README.md](README.md)。

- 测试 `pnpm test`，构建 `pnpm build`。开发时直接 `npx tsx packages/<channel>/src/index.ts`，无需构建。
- stdout 只能输出 MCP JSON-RPC，日志一律走各包的 `logger.ts`（stderr），否则会破坏协议。
- Telegram `setMessageReaction` 会替换全部表情，不是追加。机器人只能用白名单表情（👨‍💻 👍 💯 🎉 等），✅ 不在其中，会返回 400，代码捕获后只记日志。
- 表情由代码控制，不依赖模型：收到消息先回 👨‍💻，回复成功后换成 💯。
- 配对命令 Telegram 用 `/pair <code>`，飞书私聊用 `pair <code>`，没有斜杠。
- MCP 配置里的 `cwd` 和 `PROJECT_DIR` 都要指向用户的项目目录，不是本仓。`allowlist.json` 写在 `PROJECT_DIR`。
- 自定义通道需要 `claude --dangerously-load-development-channels server:<channel-name>` 启动。
