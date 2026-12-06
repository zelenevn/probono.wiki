Everything that makes up a grant, apart from the money itself, is a message on one of two Hedera Consensus Service topics. A topic is an append-only log on Hedera: anyone can post a message, the network gives it an order and a timestamp, and nobody can change or delete it afterwards. Probono's two topics have no admin key and no submit key. The platform and the indexer are views of this record; neither is its source.

## The two topics

| Topic | ID | What it holds |
| --- | --- | --- |
| Request feed | `0.0.11726411` | What grants ask for and what happens to them: requests, gifts, swap decisions, results, closings |
| Receipt log | `0.0.11726414` in the shared config; `0.0.11730527` in the public deployment | What happened at each payment: the policy signer's decisions, the providers' receipts, audit verdicts |

The topic IDs come from [`packages/shared/config/probono.json`](https://github.com/zelenevn/probono/blob/main/packages/shared/config/probono.json). The public deployment posts receipts and decisions to `0.0.11730527`, the default of `RECEIPT_TOPIC` in [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml), because the receipt's fields are still provisional. The local stack creates two scratch topics of its own. The platform's grant pages read receipts from the shared config's topic; the consequences are on the [Platform](https://github.com/zelenevn/probono/wiki/Platform#which-topic-each-page-reads) page.

## The message types

Each message is JSON with `v: 1` and a `type`. The schemas are in [`packages/shared/schemas/messages`](https://github.com/zelenevn/probono/tree/main/packages/shared/schemas/messages).

| Type | Topic | Written by | What it says |
| --- | --- | --- | --- |
| `grant.request` | Request feed | The lab's own account | The grant's title, specification URI and hash, plan, budget, `fundBy`, `spendBy` and account |
| `grant.funding` | Request feed | The donor | A gift: amount, transfer ID and the results of the donor's five checks |
| `treasury.decision` | Request feed | The donor | A swap proposal and the verdict of the donor's rules, approved or rejected, with the failed rule |
| `treasury.swap` | Request feed | The donor | An executed swap: HBAR in, USDC out, the minimum, the transaction |
| `grant.result` | Request feed | The lab's own account | The result's URI and SHA-256 hash; spending ends |
| `grant.closed` | Request feed | The policy signer's operator | What was spent and every refund |
| `policy.decision` | Receipt log | The policy signer's operator | A payment decision: approved with its transaction ID, or refused with a reason; the account and the Sepolia block the provider's name resolved to |
| `usage.receipt` | Receipt log | The provider's payee account | A served call: the payment's transaction ID, model, token counts, amount, request and response hashes |
| `audit.result` | Receipt log | The auditor's account | A verdict, `pass` or `fail`, on one payment |
| `provider.delisted` | Receipt log | The auditor's account | That a provider was removed, and why |

A message is at most 1,024 bytes of canonical JSON. Larger content, such as a specification or a report, sits behind a URI, and the message carries its hash.

## Who wrote a message

Nothing inside a message says who wrote it. The writer is the account that paid for and signed the transaction that posted it; the Mirror Node, Hedera's public read API, reports it as `payer_account_id`. Readers trust that field and ignore any claim in the body.

So each reader keeps only the messages from the right account: the policy signer takes the first `grant.request` posted by the lab account that opened the grant, counts only the `grant.closed` posted by its own operator, and counts a receipt only if the payee account posted it. Because anyone can post, every reader must expect junk; invalid messages are set aside with a reason code, never thrown.

## How hashes tie files to a grant

- `grant.request` carries `specUri` and `specHash`: the SHA-256 of the specification's bytes.
- `grant.result` carries `resultUri` and `resultHash`: the SHA-256 of the report's bytes.
- `usage.receipt` carries `reqHash` and `resHash`. The gateway's current rules are provisional: the SHA-256 of the request body as sent, and of the text of the answer.

Anyone can fetch the file, hash it and compare it with the message. The file may be hosted anywhere; the platform API offers hosting, and checks an upload's hash. A matching hash shows the file is the one the lab published. It says nothing about whether the content is correct.

All hashes are SHA-256 as 64 lowercase hex characters. Canonical JSON is RFC 8785, restricted to objects, arrays, strings, integers and booleans; the rules are in [`packages/shared/README.md`](https://github.com/zelenevn/probono/blob/main/packages/shared/README.md#hashing).

## Reading the record yourself

The Mirror Node serves every topic. One request returns the latest message on the request feed:

```sh
curl "https://testnet.mirrornode.hedera.com/api/v1/topics/0.0.11726411/messages?limit=1&order=desc"
```

Each entry has `sequence_number`, `consensus_timestamp`, `payer_account_id` (the writer) and `message`, the message body in Base64. Decode it to get the JSON:

```sh
curl -s "https://testnet.mirrornode.hedera.com/api/v1/topics/0.0.11726411/messages?limit=1&order=desc" \
  | jq -r '.messages[0].message' | base64 --decode
```

To read a whole topic, follow `links.next` until it is `null`. The shared readers do this, validate every message and report a gap in sequence numbers as an error: `readTopic` in TypeScript and `ReadTopic` in Go, both in [`packages/shared`](https://github.com/zelenevn/probono/tree/main/packages/shared). On HashScan the same topic is at https://hashscan.io/testnet/topic/0.0.11726411.

## Where the detail is

- Field rules, reason codes and hashing: [`packages/shared/README.md`](https://github.com/zelenevn/probono/blob/main/packages/shared/README.md).
- How the indexer matches payments to receipts: [`backend/indexer/README.md`](https://github.com/zelenevn/probono/blob/main/backend/indexer/README.md#receipts).
