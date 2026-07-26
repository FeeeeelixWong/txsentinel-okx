<p align="right"><a href="README.md">English</a> · <strong>简体中文</strong></p>

# 🛡️ TxSentinel

[![CI](https://github.com/FeeeeelixWong/txsentinel-okx/actions/workflows/ci.yml/badge.svg)](https://github.com/FeeeeelixWong/txsentinel-okx/actions/workflows/ci.yml)

> 面向自主智能体的确定性交易策略防火墙。

在智能体签署链上操作之前，TxSentinel 会评估操作意图、策略限制和外部提供的模拟证据。
免费预检只返回用于分流的粗粒度状态；正式 x402 服务在结算后返回可解释的 `ALLOW`、
`HOLD` 或 `DENY` 决策凭证。两条路径都不托管资产、不签署被检查交易，也不负责广播交易。

## 🔗 快速入口

| 功能 | 链接 | 用途 |
| --- | --- | --- |
| 🚀 在线产品 | [打开 TxSentinel](https://txsentinel-okx.vercel.app) | 查看产品概览和引导式工作流 |
| 🧪 免费预检 | [预检链上操作](https://txsentinel-okx.vercel.app/evaluate.html) | 测试非正式的 `READY`、`REVIEW` 和 `BLOCKED` 状态 |
| ⛓️ 链上控制台 | [在 X Layer 上验证](https://txsentinel-okx.vercel.app/onchain.html) | 注册策略并锚定付费正式凭证 |
| 🔌 集成指南 | [接入智能体](https://txsentinel-okx.vercel.app/integrate.html) | 接入智能体或钱包工作流 |
| 📡 免费预检 API | [`POST /api/preflight`](https://txsentinel-okx.vercel.app/api/preflight) | 只返回粗粒度状态，不返回正式证据或凭证哈希 |

**项目状态：** `TxSentinel #6828` 已在 OKX.AI 上架并处于活跃状态，两个 API 服务均已上线，
且可获得任务推荐。<br>
**参赛项目：** OKX.AI Genesis Hackathon

## 📚 项目文档

- [可视化产品指南](docs/VISUAL_GUIDE.md)
- [架构与信任边界](ARCHITECTURE.md)
- [API 协议](docs/API.md)
- [项目来源与署名声明](NOTICE.md)
- [买方、卖方与被检查交易](#buyer-seller-zh)
- [端到端 x402 角色交互](#x402-interaction-zh)
- [策略常见问题](#policy-faq-zh)

## 🗺️ 一张图看懂产品

![TxSentinel 产品流程](docs/assets/product-overview.svg)

1. 智能体构造一笔链上操作，并在钱包签名前运行免费、非正式预检。
2. 预检只返回用于分流的 `READY`、`REVIEW` 或 `BLOCKED`。
3. 合法的正式请求通过 OKX x402 付费门槛后，才返回带确定性证据的 `ALLOW`、`HOLD` 或 `DENY`。
4. 钱包可以单独执行获得 `ALLOW` 的操作，也可以选择把付费凭证锚定到 X Layer。

## ⛓️ 哪些内容会上链？

![TxSentinel 链上交互流程](docs/assets/onchain-sequence.svg)

`registerPolicy` 不会授权代币，也不会转移资产。它只会把钱包地址与策略哈希和版本绑定。
`anchorReceipt` 只保存决策证据，不会执行被评估的链上操作。

## 🎯 为什么需要 TxSentinel？

智能体钱包让自动执行链上操作成为可能，但缺少签名前策略边界的自动化是不安全的。
大多数交易模拟器回答的是一笔交易“能否执行”，TxSentinel 回答的是智能体在特定授权范围内
“是否应该执行”这笔交易。

每一份**正式付费决策结果**都包含：

- 标准化后的操作和不可变的策略快照
- 结构化规则证据和确定性风险分数
- 操作摘要和 SHA-256 凭证哈希
- 不包含私钥、签名权限或交易广播能力

## ⚡ 快速体验

```bash
curl -sS https://txsentinel-okx.vercel.app/api/preflight \
  -H 'Content-Type: application/json' \
  -d '{
    "chain":"xlayer",
    "operation":"transfer",
    "to":"0x4a6aae28b27681856ae824af82fea87896ecc3ed",
    "amountUsd":25,
    "policy":{"maxSpendUsd":100,"requireSimulation":true},
    "simulation":{"status":"succeeded","estimatedFeeUsd":0.01}
  }'
```

免费响应只包含 `READY`、`REVIEW` 或 `BLOCKED`、建议下一步和明确的能力限制；它只执行
轻量 readiness 筛查，不返回正式决策、风险分、规则证据、`actionDigest` 或 `receiptHash`。
`READY` 不等于 `ALLOW`：收款人名单、合约验证、滑点、手续费和完整标准化 Policy 仍由正式
付费路由检查。`/api/check` 地址保留为免费预检的兼容入口，因为已经上架的 OKX.AI
服务指向该公开接口。

## 🚦 正式决策模型

| 决策 | 含义 | 典型规则 |
| --- | --- | --- |
| `ALLOW` | 所有约束均通过 | 转账金额和手续费均在限制范围内 |
| `HOLD` | 需要人工确认或补充上游证据 | 金额上限、白名单、模拟、合约、滑点、手续费 |
| `DENY` | 操作违反硬性安全边界 | 不支持的网络、黑名单地址、执行回滚、无限授权 |

当前支持 X Layer、Ethereum、Base 和 Solana；支持转账、兑换、代币授权和合约调用。

## 👤 策略归属

| 层级 | 控制方 | 示例 |
| --- | --- | --- |
| 用户策略 | 策略所有者 | 支出上限、地址名单、模拟要求、滑点和手续费限制 |
| 系统安全边界 | TxSentinel | 严格数据结构、支持的操作、非负数检查、确定性标准化 |
| 链上快照 | X Layer 合约 | 所有者、策略哈希、版本、修订号、启用状态和凭证 |

当前链上演示会注册经过审核的标准 Policy v1。更新策略时修订号会递增，已经按旧版本锚定的
凭证不会被后续更新改变。

## 🔌 OKX 集成

TxSentinel 将免费预检和正式付费服务设计为两个能力不同的入口：

1. `POST /api/preflight` 是免费、非正式的 readiness 检查，只执行基础筛查并返回 `READY`、
   `REVIEW` 或 `BLOCKED`，不会产生正式证据或凭证哈希。
2. `POST /api/check-paid` 是正式策略产品，返回 `ALLOW`、`HOLD` 或 `DENY`、详细规则证据、
   风险分、稳定哈希以及 x402 结算凭证。

付费路由会在 x402 中间件之前完成请求校验和确定性预计算。格式错误会直接返回 HTTP `422`，
不会生成付款 challenge。合法的未付款请求才会收到 HTTP `402` 和 `PAYMENT-REQUIRED`；
OKX Wallet 签名并携带 `PAYMENT-SIGNATURE` 重试后，服务返回正式结果和 `PAYMENT-RESPONSE`。

完整信任边界见 [ARCHITECTURE.md](ARCHITECTURE.md)，请求格式见 [docs/API.md](docs/API.md)。

<a id="buyer-seller-zh"></a>

## 💱 买方、卖方与被检查交易

![TxSentinel 买方与卖方角色](docs/assets/x402-buyer-seller.svg)

付费接口中会同时出现两类金额，不能混为一谈：

1. **x402 服务费：** 调用 TxSentinel 付费策略接口的费用。价格、收款地址和可接受币种由卖方控制。
2. **被检查交易：** 智能体希望执行的交易提案。买方智能体提交 `to`、`amountUsd` 等字段，用户 Policy 决定这笔交易是否可以继续。

### 每项内容由谁控制？

| 内容 | 控制方 | 买方操作 |
| --- | --- | --- |
| x402 服务价格 | 卖方在服务端配置 | 查看报价，但不能调低价格 |
| x402 收款地址（`PAY_TO_ADDRESS`） | 卖方在服务端配置 | 核对收款人，但不能重定向 |
| 可接受支付币种 | 卖方公布支持列表 | 从 USD₮0、USDG、USDC 中选择一种 |
| 被检查交易的 `to`、`amountUsd` | 买方、用户或获授权智能体 | 在钱包签名前提交交易提案 |
| Policy 限制 | Policy 所有者 | 智能体不能自行放宽规则 |
| 支付授权 | 买方钱包 | 每次支付都明确批准或拒绝 |
| 策略结果与凭证 | TxSentinel | 获得确定性的 `ALLOW`、`HOLD` 或 `DENY` 证据 |

### 卖方如何操作？

1. 在服务端配置 facilitator 凭证、`X402_PRICE`、`PAY_TO_ADDRESS` 和可接受币种。
2. 开放受保护接口；TxSentinel 通过标准 HTTP 402 challenge 返回这些服务端条款。
3. 买方批准精确条款后完成收款，再返回付费策略结果和结算凭证。

当前线上版本是**单卖方实现**：TxSentinel 本身就是卖方，配置保存在部署环境变量中。
生产级多卖方版本需要增加钱包验权的卖方后台，并根据服务端 `sellerId` 配置加载价格、
收款地址和币种，而不是把这些字段开放给买方修改。

### 买方如何操作？

1. 智能体先调用免费预检，只获得粗粒度 readiness，不会获得正式凭证材料。
2. 需要正式报告时，再向付费路由提交同一提案；格式错误会在付款前停止，合法请求才会收到卖方条款。
3. 买方选择一种支持的币种，核对金额和收款人，并在 OKX Wallet 中明确批准 EIP-3009 授权。
4. 结算成功后，买方获得正式策略决策、详细证据、确定性哈希和可验证付款凭证。

这种分工既能防止买方把服务费改成零或替换收款地址，也保留了买方或智能体定义被检查交易的能力。

<a id="x402-interaction-zh"></a>

### 端到端 x402 角色交互

![TxSentinel 端到端 x402 交互时序](docs/assets/x402-interaction-sequence.svg)

- **第 1–2 步：** 卖方配置服务，并开放免费预检和正式付费路由。
- **第 3–4 步：** 免费预检返回粗粒度 readiness，不调用钱包，也不返回正式证据或哈希。
- **第 5–15 步：** 付费路由先在链下校验和预计算，再返回 402；买方授权结算后获得正式决策与确定性凭证。
- **第 12–13 步：** x402 服务费在 X Layer 上结算至卖方控制的 `payTo` 地址。
- **第 16–17 步：** 买方可以选择将付费策略凭证哈希单独锚定到 X Layer。这笔可选证据交易不会执行被检查交易，也不会让 TxSentinel 托管资产。

被检查交易始终只是一份提案。`ALLOW` 表示买方钱包或智能体工作流可以继续，但
TxSentinel 本身不会签名或广播该交易。

## 🧑‍💻 本地开发

```bash
npm install
npm test
npm run check
npx vercel@53.4.0 dev --listen 8791
npm run smoke
```

测试覆盖策略边界、预检信息限制、凭证确定性、付款前拒绝和 HTTP 行为。Smoke 测试会对
运行中的部署执行三种粗粒度预检状态，并检查 x402 服务状态。

## 💳 启用官方 x402

```bash
cp .env.example .env.local
# 填写 OKX_API_KEY、OKX_SECRET_KEY、OKX_PASSPHRASE 和 PAY_TO_ADDRESS
npx vercel@53.4.0 env add OKX_API_KEY production
npx vercel@53.4.0 env add OKX_SECRET_KEY production
npx vercel@53.4.0 env add OKX_PASSPHRASE production
npx vercel@53.4.0 env add PAY_TO_ADDRESS production
```

生产接口通过标准 `accepts[]` challenge 提供 X Layer 主网（`eip155:196`）USD₮0。
价格仍使用美元字符串，OKX 官方 SDK 会自动换算为六位精度的 USD₮0 原子单位。
每次支付都必须由钱包重新明确确认。

| 生产资产 | 合约 | EIP-712 域 | 精度 |
| --- | --- | --- | ---: |
| USD₮0 | [`0x779d…3736`](https://www.okx.com/web3/explorer/xlayer/address/0x779ded0c9e1022225f8e0630b35a9b54be713736) | `USD₮0` / `1` | 6 |

### 真实结算准备度

| 条件 | 状态 |
| --- | --- |
| OKX.AI 服务商上架状态 | ✅ `TxSentinel #6828` 已上架、处于活跃状态并可获得任务推荐 |
| 已上架免费 API 服务 | ✅ `Transaction Policy Check`（免费预检），接口为 [`/api/check`](https://txsentinel-okx.vercel.app/api/check) |
| 已上架付费 API 服务 | ✅ `Mainnet Policy Check`，单次价格为 `0.01 USDT` |
| 官方 OKX x402 中间件与 EVM 方案 | ✅ 已完成 |
| 公开付费接口 | ✅ 已部署至 [`/api/check-paid`](https://txsentinel-okx.vercel.app/api/check-paid) |
| X Layer 主网配置（`eip155:196`） | ✅ 已完成 |
| X Layer 主网 USD₮0（`0x779d…3736`） | ✅ 已完成 |
| Vercel 中的 OKX Developer Portal API 凭证 | ✅ 已作为加密生产环境变量配置 |
| `PAY_TO_ADDRESS` EVM 收款地址 | ✅ 已出现在线上 402 challenge 中 |
| OKX Wallet 浏览器买方流程 | ✅ 已上线至 [`/integrate.html`](https://txsentinel-okx.vercel.app/integrate.html) |
| 主网 402 challenge 验证 | ✅ 已由自动测试与生产冒烟检查覆盖 |
| X Layer 主网付费结算 | ✅ [`0x814605ad…429f964b`](https://www.okx.com/web3/explorer/xlayer/tx/0x814605ad063ab51ab59c11e5d67e3c41673075e5b7b57c6b34bf95e2429f964b)，`0.01` USD₮0 |
| X Layer 主网凭证锚定合约 | ✅ 已部署并完成字节码核验 |

### 已验证的 X Layer 主网 x402 结算

2026-07-26，买方 `0x2327…2188` 通过 OKX Wallet 确认了一份与请求绑定的 EIP-3009
授权。生产环境 `/api/check-paid` 返回 HTTP `200`、成功的 `PAYMENT-RESPONSE` 和确定性的
`ALLOW` 决策。公开的代币 `Transfer` 事件进一步独立证明了买方、收款方、币种和金额。

| 字段 | 链上验证值 |
| --- | --- |
| 网络 | X Layer 主网，`eip155:196` |
| 交易 | [`0x814605ad…429f964b`](https://www.okx.com/web3/explorer/xlayer/tx/0x814605ad063ab51ab59c11e5d67e3c41673075e5b7b57c6b34bf95e2429f964b) |
| 状态 / 区块 | 成功 / `66291038` |
| 币种 | USD₮0，[`0x779d…3736`](https://www.okx.com/web3/explorer/xlayer/address/0x779ded0c9e1022225f8e0630b35a9b54be713736) |
| 金额 | `10,000` 原子单位 = `0.01` USD₮0 |
| 授权买方 | `0x232768dc54ee23f4a7c189d31d25bd8b29e42188` |
| 卖方 / `payTo` | `0x4a6aae28b27681856ae824af82fea87896ecc3ed` |
| Facilitator relayer | `0x971309ca2031d3f1ebb7de1e27de266de4fe329c` |
| 策略结果 | `ALLOW`，风险分 `0` |
| TxSentinel 凭证 | `0x043cdf46f9c2941e717de1f2ec77d1e223095df470367504cdd7353b0de9a48a` |

### 历史测试网集成证明

切换生产主网前，浏览器买方流程曾通过官方 x402 路径完成一笔真实测试网结算。
facilitator 代为提交 EIP-3009 `transferWithAuthorization` 调用，所以顶层交易发送方是 facilitator
relayer；代币 `Transfer` 事件则直接证明了经买方授权的买方到卖方转账。该记录用于证明
集成路径，当前生产接口已经改为 X Layer 主网。

| 字段 | 链上验证值 |
| --- | --- |
| 网络 | X Layer 测试网，chain ID `1952` |
| 交易 | [`0x78865316…f70354f68d`](https://www.okx.com/web3/explorer/xlayer-test/tx/0x78865316d773400a223c0e76aced95c25def2fba3f0335b79ba64ff70354f68d) |
| 状态 / 区块 | 成功 / `36143837` |
| 币种 | test USD₮0，[`0x9e29…fb0c`](https://web3.okx.com/zh-hans/explorer/x-layer-testnet/address/0x9e29b3aada05bf2d2c827af80bd28dc0b9b4fb0c) |
| 金额 | `10,000` 原子单位 = `0.01` test USD₮0 |
| 授权买方 | `0x0934146ca4f8e611da0ef8bd295ee9f7e34741fe` |
| 卖方 / `payTo` | `0x4a6aae28b27681856ae824af82fea87896ecc3ed` |
| Facilitator relayer | `0x40817a0d9043732d48823c05ab2ffb643ef8d90a` |

币种、金额、网络和收款方均与切换生产主网前记录的测试网 `PAYMENT-REQUIRED`
challenge 一致；当前线上接口已经提供 X Layer 主网支付条款。验证方法和当前条款见
[可复核证据记录](./EVIDENCE.md)。

打开 `/integrate.html` 中的在线结算实验区，即可用 OKX Wallet 在 X Layer 主网跑通
`402 → 检查余额 → 签名 → 重试 → 结算`。页面会先检查主网 USD₮0 余额和网络，
满足要求后才会开启明确的支付确认按钮。具体步骤参考
[OKX 官方卖方 SDK 指南](https://web3.okx.com/zh-hans/onchainos/dev-docs/payments/service-seller-sdk)。

## 🔗 X Layer 凭证锚定

可选合约 `TxSentinelPolicyAnchor` 用于存储不可变的策略版本快照和确定性凭证哈希。
打开 `/onchain.html`，连接 OKX Wallet 后可以验证标准 X Layer 主网部署、注册 Policy v1、
加载同一浏览器中最新的付费 x402 正式凭证并锚定其哈希。合约不能持有或转移资产，也不会获得签名权限。

- X Layer 主网标准合约：[`0xd3d07614461f98b365b0e609ca21718995cb4f98`](https://www.okx.com/web3/explorer/xlayer/address/0xd3d07614461f98b365b0e609ca21718995cb4f98)
- 部署交易：[`0x4db42ec3...4175215`](https://www.okx.com/web3/explorer/xlayer/tx/0x4db42ec3853b346318b3a5d37cf9d71dcbeefe5e0d98cbf0a494dbc794175215)
- 部署区块：`66264337`
- 创建字节码哈希：`0x0d9f2e9056044d917d0976a6543f1a195a97801317260c74bbffe018196c6a81`
- Runtime bytecode hash：`0xd81838ab32626c1956fe06fb9551718b0b40b16ad54079dba38612e811c3c763`

此前的 X Layer 测试网部署记录保存在
[`deployment-testnet.json`](./public/contracts/deployment-testnet.json)，仅用于历史溯源。

```bash
npm run contract:compile
npm run contract:lint
npm run contract:test
```

<a id="policy-faq-zh"></a>

## ❓ 策略常见问题

### 1. 一个钱包可以拥有多个 Policy 吗？

**可以。** Policy 按 `(owner address, policyKey)` 存储。同一个钱包可以使用不同的
`policyKey` 注册多个相互独立的 Policy。每个 Policy 都有自己的规则哈希、版本、修订号、
启用状态、代理权限和凭证历史。由于每个钱包的命名空间相互隔离，不同钱包也可以使用相同的
应用级 `policyKey`。

### 2. Policy 可以更新吗？

**可以。** Policy 所有者可以调用 `updatePolicy`，提交新的规则哈希和版本哈希。每次更新都会
增加修订号。更新一个已经停用的 Policy 不会自动重新启用它。

历史凭证不会因为 Policy 更新而改变。每份凭证都会保存决策发生时的策略哈希、版本哈希和
修订号，因此可以形成可审计的历史快照。

### 3. 谁可以更新或停用 Policy？

只有 Policy 所有者钱包可以更新规则、修改启用状态或管理代理地址。获得授权的代理地址只能为
对应 Policy 锚定凭证，不能修改 Policy 的规则或状态。

### 4. Policy 会自动过期吗？

**不会。** 当前合约没有自动过期时间字段。Policy 注册后会保持启用，直到所有者调用
`setPolicyActive(policyKey, false)`。之后也可以调用 `setPolicyActive(policyKey, true)` 重新启用。

### 5. Policy 可以删除，或者用同一个 key 重新注册吗？

**不可以。** 链上 Policy 记录不会被删除，已经存在的 `(owner, policyKey)` 也不能重复注册。
所有者可以更新现有 Policy、将其停用，或者使用新的 `policyKey` 注册另一个 Policy。
这样可以避免历史凭证失去对应的策略身份。

### 6. 当前网页控制台开放了所有这些能力吗？

**还没有。** 已部署合约支持多个 Policy、规则更新、启停控制和 Policy 级代理授权。
当前黑客松控制台只展示一个经过审核的标准 Policy v1，以便评委快速验证完整的注册和凭证流程。

## 🔒 安全边界

TxSentinel 是只读策略服务。它会在付款前拒绝未知字段、限制付费接口的请求体大小、从不接收
私钥字段，并且不能签名或广播交易。免费预检不会返回正式证据或凭证哈希。外部提交的模拟
结果只会被标记为“证据”，不会被描述成 TxSentinel 自行执行的 RPC 模拟。

## 🗂️ 仓库结构

```text
api/preflight.js      免费、非正式 readiness 预检接口
api/check.js          为 ASP 链接保留的已弃用预检别名
api/check-paid.js     带付款前校验的正式 OKX x402 策略接口
lib/preflight.js      粗粒度响应与信息边界
lib/policy.js         纯函数策略与凭证引擎
public/               产品概览、四步评估器、链上控制台和集成指南
contracts/            非托管 X Layer 策略凭证合约
scripts/smoke.mjs     部署 Smoke 测试
test/                 策略和 HTTP 合约测试
```

## ✅ 当前状态

- ✅ 免费预检与正式付费 API 分层：已完成
- ✅ ASP `#6828`：已上架、处于活跃状态并可获得 OKX.AI 任务推荐
- ✅ 两个 OKX.AI API 服务已上线；截至 2026-07-26，平台记录为 `7` 次服务销售/调用
- ✅ 官方 x402 服务端集成：已实现
- ✅ x402 卖方配置：facilitator 凭证和 `PAY_TO_ADDRESS` 已在线
- ✅ 浏览器买方流程：报价、OKX Wallet 连接、余额检查、签名、重试和回执展示已实现
- ✅ 主网 x402 结算证明：[OKX Wallet 授权已在 X Layer 主网完成结算](https://www.okx.com/web3/explorer/xlayer/tx/0x814605ad063ab51ab59c11e5d67e3c41673075e5b7b57c6b34bf95e2429f964b)
- ✅ 历史 x402 结算证明：[已由买方确认并在 X Layer 测试网验证](https://www.okx.com/web3/explorer/xlayer-test/tx/0x78865316d773400a223c0e76aced95c25def2fba3f0335b79ba64ff70354f68d)
- ✅ 标准凭证锚定合约：[已部署至 X Layer 主网并完成字节码核验](https://www.okx.com/web3/explorer/xlayer/address/0xd3d07614461f98b365b0e609ca21718995cb4f98)
