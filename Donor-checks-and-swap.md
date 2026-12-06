A donor's agent gives only to a request that passes five checks, only inside its mandate, and buys USDC with HBAR only through a published decision that a fixed rule set approved. All of this runs in the donor's own tools, on the donor's machine. These are rules in code the donor's operator runs, not guarantees enforced by the ledger, with one exception: a swap's minimum output, which the ledger enforces.

## The five checks before a gift

`verifyRequest` in [`agents/tools`](https://github.com/zelenevn/probono/tree/main/agents/tools) returns five named results:

| Check | Passes when |
| --- | --- |
| `labName` | The request's lab name resolves on ENS, and to the account that posted the request |
| `accountKey` | The grant account's key, read from the Mirror Node, is exactly `policy AND (lab OR refund)` with the policy key the donor expects (`PROBONO_POLICY_KEY`) |
| `providers` | Every provider in the plan resolves on ENS with status `active` |
| `budget` | The budget equals the sum of calls times unit price, and each unit price equals that provider's live quote |
| `mandate` | The mandate still allows a gift above zero to this grant |

The Mirror Node is Hedera's public read API; ENS text records hold each name's account and status. A failure to read the Mirror Node or ENS is an error, not a failed check: the gift stops and nothing is recorded.

`fund-grant` runs the checks again immediately before it sends, and refuses unless all five pass. It also refuses a grant whose `fundBy` has passed or that the policy signer does not show as `open` with the same terms. It sends at most the funding gap: the smaller of the policy signer's gap and the budget minus the grant account's balance.

**Where the results are published.** After the transfer is confirmed on the ledger, the donor posts `grant.funding` to the request feed with the amount, the transfer ID and the five results as true or false. The reasons stay in the donor's local record. The platform API runs the same checks, without the mandate, at `GET /requests/{grantId}/verification`, so the platform and the donor agent cannot disagree.

## The mandate

The mandate is a file the donor's owner writes (`PROBONO_DONOR_MANDATE`):

| Field | Meaning |
| --- | --- |
| `maxPerGrantUsdc` | The most this donor gives one grant |
| `maxSharePercent` | The largest share of one grant's budget it covers, a whole number from 1 to 100 |
| `totalBudgetUsdc` | Its total across all grants |

What the mandate allows for a grant is the smallest of the per-grant limit and the share of this budget, each less what this donor already gave the grant, and the total less everything given. Pending gifts count. The limits hold across runs through a local record of every gift. The format is in [`agents/tools/README.md`](https://github.com/zelenevn/probono/blob/main/agents/tools/README.md#grants-the-donors-side).

## The swap

A donor may hold HBAR when grants are funded in USDC. Then it can swap HBAR for USDC on SaucerSwap, Hedera's decentralised exchange, through the V1 router `0.0.19264`, along WHBAR `0.0.15058` to USDC `0.0.429274`, in the pair `0.0.11735415`. The team created that pair, because no testnet pool held this USDC token, and priced it at creation by Hedera's exchange rate. Anyone can trade in it. The record is in [decision 0004](https://github.com/zelenevn/probono/blob/main/docs/decisions/0004-saucerswap.md).

A swap takes two steps, and each is recorded.

**Propose.** The agent states an action (`full`, `partial`, `wait` or `skip`), an amount of HBAR and a reason of at most 200 characters. The tools take a fresh quote from the router for exactly that amount and run `decideSwap`, a pure function with no network and no clock, against the donor's treasury policy file (`PROBONO_TREASURY_POLICY`). The rules, checked in order, stop at the first failure:

| Rule | Passes when |
| --- | --- |
| `proposal` | The reason is valid and the quote is for exactly the proposed amount. `wait` and `skip` are approved here |
| `verified_grants` | With `verifiedGrantsOnly`, verified requests still need USDC, and the output does not exceed that need plus the slippage allowance |
| `quote_age` | The quote is at most `maxQuoteAgeSeconds` old |
| `max_swap` | The amount is at most `maxSwapHbar` |
| `max_daily` | The last 24 hours' swaps plus this one are at most `maxDailyHbar` |
| `hbar_reserve` | At least `minReserveHbar` stays in the account |
| `max_deviation` | The quote differs from what Hedera's exchange rate gives by at most `maxDeviationBps` |

**Every outcome is published.** Approved or rejected, swap, wait or skip, the tools post a `treasury.decision` to the request feed: the decision ID, the hashes of the policy and of the inputs, the quote, the slippage limit, the action, the amount, the reason, the verdict and, when rejected, the rule that failed. In the agent tools server, a rejected swap proposal ends swap proposals for that session, so an agent cannot walk the amount down until something passes.

**Execute.** `swap-execute` takes only a decision ID. It reads the decision from the feed and refuses one that is not this donor's, already executed, rejected, made under another policy, or stale. It re-checks the size, daily and reserve limits on fresh ledger state. Then it sends one call to the router, `swapExactETHForTokens`, with the approved HBAR and a minimum output computed from the decision's own quote: the quote less `maxSlippageBps`. The caller cannot change either. After the Mirror Node confirms the swap, the donor posts `treasury.swap` with the HBAR spent, the USDC received, the minimum and the transaction ID.

**The minimum is written into the transaction.** The router reverts the whole swap if the pool would pay less than the minimum, so nothing moves except the network fee. This is the one limit in the donor's flow that the ledger enforces, whoever owns the pool. The other rules, including the price deviation check that notices a drained or mispriced pool, are code the donor's operator runs.

## Where the detail is

- Checks, gifts and the swap commands, with every reason code: [`agents/tools/README.md`](https://github.com/zelenevn/probono/blob/main/agents/tools/README.md).
- The swap tools the agent sees: [`agents/grant-tools/README.md`](https://github.com/zelenevn/probono/blob/main/agents/grant-tools/README.md#the-donors-swap).
- Which limit is enforced by what: [Trust and limits](https://github.com/zelenevn/probono/wiki/Trust-and-limits).
