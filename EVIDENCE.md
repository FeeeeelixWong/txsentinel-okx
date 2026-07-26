# TxSentinel Verification Evidence

This record separates reproducible evidence from product claims. It contains no credentials,
private keys, or wallet signatures.

## 1. Historical testnet x402 settlement

This transaction was completed before the production payment endpoint moved to X Layer Mainnet. It
proves the buyer, facilitator, and seller integration path; it is not presented as a mainnet
settlement.

| Field | Value |
| --- | --- |
| Explorer | [X Layer Testnet transaction](https://www.okx.com/web3/explorer/xlayer-test/tx/0x78865316d773400a223c0e76aced95c25def2fba3f0335b79ba64ff70354f68d) |
| Transaction hash | `0x78865316d773400a223c0e76aced95c25def2fba3f0335b79ba64ff70354f68d` |
| Chain | X Layer Testnet (`1952`, `0x7a0`) |
| Block / time | `36143837` / `2026-07-21T02:57:54.000Z` |
| Receipt status | `0x1` (success) |
| Call | EIP-3009 `transferWithAuthorization` |
| Token | test USD₮0 (`0x9e29b3aada05bf2d2c827af80bd28dc0b9b4fb0c`) |
| Amount | `10000` atomic units (`0.01`, 6 decimals) |
| Authorized buyer | `0x0934146ca4f8e611da0ef8bd295ee9f7e34741fe` |
| Seller / live `payTo` | `0x4a6aae28b27681856ae824af82fea87896ecc3ed` |
| Facilitator relayer | `0x40817a0d9043732d48823c05ab2ffb643ef8d90a` |

## 2. Current production payment terms

The live `POST https://txsentinel-okx.vercel.app/api/check-paid` endpoint returns HTTP `402` and an
x402 v2 `PAYMENT-REQUIRED` challenge. The current production option specifies:

1. Network: `eip155:196`
2. Asset: `0x779ded0c9e1022225f8e0630b35a9b54be713736`
3. Amount: `10000`
4. `payTo`: `0x4a6aae28b27681856ae824af82fea87896ecc3ed`

The amount is `0.01` USD₮0 at six decimals. No mainnet settlement transaction is claimed in this
record until a public transaction hash has been captured and independently verified.

## 3. X Layer Mainnet policy-anchor deployment

The reviewed `TxSentinelPolicyAnchor` artifact is deployed on X Layer Mainnet. The deployment
transaction succeeded, returned the contract address below, and the runtime bytecode read from the
official RPC matches the reproducible compiler artifact exactly.

| Field | Value |
| --- | --- |
| Explorer | [X Layer Mainnet contract](https://www.okx.com/web3/explorer/xlayer/address/0xd3d07614461f98b365b0e609ca21718995cb4f98) |
| Contract address | `0xd3d07614461f98b365b0e609ca21718995cb4f98` |
| Deployment transaction | [`0x4db42ec3853b346318b3a5d37cf9d71dcbeefe5e0d98cbf0a494dbc794175215`](https://www.okx.com/web3/explorer/xlayer/tx/0x4db42ec3853b346318b3a5d37cf9d71dcbeefe5e0d98cbf0a494dbc794175215) |
| Chain | X Layer Mainnet (`196`, `0xc4`) |
| Block | `66264337` |
| Receipt status | `0x1` (success) |
| Deployer | `0x232768dc54ee23f4a7c189d31d25bd8b29e42188` |
| Creation bytecode hash | `0x0d9f2e9056044d917d0976a6543f1a195a97801317260c74bbffe018196c6a81` |
| Runtime bytecode hash | `0xd81838ab32626c1956fe06fb9551718b0b40b16ad54079dba38612e811c3c763` |
| Runtime size | `3085` bytes |

The contract has no constructor arguments, administrator, upgrade path, custody path, or external
execution call. It records wallet-owned policy snapshots and receipt attestations; it does not
authorize or execute the protected transaction.

## 4. Why the historical transaction is TxSentinel evidence

At the time of the historical testnet settlement, the production endpoint advertised
`eip155:1952`, test USD₮0 at
`0x9e29b3aada05bf2d2c827af80bd28dc0b9b4fb0c`, amount `10000`, and the same `payTo` address.
The successful transaction and its ERC-20 `Transfer` event match those recorded terms. The input also
contains the authorized buyer, recipient, amount, validity window, nonce, and buyer signature used by
the EIP-3009 flow. The facilitator relayer submitting the transaction instead of the buyer is expected:
the buyer signs a request-bound authorization, while the facilitator verifies, settles, and pays gas.

## 5. Reproduce the historical chain check

Use the official X Layer Testnet RPC without any API credentials:

```bash
curl -sS https://xlayertestrpc.okx.com/terigon \
  -H 'content-type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getTransactionReceipt","params":["0x78865316d773400a223c0e76aced95c25def2fba3f0335b79ba64ff70354f68d"]}'
```

The receipt must have `status: "0x1"`. Its token `Transfer` log contains:

- topic 0: ERC-20 `Transfer(address,address,uint256)`
- topic 1: authorized buyer
- topic 2: seller / `payTo`
- data: `0x2710`, which is `10000` atomic units

## 6. Reproduce the mainnet anchor check

Use the official X Layer Mainnet RPC without API credentials:

```bash
curl -sS https://rpc.xlayer.tech \
  -H 'content-type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getTransactionReceipt","params":["0x4db42ec3853b346318b3a5d37cf9d71dcbeefe5e0d98cbf0a494dbc794175215"]}'

curl -sS https://rpc.xlayer.tech \
  -H 'content-type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getCode","params":["0xd3d07614461f98b365b0e609ca21718995cb4f98","latest"]}'
```

The receipt must have `status: "0x1"` and return the canonical contract address. The second result
must equal `deployedBytecode` in
[`public/contracts/TxSentinelPolicyAnchor.json`](./public/contracts/TxSentinelPolicyAnchor.json);
its Keccak-256 hash must equal the runtime hash above.

## 7. Other public evidence

- Live product: <https://txsentinel-okx.vercel.app>
- Buyer settlement lab: <https://txsentinel-okx.vercel.app/integrate.html>
- Formal paid endpoint: <https://txsentinel-okx.vercel.app/api/check-paid>
- Canonical policy-anchor deployment: [X Layer Mainnet transaction](https://www.okx.com/web3/explorer/xlayer/tx/0x4db42ec3853b346318b3a5d37cf9d71dcbeefe5e0d98cbf0a494dbc794175215)
- Historical testnet anchor metadata: [`public/contracts/deployment-testnet.json`](./public/contracts/deployment-testnet.json)
