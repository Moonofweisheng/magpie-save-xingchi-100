# 候选版验证记录

验证日期：2026-11-26（Asia/Shanghai）。包：`magpie-save-xingchi-100@0.1.0`。候选版通过 GitHub 源码分发，尚未发布 npm，也尚未替换本机真实 Magpie 配置中的旧插件。

## 已观察到的结果

| 层次 | 结果 | 说明 |
| --- | --- | --- |
| 源码语法与单元测试 | 15/15 通过 | 精确范围、默认关闭、计数持久化与并发、压缩排除、自定义提示词、摘要原文恢复、无 hook 兜底、私有标记移除和两次窗口切换 |
| 打包内容 | 白名单检查通过 | 仅包含源码、测试、验证脚本、双语文档、示例和许可证；不含状态、运行证据、测试 HOME 或真实配置 |
| 打包后单元测试 | 15/15 通过 | 从实际 tarball 解压后运行，未使用源码目录的测试文件 |
| 实际 Magpie 插件加载 | 通过 | Magpie 0.1.4526，Bun 1.4.4，macOS；识别异步请求 hook 和 onRequest/onProvider/onEvent/onResponse，无加载错误 |
| 隔离 Magpie + 本地模拟上游 | 19/19 通过 | JSON 与 SSE 信号、两次压缩请求路由、新窗口第一条恢复、后续请求、溢出兜底、其他模型和客户端 |
| 用量记录 | 19/19 保留真实值 | 客户端收到的控制值可为 901；Magpie usage.jsonl 中每条均为真实输入 10 / 输出 2，HTTP 200 |

隔离验证脚本构造请求、摘要和窗口 ID，以小阈值检查行为；它没有运行真实 Codex 自动压缩，也没有向真实供应商发请求。这不能替代当前候选版的真实会话验收。

此前星驰定制版 `xingchi-round-guard@1.0.1` 的真实会话结果属于另一个实现版本，不记为本候选包的生产验收。

## 复现

```sh
npm run check
npm run pack:check
MAGPIE_VERIFY_BINARY=/absolute/path/to/magpie \
MAGPIE_VERIFY_BUN=/absolute/path/to/bun \
npm run verify:magpie
```

宿主检查会重新打包，从实际包中运行单元测试，然后在隔离配置下启动 Magpie 和本机模拟上游。结果写入仓库旁的 `magpie-save-xingchi-100-validation/`，不会进入仓库或 npm 包。报告与日志属于本地验证产物，不应原样公开，因为其中可能包含本机绝对路径。

## 尚未验证

当前候选包尚未在真实 Codex 会话执行完整循环；Windows、Linux、其他客户端/协议、多个网关进程共用状态和其他供应商均未验证。GitHub Actions 文件代表检查配置，实际运行状态应以 Actions 页面为准，不能替代真实 Magpie 宿主或 Codex 会话验收。
