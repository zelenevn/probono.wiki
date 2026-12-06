The project writes down each design decision as one short file: the question, the answer, and the evidence, often a spike with transaction IDs on testnet. This page gives one line per file, with the decision and why. The files are in [`docs/decisions`](https://github.com/zelenevn/probono/tree/main/docs/decisions) and [`frontend/docs/decisions`](https://github.com/zelenevn/probono/tree/main/frontend/docs/decisions).

## System

| File | Decision | Why |
| --- | --- | --- |
| [`0001-x402-payer.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0001-x402-payer.md) | A grant account with the nested key `policy AND (lab OR refund)` pays providers directly over x402; the policy signer builds and signs each transfer and the lab countersigns. Settlement in USDC `0.0.429274` through the Blocky402 facilitator | Spikes showed the hosted facilitators accept a multi-key payer and reject a payment with one key missing, so no smart contract or custom facilitator is needed. The nested key, unlike a flat 2-of-3, needs the policy key on every movement |
| [`0002-ens-v2-records.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0002-ens-v2-records.md) | An agent is a set of text records under `probono.eth` on ENSv2 Sepolia, with no sub-registry and no token; the record `agent-index` lists each group's labels | A spike wrote records for a name with no registry entry and read them back through the Universal Resolver. Resolver events carry no readable name, so a directory needs an index record |
| [`0002-simple-adapter-internal-upstream.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0002-simple-adapter-internal-upstream.md) | The simple adapter is an optional upstream behind a provider gateway, not a provider; it holds the vendor keys and has no payment logic | It keeps vendor keys out of the public gateway, and a provider can use any other OpenAI-compatible upstream instead |
| [`0003-provider-gateway-and-upstreams.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0003-provider-gateway-and-upstreams.md) | The project builds one supply-side component, the provider gateway; an upstream model server belongs to the provider | The gateway is the part that takes the x402 payment and serves an OpenAI-compatible answer; any model server can sit behind it |
| [`0004-saucerswap.md`](https://github.com/zelenevn/probono/blob/main/docs/decisions/0004-saucerswap.md) | The donor swaps HBAR for USDC through the SaucerSwap V1 router, in a WHBAR/USDC pair the team created, `0.0.11735415` | No testnet route existed from HBAR to this USDC token. The pool's price proves nothing about a market; the protection that counts is the ledger refusing a swap below its minimum output |

## Frontend

| File | Decision | Why |
| --- | --- | --- |
| [`2026-12-03-frontend-stack.md`](https://github.com/zelenevn/probono/blob/main/frontend/docs/decisions/2026-12-03-frontend-stack.md) | The landing page and the platform live in `frontend/` as one package with Vite, built and released separately on Cloudflare Workers; the platform never holds a private key | One engineer builds both, and each site can be rolled back on its own. Money, keys and signing stay with the agents and the backend |
| [`2026-12-03-visual-direction.md`](https://github.com/zelenevn/probono/blob/main/frontend/docs/decisions/2026-12-03-visual-direction.md) | An editorial, calm look on warm neutrals with one violet accent, `#571ef1`; status colours meet WCAG AA in both themes | A scientific, quiet tone suits a grant market; contrast holds in light and dark themes |

## Notes on the files

- Two files share the number `0002`.
- Some files were written before the part they describe was finished, and record that part as not built. Decision 0003 says the gateway's receipts are not built; they are built now (see [Provider gateway](https://github.com/zelenevn/probono/wiki/Provider-gateway)). Where a decision file and the code disagree, this wiki follows the code.
