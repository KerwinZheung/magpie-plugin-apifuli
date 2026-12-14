# magpie-plugin-apifuli

magpie provider 插件，对接 [APIFULI（apifuli.com）](https://apifuli.com/dashboard)。Sub2API 架构的 OpenAI 兼容网关。

## 功能

- **邮箱密码登录**：站点未开 Turnstile / 腾讯 / 阿里云验证码，可纯 HTTP 换 JWT。开启两步验证（TOTP）的账号不支持，请改用 API key 方式。
- **key 处理**：登录时拉取账号下所有 key，有就全部复用；账号下一把 key 都没有时才新建一把固定名 `magpie-1` 的 key。探测 `/v1/models` 只用于挑优先级，不判定有无。
- **key 名称作别名**：模型名显示成 `AF-<key名称>-<实际模型>`，同名模型在不同 key 下各自独立展示。
- **按 key 路由**：请求时 `loader` 自动切换到对应 key 并还原真实模型名。
- **每日签到**：对接 dashboard 的签到接口 `GET/POST /api/v1/redeem/checkin`，用面板 JWT，奖励为人民币额度。已接入 magpie `auth.checkin`，开启自动签到后每个北京时间日自动签到。
- **余额显示**：读 `/auth/me` 的余额与并发上限。
- **登录过期提示**：token 失效时返回 `signIn: "expired"`，magpie 会提示重新登录；refresh token 轮换后自动写回。

## 上下文窗口（v0.2.0 新）

规则很简单：**不设置默认 200K，设置了就完全按你设置的来**（不会被插件默认值压回去）。

优先级（从高到低）：

1. magpie 单模型设置：`magpie model context <provider>/<model> 1m`
2. magpie 整站设置：`magpie model context "<provider>/*" 300k`
3. 插件配置项里的 `contextWindow`（可选）
4. 什么都不设 → **200000**（200K）

支持**多个模型不同的上下文长度**，例如 A 模型 1M、B 模型 300K：

```powershell
magpie model context apifuli/gpt-6.1-sol 1m
magpie model context apifuli/gpt-5.2 300k
magpie model spec apifuli/gpt-6.1-sol   # 验证：context 1000000
```

插件配置项（可选，一般不用动）：

```json
{ "contextWindow": 512000, "outputWindow": 64000, "contexts": { "gpt-6.1-sol": 1050000 } }
```

输出窗口（output）同理：整站/单模型设置生效，默认 32000。

## 安装

插件短名是 `apifuli`，与安装路径和系统无关。用 GitHub spec 安装：

```bash
magpie plugin add github:KerwinZheung/magpie-plugin-apifuli
magpie plugin login apifuli
```

也可在 magpie「插件 → 发现 → 非官方插件 / GitHub」搜索 `apifuli`。

所有管理命令都用插件短名，不要写本机文件路径：

```bash
magpie plugin options apifuli
magpie plugin off apifuli
magpie plugin on apifuli
magpie plugin rm apifuli
```

改完插件源码后重载：`magpie plugin off apifuli` 然后 `magpie plugin on apifuli`。

## 签到开关

在 magpie 设置里开启该 provider 的自动签到（`pluginCheckins.apifuli`）。

## 已知限制

- 若账号开启两步验证（TOTP），账号密码登录不支持，请改用「API key」方式。
- 站点注册需要邀请码，本插件不处理注册，只处理登录。

## 接口说明（供排查）

面板 API：`https://apifuli.com/api/v1`，网关 API：`https://apifuli.com/v1`。

签到：

```text
GET  /api/v1/redeem/checkin?month=YYYY-MM&page=1&page_size=20   # 状态
POST /api/v1/redeem/checkin                                      # 签到，无 body
```

状态响应字段：`enabled`、`checked_in`、`reward`、`consecutive_days`、`streak_day`、`calendar`、`history`。签到响应字段：`reward`。
