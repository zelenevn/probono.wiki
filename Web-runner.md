The web runner is the service that lets a lab signed in with a Hedera wallet open grants and make paid model calls from the browser. It is a TypeScript service on Node with no framework, it runs on Hedera testnet only, and it listens on port 8088 by default.

## What it is for

A lab's agent keeps a key for each grant on its own machine and signs each payment itself. A lab in the browser has only its wallet, and a wallet prompt for every model call is not usable. So for a grant opened from the browser, the web runner makes the grant's key, keeps it, and runs the paid calls when the signed-in lab asks.

It uses the same code as the [agent tools](https://github.com/zelenevn/probono/wiki/Agents) (`@probono/tools`). A paid call goes through `grantCall`, the function behind the lab agent's paid call. It asks the provider for a quote, gets the policy signer's decision, checks the bytes of the policy signer's transaction, counter-signs with the grant's key, sends it to the provider gateway, and then checks the receipt on the receipt log. The steps are in [Payments](https://github.com/zelenevn/probono/wiki/Payments).

The web runner does not post the lab's request or its result to the request feed. The wallet posts both, so both come from the lab's own account. The web runner does not fund grants and holds no USDC.

## What it holds and what it is trusted with

- **One lab grant key per grant opened through it.** It is the lab grant key, not the lab's own account key. Each key is a file with mode 0600 under `grant-keys/` in its state folder. The grant account's key is `policy AND (lab OR refund)`: a key list whose second member is a threshold key, a key that any 1 of its 2 members can satisfy. So the lab grant key can move only that grant's money, only with the policy signer's co-signature, and the policy signer signs only payments inside the published plan. The lab's account key stays in its wallet. More in [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts).
- **The policy signer's bearer token** (`POLICY_SIGNER_TOKEN`). The web runner opens grants at the policy signer's `POST /grants` with this token, naming the signed-in account as the lab account. It then checks on the Mirror Node, Hedera's public read service, that the new account's key is `policy AND (lab OR refund)` with its key in it.
- **Its state folder.** It holds `grants.json` (the grants opened here, and pending ones), the key files, `calls/` (every paid call: prompt, answer, amount, transaction, receipt state) and `records/` (the call records the receipt check uses).

So whoever runs the web runner can pay out of those grants, but only to the plan's providers at the plan's prices. See [Trust and limits](https://github.com/zelenevn/probono/wiki/Trust-and-limits).

**Sign-in.** One wallet signature proves the account. The wallet signs this text with HIP-820 `hedera_signMessage`. The text must match line by line, with lines joined by `\n` and no trailing newline:

```text
<domain> wants you to sign in to Probono with your Hedera account:
<accountId>

Probono sign-in

Network: hedera:testnet
Version: 1
Nonce: <nonce>
Issued At: <time>
Expiration Time: <time>
```

The domain must be the host of an allowed origin. The nonce is 32 lowercase hex characters. The two times are at most 10 minutes apart. The signature must come from a key that may sign for the account alone. A session token lives 2 hours. Sessions and used nonces are kept in memory only, so a restart signs everyone out.

**Limits in the code.** At most 3 open or pending grants per account here. One call at a time per grant. At most 30 calls a minute per grant. A prompt is at most 16,000 characters.

**If the state volume is lost.** The lab grant keys of those grants are gone. Their spending is stranded: no further payment can be counter-signed. The money is not lost. Once `spendBy` passes, the policy signer's closing job returns the unspent part to the donors, in shares of what each gave. The grant list and the call log of those grants are lost too; the payments stay on the ledger and the receipts on the receipt log.

**Testing.** The web runner is one of the newest parts and has had the least testing.

## Its interface

Every route except `/healthz` and `/session` needs `Authorization: Bearer <token>` from `POST /session`. Only the origins in `WEB_RUNNER_ALLOWED_ORIGINS` may call them from a browser. The grant routes answer only the account that opened the grant.

| Method and path | Meaning |
| --- | --- |
| `GET /healthz` | Liveness check, any origin |
| `POST /session` | Sign in with one wallet signature; returns a session token |
| `POST /quotes` | A provider's live price for one call of a model |
| `POST /grants` | Open a grant for a lab name under `labs.probono.eth` that resolves to the signed-in account |
| `GET /grants` | The signed-in account's grants here, with the policy signer's view of each |
| `POST /grants/{grantId}/calls` | Make one paid model call from the grant |
| `GET /grants/{grantId}/calls` | Every call of the grant, oldest first |
| `GET /grants/{grantId}/report` | A self-contained HTML report of the grant's calls; the browser uploads it to the platform API |

## The settings that change its behaviour

- `WEB_RUNNER_ALLOWED_ORIGINS`: required. The browser origins allowed to call it; the sign-in domain must be one of their hosts.
- `POLICY_SIGNER_TOKEN`: required. The policy signer's bearer token, at least 32 characters.
- `PROBONO_POLICY_KEY`: required. The policy public key; a grant account without it is refused.
- `POLICY_SIGNER_URL`: where the policy signer is.
- `WEB_RUNNER_URL`: the address it listens on.
- `WEB_RUNNER_STATE_DIR`: the state folder.
- `RECEIPT_LOG_TOPIC_ID`: the receipt log the receipt check reads.
- `PROBONO_NAME_SOURCE`, `SEPOLIA_RPC_URL`, `PROBONO_NAME_DIRECTORY`: where names are read, as the agent tools read them.
- `HEDERA_NETWORK`: if set, it must be `testnet`.

## Where it runs

The public deployment is https://probono-web-runner.zlnck.dev. It is the `web-runner` service in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml). It runs read-only with all capabilities dropped, keeps its state in the volume `web-runner-state`, and reaches the policy signer on the stack's own network. It refuses to start until the three required settings are set.

It is not in the local stack: [`deploy/local/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/local/compose.yaml) has no web runner. To run it on your own machine, start it by hand as its README says.

Folder README: https://github.com/zelenevn/probono/blob/main/backend/web-runner/README.md
