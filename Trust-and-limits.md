Probono's promises are kept by three different things: the Hedera ledger, the policy signer, and code that runs on the agent's own machine. They are not equally strong. This page sorts every limit by what enforces it, states in technical terms what a donor and a lab have to trust, and lists what is not built.

## Who enforces what

The full table, with where each value is set and the test that shows a refused action, is in [`agents/README.md`, "Spending controls"](https://github.com/zelenevn/probono/blob/main/agents/README.md#spending-controls). Only three limits hold whatever the agent's process does, because the ledger or a second party enforces them.

**Enforced by the ledger.**

- **The account's balance.** No account can spend more than it holds.
- **A swap's minimum output.** The minimum is written into the router call; the router reverts if the pool pays less.

**Enforced by the policy signer.**

- **The co-signature.** A grant account's key requires the policy signer's signature (see [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts)). Before it signs a payment the policy signer checks: the grant may spend now; the plan names this provider and model; the provider's ENS name resolves to the payee and its status is `active`; the amount is at most the plan's unit price and at most `PER_CALL_CAP_USDC`; and spent plus reserved plus this amount is within the budget. It also allows at most 120 decisions per grant per 60 seconds.

**Rules in code the agent's operator runs.** Every other limit lives in the tools library ([`agents/tools`](https://github.com/zelenevn/probono/tree/main/agents/tools)) or the agent tools server ([`agents/grant-tools`](https://github.com/zelenevn/probono/tree/main/agents/grant-tools)). These rules are tested, and they stop an honest process. Someone who controls that process, or holds the agent's key, can step around them.

- The donor's **mandate**: the most per grant, the largest share of one grant, and a total.
- The funding gap: a gift never exceeds what the grant still needs.
- The treasury rules for a swap: size, daily total, HBAR reserve, price deviation, slippage, quote age, verified grants only.
- The session ceilings of the tools server: USDC, HBAR and number of calls.
- The pause file, and the decision log that refuses a money-moving call when it cannot be written.
- The provider status check before a request is posted or a call is made. The policy signer repeats this check at payment.

**The owner's stop.** Separate from these limits, an agent's account key is 1 of 2, agent or owner. The ledger accepts the owner's key alone, so the owner can empty the account or remove the agent's key whatever the agent's process does. The pause file is not that stop: it only stops a process that reads it.

Only the ledger and the policy signer give a stranger a guarantee. The rules in code are guard rails.

## The limits stated in the README

The [README](https://github.com/zelenevn/probono/blob/main/README.md#what-is-finished-and-what-is-not) lists the project's limits. Here is what each means technically.

**Testnet only.** Every account, token and topic is on Hedera testnet, and every name is on ENS on Sepolia. The USDC is testnet USDC `0.0.429274`. No real money has moved.

**The policy signer is a trusted service, and the team runs it.** It holds the policy key and the refund key of every grant account, and together they satisfy `policy AND (lab OR refund)`. So whoever runs the policy signer can move any grant's money to any account, without the lab. The lab's tools check every payment the policy signer builds, byte for byte, before countersigning; that catches a signer that builds the wrong payment, but it does not protect a grant from a signer that misuses both keys. What would remove this trust is a contract, or a group of independent signers, in the policy signer's place. Neither is built.

**A person approves every name.** A name is admitted when the holder of the ENS operator key runs the admin command of the platform API, which writes the records with that key. The same operator address holds every write role on the resolver, so it can also change or remove any name's records. Nothing approves a name automatically.

**The swap pool is our own.** No testnet pool held the USDC token the project uses, so the team created a SaucerSwap V1 pair, `0.0.11735415`, between WHBAR `0.0.15058` and USDC `0.0.429274`, priced at creation by Hedera's exchange rate. Anyone can trade in it. The donor's treasury rules compare every quote with Hedera's exchange rate and refuse one that deviates by more than `maxDeviationBps`. That rule is code on the agent's machine; the minimum output is the only ledger-enforced protection.

**The browser workspace keeps one key per grant on our server.** The web runner holds the lab grant key of each grant opened from the browser. Whoever runs the web runner can therefore pay out of those grants, but only with the policy signer's signature, so only to the providers and at the prices in the published plan. The lab's own account key stays in its wallet. A grant whose key file is lost cannot spend any more; its money comes back to donors after `spendBy`.

**Probono proves what was paid for, not that the science is good.** Each payment has a public `policy.decision` and should have a provider's `usage.receipt`, which carries hashes of the request and the answer. Nothing checks that the provider ran the model it named. The auditor, which re-runs a call on a reference model and posts a verdict, is built and deployed, but it is not part of the payment flow: nothing sends it calls.

**The browser workspace and the one-link agent connection are the newest parts.** They are the web runner and pairing through the platform API. Both are built and running; they have had the least testing.

## Not built

Gathered from the folder READMEs:

- **Removing the trust in the policy signer.** No contract, no independent signers. No Solidity contract exists in the repository ([`docs/hedera-ledger.md`](https://github.com/zelenevn/probono/blob/main/docs/hedera-ledger.md)).
- **Audit draw.** A published seed that would let the auditor sample calls nobody could pick in advance ([`backend/policy-signer`](https://github.com/zelenevn/probono/blob/main/backend/policy-signer/README.md#not-built-yet)).
- **Auditor wiring.** Nothing sends calls to the auditor; the indexer does not read `audit.result` or `provider.delisted`; the platform does not show scores. Its ENS delisting is built but has sent no transaction. There is no way back for a delisted provider ([`backend/auditor`](https://github.com/zelenevn/probono/blob/main/backend/auditor/README.md#not-built-yet)).
- **Provider gateway.** No price manifest; receipts carry no `grantId` and a `modelHash` of 64 zeros, so the auditor refuses them; no rate limiting; no refund for a payment taken without an answer; the replay guard lives in memory ([`backend/provider-gateway`](https://github.com/zelenevn/probono/blob/main/backend/provider-gateway/README.md#not-built--not-verified)).
- **Indexer.** Contributions and refunds are stored but not served, and the check that a grant's money adds up is not served ([`backend/indexer`](https://github.com/zelenevn/probono/blob/main/backend/indexer/README.md#what-is-built)).
- **Spending from the owner's wallet** through a token allowance, instead of from the agent's own account ([`agents/tools`](https://github.com/zelenevn/probono/blob/main/agents/tools/README.md#connecting-an-agent-by-pairing)).
