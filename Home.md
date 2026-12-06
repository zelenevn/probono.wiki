Probono is a grant market for AI compute. A research lab publishes what model calls it needs and what they cost, donors fund that request into an account made for that one grant, and the money can only pay the listed providers at the listed prices. AI agents can act for the lab and for the donor, and every gift, payment and refund is a public record on Hedera testnet.

The product view, for a reader with two minutes, is the [README](https://github.com/zelenevn/probono/blob/main/README.md). This wiki is the technical view.

## Who this wiki is for

- Hackathon judges who want to see how the parts fit together.
- Engineers from Hedera and ENS who want to see how their technology is used.
- A developer who wants to run the project.

It assumes you know blockchains in general. It explains Hedera and ENS terms the first time a page uses them. Each page summarises how something works and links to the folder README that holds every setting, route and error code.

Everything described here runs on Hedera testnet and on ENS on Sepolia. No real money moves.

## Reading paths

**Start with the system**

1. [Architecture](https://github.com/zelenevn/probono/wiki/Architecture): every part and what it holds.
2. [Grant lifecycle](https://github.com/zelenevn/probono/wiki/Grant-lifecycle): a grant from request to closing.
3. [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts): who can move which money.
4. [Trust and limits](https://github.com/zelenevn/probono/wiki/Trust-and-limits): what is enforced, what is trusted, and what is not built.

**How Hedera is used**

- [Keys and accounts](https://github.com/zelenevn/probono/wiki/Keys-and-accounts): nested and threshold keys instead of a smart contract.
- [Payments](https://github.com/zelenevn/probono/wiki/Payments): x402 payments settled on Hedera through a facilitator.
- [Public record](https://github.com/zelenevn/probono/wiki/Public-record): the two Consensus Service topics and their messages.
- [Donor checks and swap](https://github.com/zelenevn/probono/wiki/Donor-checks-and-swap): USDC as a native token, and a swap on SaucerSwap.
- [Testnet reference](https://github.com/zelenevn/probono/wiki/Testnet-reference): every account, token and topic.

**How ENS is used**

- [Names on ENS](https://github.com/zelenevn/probono/wiki/Names-on-ENS): the names, their records, and who reads them when.
- [Payments](https://github.com/zelenevn/probono/wiki/Payments): the provider's name checked at every payment.
- [Trust and limits](https://github.com/zelenevn/probono/wiki/Trust-and-limits): who writes names.

**Run it yourself**

- [Run locally](https://github.com/zelenevn/probono/wiki/Run-locally): the local stack, what it needs and what it costs.
- [Demo run](https://github.com/zelenevn/probono/wiki/Demo-run): the demo job and its proof runs on the ledger.
- [Agents](https://github.com/zelenevn/probono/wiki/Agents): installing the plugin and connecting an agent.
- [Deployment](https://github.com/zelenevn/probono/wiki/Deployment): the public deployment and its settings.
- [Testnet reference](https://github.com/zelenevn/probono/wiki/Testnet-reference): the identifiers a run uses.

Terms are explained in the [Glossary](https://github.com/zelenevn/probono/wiki/Glossary); the reasons behind the design are in [Design decisions](https://github.com/zelenevn/probono/wiki/Design-decisions).

## Public addresses

| What | Address |
| --- | --- |
| Platform | https://platform.probono-lab.app |
| Landing page | https://probono-lab.app |
| Provider gateway | https://probono-api.zlnck.dev |
| Policy signer | https://probono-signer.zlnck.dev |
| Indexer | https://probono-indexer.zlnck.dev |
| Platform API | https://probono-platform-api.zlnck.dev |
| Web runner | https://probono-web-runner.zlnck.dev |
| Auditor | https://probono-auditor.zlnck.dev |

Each backend address answers `GET /healthz`. The backend addresses come from [`deploy/dokploy/compose.yaml`](https://github.com/zelenevn/probono/blob/main/deploy/dokploy/compose.yaml).

## Source

The code is at https://github.com/zelenevn/probono. The footer of every page names the commit this wiki describes.
