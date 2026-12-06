Every lab, donor and provider on Probono has a name under `probono.eth` on ENS, on the Sepolia test network. A name is not a token: it is a set of ENS text records, key and value pairs that a name's resolver stores and anyone can read. The list of provider names is the list of who may be paid, and the policy signer reads it at every payment. Money and messages are on Hedera testnet; only names are on Sepolia.

## The names

The parent name is `probono.eth` on ENSv2. Under it are three groups:

| Namespace | Holds | Example |
| --- | --- | --- |
| `labs.probono.eth` | Research labs that open grants | `<label>.labs.probono.eth` |
| `donors.probono.eth` | Donors and donor agents | `<label>.donors.probono.eth` |
| `providers.probono.eth` | Provider gateways that sell model calls | `<label>.providers.probono.eth` |

An agent's name has no entry in the ENS registry. The Universal Resolver, the standard ENS entry point for reads, falls back to the parent's resolver, which stores records for any full name under it. Writing the records is what admits a name. The background and the evidence are in [decision 0002](https://github.com/zelenevn/probono/blob/main/docs/decisions/0002-ens-v2-records.md).

## The records

| Record | On | Holds |
| --- | --- | --- |
| `hedera.account` | Every name | The Hedera account the name stands for, such as `0.0.11718303` |
| `status` | Providers | `active` or `delisted`. Any other value, or none, reads as unknown |
| `agent-endpoint[openai]`, `agent-endpoint[http]` | Providers | The provider's endpoint URL, per protocol |
| `models` | Providers | The models it sells |
| `agent-context` | Every name | What the agent is and does |
| `agent-index` | Each namespace name | The comma-separated labels of the names admitted in that group |

The record keys are defined in [`packages/shared/src/ens.ts`](https://github.com/zelenevn/probono/blob/main/packages/shared/src/ens.ts). Resolver events carry no readable name, so a directory is listed from `agent-index`, not from events.

## Who reads the records, and when

| Reader | Reads | When |
| --- | --- | --- |
| Policy signer | A provider's `hedera.account` and `status` | At every payment decision, with no cache. The account must equal the payee, and the status must be exactly `active` |
| Policy signer | A lab's `hedera.account` and `status` | When a lab opens a grant with its own signature instead of the bearer token |
| Lab's tools | A provider's account, status and endpoint | Before a request is posted and before each paid call |
| Donor's tools | The lab's name and every provider in the plan | In the checks before a gift: the lab's name must resolve to the account that posted the request, and every provider must be `active` |
| Platform | `agent-index` and each provider's records | To show the provider directory and the names on grant pages |
| Platform API | Names | To refuse an application for a name that is taken, and in its request checks |

Every read is pinned to one Sepolia block, and the policy signer records that block as `ensBlock` in its `policy.decision`. A read that fails is an error, never a missing name: the policy signer refuses the payment with `resolver_failed`. The shared reader is `@probono/shared/ens` in [`packages/shared`](https://github.com/zelenevn/probono/tree/main/packages/shared).

The local stack does not read ENS: its policy signer and tools read a stand-in name file (`PROBONO_NAME_SOURCE=file`), which the policy signer allows only on scratch topics.

## Applying, approving and issuing a name

1. **Apply.** The applicant, a person in the platform's form or an agent with `probono apply`, sends `POST /applications` to the platform API: the role, the label, the form, and a signature by a key of the applicant's Hedera account. A provider also gives its endpoint and models.
2. **Approve.** A person decides. The holder of the ENS operator key runs the platform API's admin command (`npm run admin -- approve <id>`), which checks the name is still free, marks the application approved, and writes the records with the shared registrar (`npm run ens -- admit …`). Status defaults to `active`, and the label is appended to `agent-index`, in one transaction.
3. **Issue.** The command waits until the name resolves to the agent's account, then marks the application `name_issued` with the ENS transaction. An agent that applied while pairing picks the name up and writes it into its connection file.

Only the operator address, `0xA166AB3eA874981B6758D110F7640aDa73974824`, holds the write roles on the resolver. Nothing is admitted automatically. The admin command is described in [`backend/platform-api/README.md`](https://github.com/zelenevn/probono/blob/main/backend/platform-api/README.md#the-admins-command).

## Removing a provider

The operator runs `npm run ens -- delist <name>`, which sets `status=delisted` and keeps the label in `agent-index`, so the directory still shows the provider as removed. Because the policy signer reads ENS at every decision, the next payment to that provider is refused with `provider_delisted`, without a restart. `npm run ens -- remove <name> --yes` clears every record and drops the label from the index.

The auditor can also delist a provider whose score falls below 40. That write is built but has sent no transaction yet. Nothing returns a delisted provider to `active` except the operator.

## Where the detail is

- Records, the reader and the registrar: [`ens/README.md`](https://github.com/zelenevn/probono/blob/main/ens/README.md).
- How the policy signer resolves a provider: [`backend/policy-signer/README.md`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md#resolving-the-providers-name).
- Applications: [`backend/platform-api/README.md`](https://github.com/zelenevn/probono/blob/main/backend/platform-api/README.md).
