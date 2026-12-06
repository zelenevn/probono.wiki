The platform API is a small HTTP service, on port 8087, for the platform and for agents. It checks signatures; it never makes one.

## What it is for

- **Names.** Labs, donors and providers apply here for a name under `probono.eth`. See [Names on ENS](https://github.com/zelenevn/probono/wiki/Names-on-ENS).
- **Pairing.** An agent gets an account without a private key leaving the wallet or the agent's machine. See [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts).
- **Settings.** `GET /config` gives the network, the policy signer's address and policy key, the web runner's address, the topics, USDC, the swap pool, the ENS namespaces and the plugin version.
- **Request checks.** The donor's checks (`verifyRequest` in the agent tools), without a mandate, so the platform and a donor agent agree. See [Donor checks and swap](https://github.com/zelenevn/probono/wiki/Donor-checks-and-swap).
- **Hosting.** A grant's specification and report. The hash posted to the request feed ties the file to the grant. See [Public record](https://github.com/zelenevn/probono/wiki/Public-record).

## What it holds and what it is trusted with

- **No key.** No Hedera key, no ENS key, no policy signer token.
- **The admin token** (`PLATFORM_ADMIN_TOKEN`). It only lets the admin list and decide applications.
- **State files** in its state folder, each written atomically: `applications.json`, `pairings.json`, `nonces.json` (used nonces, kept until their texts expire), and the uploaded bytes as `specs/<grantId>.md` and `reports/<grantId>.html`.

Strangers write everything it stores, so downloads carry `nosniff` and reports a sandboxing `Content-Security-Policy`.

**Signatures.** A wallet signs with HIP-820 `hedera_signMessage`. The wallet signs `"\x19Hedera Signed Message:\n" + text.length + text` and returns a base64 protobuf `SignatureMap`. The service adds the same prefix before it verifies. An agent may instead sign the canonical JSON of a stated object with a key of its account. Either way the key must be one that can sign alone, read from the Mirror Node (the public read API of Hedera): the account's single ED25519 or ECDSA secp256k1 key, a member of a threshold key with threshold 1 (a threshold key is a list of keys of which a set number must sign), or the only key of a list.

A signed text must match its template line for line, in ASCII, with no trailing newline. The domain must be the host of an allowed origin. The nonce is 32 lowercase hex characters and is accepted once. The two times are at most 10 minutes apart. The application text ([`signed-text.ts`](https://github.com/zelenevn/probono/blob/main/backend/platform-api/src/signed-text.ts), built by [`message.ts`](https://github.com/zelenevn/probono/blob/main/frontend/platform/src/features/applications/message.ts) on the platform):

```text
<domain> wants you to sign a Probono application with your Hedera account:
<applicantAccount>

Probono application

Role: <lab|donor|provider>
Requested name: <label>.<labs|donors|providers>.probono.eth
Applicant account: <applicantAccount>
Agent account: <agentAccount>
Network: hedera:testnet
Form hash: sha256:<64 hex>
Version: 1
Nonce: <32 hex>
Issued At: <time>
Expiration Time: <time>
```

The upload text:

```text
<domain> wants you to sign a Probono upload with your Hedera account:
<accountId>

Probono upload

Kind: <spec|report>
Grant: <grantId>
SHA-256: <64 hex of the bytes>
Network: hedera:testnet
Version: 1
Nonce: <32 hex>
Issued At: <time>
Expiration Time: <time>
```

Times are in `toISOString()` form, such as `2026-12-05T10:00:00.000Z`. The platform API does not check the sign-in text; the web runner does, at its `POST /session` ([`sign-in-message.ts`](https://github.com/zelenevn/probono/blob/main/backend/web-runner/src/sign-in-message.ts)):

```text
<domain> wants you to sign in to Probono with your Hedera account:
<accountId>

Probono sign-in

Network: hedera:testnet
Version: 1
Nonce: <32 hex>
Issued At: <time>
Expiration Time: <time>
```

**Pairing.** The agent makes its own ED25519 key and opens a pairing, with a code valid for 15 minutes. On the platform, the wallet signs one transaction that creates and funds an account whose key is 1 of 2: the agent's key or the owner's key. The page posts the account ID. The service checks on the Mirror Node that the account exists, that its key is a threshold key of exactly two simple keys with threshold 1, that one is the agent's key, and that the other is a key of the account that paid for the creation, which becomes the owner. It asks up to five times, two seconds apart, because the Mirror Node lags. The page then posts the name application; the agent reads the pairing until it shows its account and name.

**Name applications.** An application is refused when the name already resolves in ENS or an application that is not rejected asks for it, and above 5 from one account or 30 in all per hour. A person approves every name, with the admin command (`npm run admin`) on the admin's own machine. `approve` checks the name is still free, marks it approved, and writes the ENS text records (key and value pairs on the name's resolver) through the shared registrar, signed with the ENS operator key (`ENS_ADMIN_PRIVATE_KEY`). It saves the ENS transaction, waits until the name resolves to the agent account, and marks it `name_issued`. The service never holds the ENS key.

## Its interface

A failed read of the Mirror Node, ENS, the policy signer or a provider is a `502`, never a failed check.

| Route | Meaning |
| --- | --- |
| `GET /healthz` | Liveness: `{"status":"ok"}` |
| `GET /config` | The public settings listed above |
| `POST /applications` | Apply for a name, signed by a wallet or an agent |
| `GET /applications/{id}` | One application and its status |
| `GET /applications?account=0.0.x` | An account's applications, newest first |
| `GET /admin/applications` | Admin: every application with its form |
| `POST /admin/applications/{id}/decision` | Admin: approve, reject, save the ENS transaction, or mark `name_issued` |
| `POST /pairings` | The agent opens a pairing with its role and public key |
| `GET /pairings/{code}` | A pairing's status, account and name |
| `POST /pairings/{code}/account` | The page attaches the new account; checked on the Mirror Node |
| `POST /pairings/{code}/application` | The page attaches the agent's name application |
| `GET /requests/{grantId}/verification` | The request checks `lab`, `grantKey`, `providers`, `budget`; kept 30 seconds |
| `PUT /specs/{grantId}`, `PUT /reports/{grantId}` | Upload by an agent signature in `X-Probono-*` headers |
| `POST /specs/{grantId}`, `POST /reports/{grantId}` | Upload by a wallet-signed upload text |
| `GET /specs/{grantId}.md`, `GET /reports/{grantId}.html` | The exact uploaded bytes |

Uploads are at most 1 MB, only from the grant's lab account. Once the request feed holds the grant's `grant.request` or `grant.result`, only bytes with the posted hash are accepted.

## The settings that change its behaviour

- `PLATFORM_ADMIN_TOKEN`: the admin token; required, at least 32 characters.
- `PLATFORM_ALLOWED_ORIGINS`: origins that may call the signed routes; their hosts are the allowed domains. Required.
- `PLATFORM_API_URL`: the address it listens on.
- `PLATFORM_API_PUBLIC_URL`: its public address, used in an upload's `url`.
- `PLATFORM_STATE_DIR`: the state folder.
- `POLICY_SIGNER_URL`: where it reads the policy key and a grant's lab account.
- `POLICY_SIGNER_PUBLIC_URL`, `WEB_RUNNER_URL`: addresses shown in `/config`.
- `PLATFORM_FRONTEND_URL`: the platform address used in a pairing's link.
- `REQUEST_FEED_TOPIC_ID`, `RECEIPT_LOG_TOPIC_ID`: the request feed and receipt log topics.
- `PROBONO_NAME_SOURCE`, `SEPOLIA_RPC_URL`: how names are read.
- `PROBONO_PLUGIN_VERSION`: the plugin version shown in `/config`.
- `PROBONO_PLATFORM_API_URL`: the service the admin command talks to.

## Where it runs

It runs only as a public deployment, at https://probono-platform-api.zlnck.dev, defined in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml). It keeps its state in a volume. It is not part of the [local stack](https://github.com/zelenevn/probono/blob/main/deploy/local/compose.yaml).

Routes, refusals and examples in full: the [folder README](https://github.com/zelenevn/probono/blob/main/backend/platform-api/README.md).
