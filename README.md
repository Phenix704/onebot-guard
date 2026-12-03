# onebot-guard

onebot-guard 是一个独立运行的 OneBot v11 WebSocket 网关。把它接在 QQ 协议端和机器人应用之间，就能给每个应用单独规定两件事：**哪些消息可以看，哪些操作可以做**。

例如，同一个 QQ 账号可以同时接入群聊机器人和只读记录器。机器人只看指定群，也只允许往这些群发言；记录器可以接收同一批消息，但发消息的请求会被网关拦下。两个应用各走自己的路由，可以分别启停。

## 一条消息如何经过网关

| 方向 | 网关检查什么 |
| --- | --- |
| QQ 协议端 → 应用 | 按路由匹配事件类型、群号和用户号。对消息还可以过滤关键词、正则或消息段，丢弃自身消息，并按群或用户限流、按消息 ID 去重。 |
| 应用 → QQ 协议端 | 校验应用身份、上游账号、Action 名称和参数。例如，允许 `send_group_msg` 时，还能限定目标群和允许发送的消息段。 |
| QQ 协议端 → 请求方 | 通过 `echo` 关联请求与回包。即使两个应用使用相同的 `echo`，各自也只收到自己的回包。 |

事件和 Action 分别授权，默认拒绝，拒绝规则优先。给应用开放某个群的消息，只授予了接收权限；要让它回复，还需为该群授权发送操作。支持的 Action 及参数限制见[权限说明](docs/permissions.md)。

## 快速接入

以下使用仓库自带的双后端配置，先接通默认启用的那条路由。准备一个已登录的 OneBot v11 协议端，以及一个能主动连接 WebSocket 的机器人应用。示例假设三者在同一台主机上。

### 1. 准备配置

```bash
git clone https://github.com/Phenix704/onebot-guard.git
cd onebot-guard
cp config/gateway.example.yaml config/gateway.yaml
```

编辑 `config/gateway.yaml`，将 `ACCOUNT_A` 换成机器人自己的 QQ 号，`GROUP_ALLOWED` 换成允许接入的群号，`USER_ALLOWED` 换成允许私聊的用户 QQ 号。保留引号，并同步替换接收和发送规则中出现的群号。完整字段见[示例配置](config/gateway.example.yaml)。

| 组件 | 按示例进行设置 |
| --- | --- |
| QQ 协议端 | 开启正向 WebSocket 服务，监听 `ws://127.0.0.1:3001`。网关主动连接，并通过 `get_login_info` 核对机器人 QQ 号。 |
| 主应用 | 将 OneBot 连接地址设为 `ws://127.0.0.1:3010`，由应用主动连接网关。 |
| 第二个应用（可选） | 连接 `ws://127.0.0.1:3030`。示例中该路由初始停用，可以稍后接入。 |

### 2. 设置凭据并启动

在启动网关的终端设置两个环境变量。`UPSTREAM_TOKEN` 填协议端配置的访问令牌，`GATEWAY_TOKEN` 填主应用连接网关时使用的令牌。应用通过 `Authorization: Bearer <token>` 请求头发送凭据。YAML 的 `token_env` 字段只填环境变量名。

使用 Bash 时，可以在提示符下输入令牌：

```bash
read -rsp 'UPSTREAM_TOKEN: ' UPSTREAM_TOKEN && echo
read -rsp 'GATEWAY_TOKEN: ' GATEWAY_TOKEN && echo
export UPSTREAM_TOKEN GATEWAY_TOKEN
```

选择一种启动方式：

| 运行环境 | 在仓库根目录执行 |
| --- | --- |
| 本机 Node.js 24 或更高版本 | `npm ci`，然后 `npm start` |
| Linux Docker Engine 与 Compose | `docker compose up -d --build` |

Compose 示例使用宿主机网络，网关可以直接访问宿主机的 `127.0.0.1:3001`。如果协议端或应用运行在独立的容器网络中，需要按实际网络调整地址和监听方式。两侧也都支持反向 WebSocket，连接方向见[配置与运行](docs/configuration.md)。

### 3. 验证接入

在网关所在主机的另一个终端运行：

```bash
curl -i http://127.0.0.1:3011/health
curl http://127.0.0.1:3011/stats
```

至少启用一条路由，且所有启用路由的两端均就绪时，`/health` 返回 **200**。如果返回 **503**，先看响应中启用路由两端的 `ready`：上游未就绪时检查协议端地址、令牌和账号，下游未就绪时检查应用是否已连到网关。示例中停用的第二条路由不影响健康检查。

接着用另一个 QQ 账号在允许的群里发一条文本，确认主应用收到了消息。若连接已就绪却收不到消息，查看 `/stats` 中的 `hits_by_rule` 和网关拒绝日志，核对命中的规则与群号。

## 一个账号接多个应用

每个下游端点有自己的身份（`principal`），并且只绑定一条路由。同一个上游可以被多条路由引用，每条路由独立选择策略。第二个应用如果只做记录，可以把它的端点设置为 `readonly: true`；即使复用主应用的策略，它的发送请求也会被拒绝。

- **同时启用两条路由**时，同一事件在每条路由上分别接受过滤。两边都获准接收且都有发送权限时，两个应用都可能回复。
- **在面板暂停一条路由**时，已有连接保留，网关停止向它转发事件。该应用发起的 Action 返回 `route_disabled`（`retcode: 1503`）。重新启用即可继续转发。

## Web 管理面板

面板默认关闭。设置 `webui.enabled: true` 并重启网关后，可在本机打开 `http://127.0.0.1:3012` 查看端点状态、路由和实时日志。需要登录编辑时，将 `webui.read_token_env` 指向已设置的环境变量，并开启 `webui.allow_policy_edit`。使用 Compose 时，还要把相应的环境变量传入容器。

| 改动 | 何时生效 |
| --- | --- |
| 事件过滤、Action 授权、限流规则 | 策略校验通过后热重载。无效配置会保留上一份有效策略。 |
| 面板「消息路由」里的接收开关 | 写回配置后立即生效。手工编辑 YAML 里的 `enabled` 则需重启。 |
| 新增端点、调整端口、更改路由绑定 | 保存后重启网关生效。 |

仓库的 Compose 文件默认以只读方式挂载 `./config`。保持默认挂载时，可在宿主机编辑 YAML。要通过面板保存配置或切换路由，配置目录需改为可写挂载，并允许容器内的 `node` 用户在该目录创建和重命名文件。详见[面板接口与访问控制](docs/webui.md)。

## 开发与文档

安装依赖后，运行 `npm run typecheck` 做 TypeScript 类型检查，运行 `npm test` 执行单元测试和使用模拟 OneBot 端点的集成测试。接入具体协议端或机器人框架时，仍需实测其握手方式和所用 Action。

- [架构设计](docs/architecture.md) · [技术栈与语言选择](docs/technology-stack.md)
- [配置与运行](docs/configuration.md) · [事件与 Action 权限](docs/permissions.md)
- [故障处理与运行指标](docs/failure-semantics.md) · [WebUI 接口](docs/webui.md)

## 许可证

[MIT](LICENSE)
