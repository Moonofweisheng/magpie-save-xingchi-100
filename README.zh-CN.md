# magpie-save-xingchi-100

[English](README.md)

用于解决星驰 GPT 接近 100 轮后无法继续请求、也无法压缩的问题：提前触发 Codex 原生压缩，让压缩请求使用专门的模型，压缩完成后的第一条普通请求就恢复主模型，全程不需要手动切换。

实现保留通用配置能力：模型 ID、轮次阈值、上下文大小和兜底模型均可配置。使用星驰示例配置时，只匹配 `group/xingchi-gpt`，不会影响其他来源。

当前 `0.1.0` 通过 GitHub 源码分发，尚未发布到 npm。此前候选包名为 `magpie-context-guard`，本仓库已统一使用 `magpie-save-xingchi-100`。已验证的客户端配置是 **Codex + Responses**，不能据此推断 Claude Code、OpenCode 或其他协议可用。

## 工作方式

1. 异步请求 hook 按模型和上下文窗口保留计数，用助手/工具历史做保守校正。
2. 达到 `roundLimit` 后，中间件在一次成功回复中，把客户端看到的 `usage.total_tokens` 提高到自动压缩阈值之上。真实输入、输出 token 和 Magpie 记录的用量保持原值。
3. Codex 根据这个信号执行原生压缩，Magpie 路由组的 `compact` 规则选择压缩模型。
4. 压缩完成后，新的上下文窗口重新计数。摘要中引用的压缩指令在路由判断时被临时移除，发给供应商前恢复原文，避免第一条恢复请求再次被当成压缩。

这是针对 Codex 当前行为的兼容方案。客户端累计 token 显示可能包含提高后的控制值。

## 安装与配置

通过 Magpie 的插件页面添加本仓库，或运行：

```sh
magpie plugin add github:Moonofweisheng/magpie-save-xingchi-100
```

本地开发也可以先克隆，再安装目录：

```sh
git clone https://github.com/Moonofweisheng/magpie-save-xingchi-100.git
cd magpie-save-xingchi-100
magpie plugin add "$PWD"
```

插件显示为 **Save Xingchi 100**。它只有在 `enabled: true`、精确模型列表非空、`contextWindowTokens > 0` 三个条件同时满足时才生效。

先在 Magpie 建立只包含目标来源的专用路由组，设置普通请求使用主模型，`compact` 请求使用压缩模型。Codex 使用这个路由组，压缩模型沿用会话模型，使压缩请求经过路由组规则。

星驰可参考 [路由组示例](examples/xingchi.routing-group.json)，并将其中的成员 ID 替换为自己 Magpie 中的实际值。然后在插件的 Options 保存以下配置，完整文件见 [xingchi.options.json](examples/xingchi.options.json)：

```json
{
  "enabled": true,
  "agents": ["codex"],
  "protocols": ["responses"],
  "models": ["group/xingchi-gpt"],
  "roundLimit": 90,
  "overflowAt": 95,
  "overflowModel": "commandcode/deepseek/deepseek-v4.1-flash",
  "contextWindowTokens": 256000,
  "compactionRatio": 0.95
}
```

| 配置 | 含义 |
| --- | --- |
| `enabled` | 默认 `false`，需要主动开启 |
| `models` | 客户端实际发送的完整模型 ID；精确匹配，不接受通配符。列表内模型共用这套策略 |
| `agents` / `protocols` | 默认只处理 `codex` / `responses`，其他客户端和协议需独立适配验证 |
| `roundLimit` | 达到此计数后，通过成功回复请求客户端原生压缩；默认 90 |
| `overflowAt` / `overflowModel` | 窗口已经接近供应商上限时临时用兜底模型返回成功回复以传递压缩信号；`overflowAt` 自动不低于 `roundLimit`，`overflowModel` 默认空，表示不用兜底 |
| `contextWindowTokens` | 客户端当前生效的上下文容量；默认 0，未设置时不启用 |
| `compactionRatio` | 客户端自动压缩比例；默认 0.95。信号值为 `floor(容量 × 比例) + 1` |
| `summaryPreamble` / `compactionPrompt` | 默认使用 Codex 摘要前缀和压缩提示词；只有适配其他已验证版本时才需要调整 |

所有模型 ID 都应替换成自己 Magpie 中的实际值。插件不创建路由组、不选择客户端模型，也不改全局压缩模型。让当前设置只对某个来源生效时，`models` 只填该来源专用路由组；同名模型在另一个来源下不会匹配。其他来源也可以参考 [通用 Options 示例](examples/options.json)，使用自己的专用路由组和阈值。

`contextWindowTokens` 与客户端配置必须一致；如果客户端设置了独立压缩阈值，要让信号超过该阈值。错误的值可能导致信号无效或提前压缩。

计数包含客户端发来的请求尝试和工具续接；同一次请求在 Magpie 内部的供应商重试不逐次计数。助手/工具历史校正可能让压缩提前触发，因此保护计数不等于 HTTP 请求数，也不等于用户发言数。需在真实供应商上限前保留余量。

## 数据与停用

状态保存在 `$XDG_CONFIG_HOME/magpie/plugins/context-guard/state.json`；未设置 XDG 时为 `~/.config/magpie/plugins/context-guard/state.json`。只保存 SHA-256 窗口键、计数、初始校正值和时间，最多 512 个窗口。不会持久化提示词、回复或 API Key。单个 Bun host 内串行写入；多网关进程共用状态目录尚未验证。

把 `enabled` 改为 `false` 或关闭插件即可停止。移除 GitHub 安装可使用 Magpie 插件界面或 `magpie plugin rm github:Moonofweisheng/magpie-save-xingchi-100`。终端操作的插件标识以 `magpie plugin list` 显示的安装来源为准，本地目录安装使用目录路径。启用本插件前，先关闭同一模型上的旧轮次保护插件。

## 验证范围

当前候选版已在 macOS 上通过 15 项单元测试，并在 Magpie `0.1.4526` / Bun `1.4.4` 的独立配置中通过 19 项本地模拟上游检查。覆盖流式和 JSON 信号、两次窗口切换后的第一条恢复路由、兜底、新窗口计数，以及其他模型/客户端不受影响。

这轮隔离检查由脚本构造窗口和压缩请求，不能替代真实 Codex 连续自动压缩验收。候选包尚未替换正在使用的插件，也没有完成其他操作系统、其他客户端或其他供应商实测。完整记录见 [验证说明](docs/VERIFICATION.md)。

开发命令和可复现宿主脚本见 [英文说明](README.md#development)，公开分发步骤见 [发布说明](docs/PUBLISHING.zh-CN.md)。
