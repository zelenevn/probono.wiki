The provider gateway is the program a provider runs in front of its own model to sell chat completions, one paid HTTP request at a time. It speaks the OpenAI chat format and takes payment with x402, a protocol where the server answers an unpaid request with HTTP 402 and a price, and the caller repeats the request with a signed payment attached. The code is in [`backend/provider-gateway`](https://github.com/zelenevn/probono/tree/main/backend/provider-gateway). The full paid-call flow, with the policy signer's part, is on [Payments](https://github.com/zelenevn/probono/wiki/Payments).

## What it is for

- It quotes a price for each chat request from a price file, by output-size tier. A request without an output limit is priced at the top tier, and the gateway adds that tier's `max_tokens` to the body.
- It asks an x402 facilitator, a service that checks and submits such payments (Blocky402 by default), to verify the payment. It then calls its one upstream, the OpenAI-compatible model server behind it, and only after the upstream answers has the facilitator settle the payment. A failed upstream call is not charged.
- It sends the answer only after the Mirror Node, Hedera's public read API, shows the payment as `SUCCESS` with the expected payee and amount. If that check fails, the caller has paid and the answer is withheld; there is no refund.
- When receipts are on, it posts one `usage.receipt` per served call to the receipt log, a Hedera Consensus Service topic (an append-only public message log).

It sells only models that the upstream lists and the price file prices.

## What it holds and what it is trusted with

- **The upstream key**, sent to the upstream as a bearer token. The gateway does not follow redirects, replaces the key in upstream bodies with `[redacted]`, and never returns an upstream 401 or 403 body.
- **The payee account's private key, when receipts are on.** With `PROVIDER_GATEWAY_ACCOUNT_KEY` set, the gateway starts a Hedera client signed by the payee account (`PROVIDER_GATEWAY_PAY_TO`). At start it compares the key with the one the Mirror Node shows for that account and refuses to start on a mismatch. A Hedera account has one key for everything, so this key can also spend the provider's earnings. Without the key the gateway holds no Hedera key and only names the payee.
- **Fees.** The facilitator's fee payer pays the network fee of each payment. The payee account pays the fee of each receipt message, so it needs HBAR even when it is paid in USDC.
- **No refund and no rate limit.** The replay guard lives in memory and is lost on restart.

Receipts are written to a directory first and posted by a background worker, so a restart does not lose them. Four of their fields follow provisional rules: `reqHash` is the SHA-256 of the request body as sent, `resHash` the SHA-256 of the first answer's text, `seed` the request's `seed` (0 without one), and `modelHash` is 64 zeros, because the gateway does not know what its upstream runs. `grantId` is left out, because the request does not carry one. The auditor therefore cannot check these receipts.

**The simple adapter** ([`backend/simple-adapter`](https://github.com/zelenevn/probono/tree/main/backend/simple-adapter)) is an optional upstream that serves vendor models (Anthropic, OpenAI) through each maker's own API. It holds the vendor API keys, so the provider gateway and labs never see them. It takes no payment and has no prices or receipts; it only checks a shared secret from the gateway. It is demo only: reselling vendor models needs the vendors' written approval, and a provider that serves them is listed as unaudited.

## Its interface

| Method and path | Meaning |
| --- | --- |
| `POST /v1/chat/completions` | Paid. 402 with the price without a payment; the upstream's answer after a confirmed payment |
| `GET /v1/models` | Free. The upstream's models that have a price |
| `GET /healthz` | Free. Answers `ok` |
| `GET /openapi.json` | Free. The OpenAPI 3.1 description |
| `GET /docs` | Free. Swagger UI for that description; it cannot sign a payment |

## The settings that change its behaviour

- `PROVIDER_GATEWAY_UPSTREAM_URL`: the upstream's base URL.
- `PROVIDER_GATEWAY_UPSTREAM_KEY`: the bearer token sent to the upstream.
- `PROVIDER_GATEWAY_PAY_TO`: the Hedera account that is paid.
- `PROVIDER_GATEWAY_ASSET`: `0.0.0` for HBAR, or a token ID such as USDC.
- `PROVIDER_GATEWAY_PRICES_FILE`: the price file, read once at start.
- `PROVIDER_GATEWAY_PUBLIC_URL`: the address callers use, quoted in the 402.
- `PROVIDER_GATEWAY_FACILITATOR_URL` and `PROVIDER_GATEWAY_FEE_PAYER`: the facilitator and its fee-paying account.
- `PROVIDER_GATEWAY_MIRROR_URL`: the Mirror Node it checks payments against.
- `PROVIDER_GATEWAY_UPSTREAM_TIMEOUT`: the deadline for one upstream call; it must fit inside the payment's validity window.
- `PROVIDER_GATEWAY_CONFIRM_TIMEOUT`: how long it waits for the Mirror Node.
- `PROVIDER_GATEWAY_MAX_IN_FLIGHT`: how many paid requests run at once.
- `PROVIDER_GATEWAY_ACCOUNT_KEY`: the payee account's key; setting it turns receipts on.
- `PROVIDER_GATEWAY_PROVIDER_NAME`: the provider's ENS name, written into each receipt.
- `PROVIDER_GATEWAY_RECEIPT_TOPIC`: the topic receipts are posted to.
- `PROVIDER_GATEWAY_RECEIPTS_DIR`: where receipts wait until they are posted.

The simple adapter's own settings that matter here are `SIMPLE_ADAPTER_SECRET` (shared with the gateway as its upstream key), `SIMPLE_ADAPTER_MODELS` (the allow-list of models) and `SIMPLE_ADAPTER_MAX_TOKENS` (the highest output limit it accepts).

## Where it runs

| | Public deployment | Local stack |
| --- | --- | --- |
| Compose file | [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml) | [`deploy/local/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/local/compose.yaml) |
| Address | https://probono-api.zlnck.dev | http://127.0.0.1:8083 |
| Upstream | The simple adapter, on the stack's private network only, selling `claude-haiku-5-5` and `claude-opus-5-5` | Ollama with `llama3.2:3b`, unless `LOCAL_MODEL` names another |
| Asset | Testnet USDC `0.0.429274` | Testnet USDC |
| Prices | [`deploy/dokploy/config/prices.json`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/config/prices.json): three tiers per model | One tier of 256 output tokens at 0.001 USDC, written by `setup.sh` |
| Receipts | On only when the key is set in the deployment's environment; topic `0.0.11730527` by default (`RECEIPT_TOPIC`), not the shared receipt log `0.0.11726414` | Always on, signed by a throwaway provider account, posted to a scratch topic `setup.sh` creates |

The local stack can also run the simple adapter with `docker compose --profile vendor`, which costs real vendor money. The local stack and the [demo](https://github.com/zelenevn/probono/blob/main/demo/README.md) have made real testnet USDC payments through the gateway, with receipts that matched at the indexer.

Known gap: the gateway does not read the canonical request's `maxTokens`, so the agent tools' calls are priced at the top tier. The simple adapter does read it and uses the smaller of the two limits.

More detail: [provider gateway README](https://github.com/zelenevn/probono/blob/main/backend/provider-gateway/README.md), [simple adapter README](https://github.com/zelenevn/probono/blob/main/backend/simple-adapter/README.md).
