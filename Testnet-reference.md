Every public identifier Probono uses, with the file it comes from. Hedera identifiers have the form `0.0.<number>` and can be looked up on [HashScan](https://hashscan.io/testnet), a public explorer, or on the Mirror Node, Hedera's public REST API for ledger data. Nothing here is secret: keys, tokens and passwords are never listed.

## Hedera testnet

| What | Value | From |
| --- | --- | --- |
| Network | `testnet` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Mirror Node | `https://testnet.mirrornode.hedera.com` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| USDC token | [`0.0.429274`](https://hashscan.io/testnet/token/0.0.429274), 6 decimals | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Request feed topic | [`0.0.11726411`](https://hashscan.io/testnet/topic/0.0.11726411), memo `probono:requests:v1` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Receipt log topic, shared config | [`0.0.11726414`](https://hashscan.io/testnet/topic/0.0.11726414), memo `probono:receipts:v1` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Receipt log topic, public deployment | [`0.0.11730527`](https://hashscan.io/testnet/topic/0.0.11730527) | `RECEIPT_TOPIC` default in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| x402 facilitator | `https://api.testnet.blocky402.com` (Blocky402) | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Facilitator fee payer | [`0.0.7162784`](https://hashscan.io/testnet/account/0.0.7162784) | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Policy signer's operator | [`0.0.11700642`](https://hashscan.io/testnet/account/0.0.11700642) | Comment on `INDEXER_OPERATOR_ACCOUNT` in [`.env.example`](https://github.com/zelenevn/probono/blob/main/.env.example) |
| SaucerSwap V1 router | [`0.0.19264`](https://hashscan.io/testnet/contract/0.0.19264) | [`docs/decisions/0004-saucerswap.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0004-saucerswap.md) |
| WHBAR token | [`0.0.15058`](https://hashscan.io/testnet/token/0.0.15058) | [`docs/decisions/0004-saucerswap.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0004-saucerswap.md) |
| WHBAR/USDC pair, created by the team | [`0.0.11735415`](https://hashscan.io/testnet/contract/0.0.11735415) | [`docs/decisions/0004-saucerswap.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0004-saucerswap.md) |

Both topics have no admin key and no submit key: anyone can post to them, and nobody can change or delete what was posted.

## ENS on Sepolia

ENS names are read through ENS text records: key and value pairs a name's resolver stores, such as `hedera.account` or `status`.

| What | Value | From |
| --- | --- | --- |
| Chain | Sepolia, chain ID `11155111` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Parent name | `probono.eth` (ENSv2) | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Operator address, which writes every record | `0xA166AB3eA874981B6758D110F7640aDa73974824` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Namespaces | `labs.probono.eth`, `donors.probono.eth`, `providers.probono.eth` | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Index record | `agent-index` on each namespace name | [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json) |
| Resolver | Found through the Universal Resolver of viem's `sepolia` chain; no address is stored | [`ens/README.md`](https://github.com/zelenevn/probono/blob/main/ens/README.md) |
| Default Sepolia RPC | `https://ethereum-sepolia-rpc.publicnode.com` | `SEPOLIA_RPC_URL` default in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |

## Public service addresses

| Service | Address | From |
| --- | --- | --- |
| Platform | https://platform.probono-lab.app | `PLATFORM_FRONTEND_URL` default in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| Landing page | https://probono-lab.app | [`README.md`](https://github.com/zelenevn/probono/blob/main/README.md) |
| Provider gateway | https://probono-api.zlnck.dev | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| Policy signer | https://probono-signer.zlnck.dev | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| Indexer | https://probono-indexer.zlnck.dev | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| Platform API | https://probono-platform-api.zlnck.dev | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| Web runner | https://probono-web-runner.zlnck.dev | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |
| Auditor | https://probono-auditor.zlnck.dev | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) |

The platform API's `GET /config` returns the identifiers the public deployment uses right now: the policy signer's address and public key, both topics, USDC, the facilitator's fee payer, the swap router, WHBAR and the pair.

## The public deployment and the local stack

The two run the same code with different settings.

| | Public deployment | Local stack |
| --- | --- | --- |
| Request feed | `0.0.11726411`, the shared topic | A scratch topic `setup.sh` creates |
| Receipt log | `0.0.11730527` unless `RECEIPT_TOPIC` says otherwise | A scratch topic `setup.sh` creates |
| Provider names | ENS on Sepolia (`PROBONO_NAME_SOURCE=ens`) | A stand-in name file (`PROBONO_NAME_SOURCE=file`), allowed only on scratch topics |
| Model sold | Anthropic models through the simple adapter (`SIMPLE_ADAPTER_MODELS` default `anthropic:claude-haiku-5-5,anthropic:claude-opus-5-5`) | `llama3.2:3b` on Ollama, unless `LOCAL_MODEL` names another |
| Policy and refund keys | The live keys | Throwaway keys `setup.sh` generates |
| Accounts | Real testnet accounts | Throwaway accounts, deleted by `teardown.sh` |

Sources: [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml), [`deploy/local/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/local/compose.yaml), [`deploy/local/README.md`](https://github.com/zelenevn/probono/blob/main/deploy/local/README.md).
