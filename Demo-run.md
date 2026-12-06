The demo is one small, fixed research job that a grant pays for, run by AI agents with no person involved, and a report that ties every row of its output to a paid call on the ledger. It runs on the local stack, on Hedera testnet with scratch topics, so its grants do not appear on the public platform. Everything is in [`demo`](https://github.com/zelenevn/probono/tree/main/demo).

## The job

A literature summary of 20 arXiv abstracts on machine learning for antibiotic and antimicrobial discovery.

- One paid call per abstract extracts four labelled lines: `QUESTION:`, `METHOD:`, `FINDING:` and `EVIDENCE:`.
- One more paid call writes a synthesis of at most 150 words from those extractions, citing the papers by arXiv ID.
- The plan is one line: 21 calls of `llama3.2:3b` from `provider.providers.probono.eth`. At the local gateway's 0.001 USDC per call, the budget is exactly 0.021 USDC.

Every call uses temperature 0 and seed 0. The dataset is named by its SHA-256 in the specification the lab publishes, so a donor can check what it funds.

| File | What it is |
| --- | --- |
| `dataset.json` | The 20 papers |
| `extraction-prompt.md`, `synthesis-prompt.md` | The two fixed prompts |
| `specification.md` | What the lab publishes with its request |
| `job.json` | Title, provider, model and seed |
| `task.md` | The task the unattended lab agent is given |
| `treasury-policy.json` | The donor agent's swap limits for the two-agent run |

## The report

The lab's tools build one self-contained HTML file. It has one row per paper, and every row links to the payment that produced it. It states what it does not show: it proves what the money bought, not that the summary is correct or good science. The lab posts the report's SHA-256 in `grant.result`, and `npm run rebuild` renders it again from its saved inputs and compares the bytes.

## How to run it

It needs the local stack running (see [Run locally](https://github.com/zelenevn/probono/wiki/Run-locally)), Node 22.18 or later, and Claude Code logged in.

```sh
cd demo && npm install
npm run fund-donor -- --amount 0.05            # USDC from the operator to the donor, and the donor's mandate
npm run run -- --label full                    # the whole job, unattended
npm run run -- --label refused --max-calls 6   # the same job with a session ceiling of 6 calls
npm run verify -- <grant id> [--partial] [--wait-close]
npm run rebuild -- <grant id>
```

`npm run run` starts the unattended lab agent with the job, watches the scratch request feed for its `grant.request`, funds it with the donor's own command line (`probono fund-grant`), so the donor's five checks and mandate still run, serves the reports folder on `127.0.0.1:8099`, verifies the grant and waits for the policy signer to close it.

`npm run verify` checks that the settled payments equal the plan, that the amount spent equals the budget, that the posted hash equals the report file's hash and the hash of the bytes served at the posted address, that each payment shows `SUCCESS` on the Mirror Node (Hedera's public read API) and has a matching receipt, that the indexer lists the same payments, all matched, and that a rebuild is byte-identical.

The posted report address is local to the machine that ran it, `http://127.0.0.1:8099/reports/<grantId>.html`, unless the run is given `--base-url` for a public host.

## The proof runs

All on 2026-12-05, on the local stack. The evidence files are in `demo/.state/runs/` on the machine that ran them; that folder is git-ignored. Transaction IDs below can be opened on HashScan as `https://hashscan.io/testnet/transaction/<id>`.

**The grant the README links.** Grant account [`0.0.11748019`](https://hashscan.io/testnet/account/0.0.11748019): one gift of 0.021 USDC in, 21 payments of 0.001 USDC out, balance zero. The donor agent held no USDC and swapped HBAR for it first: [`0.0.11744729-1796485961-744008857`](https://hashscan.io/testnet/transaction/0.0.11744729-1796485961-744008857).

**Full run.** Grant `grant-802b8c748a6fc942`, account `0.0.11745906`. The unattended lab agent ran for 486 seconds. Request `0.0.11744728-1796476050-487882270`; funding transfer `0.0.11744729-1796476060-228861371`; 21 paid calls; result `0.0.11744728-1796476506-155683434`. Every check passed. The synthesis cites a mistyped arXiv ID, `2602.14926v2`, for `2602.14926v1`, and the report says so.

**Run with refused calls** (`--max-calls 6`). Grant `grant-319674817ca5d101`, account `0.0.11746022`. Six paid calls; the seventh and eighth were refused by the tools server's session ceiling (`session_call_ceiling`), and the agent then built and posted a partial report. The policy signer returned the unspent 0.015 USDC to the donor: `0.0.11700642-1796476724-233660264`.

**The policy says no.** Grant `grant-df5fd56a27070b37`. The team's swap pool had been drained by other traders and priced about 15 times below Hedera's exchange rate (9,326 bps). The donor agent compared the quote with the rate and proposed `skip`, and published that decision: `0.0.11744729-1796480933-453757487`. No swap, no gift, and the grant expired with nothing spent.

**The full two-agent run.** Grant `grant-56d4af4d69d47cdf`, account `0.0.11747524`. The donor agent swapped 0.48268303 HBAR for 0.021 USDC (`0.0.11744729-1796483603-626578242`), funded the grant (`0.0.11744729-1796483613-654502463`), and the lab agent made 21 paid calls and posted the result. The policy signer posted `grant.closed` with nothing to return: `0.0.11700642-1796484255-189421318`.

Two runs between these did not pass: a Mirror Node read timed out in the donor's swap proposal, and in another run the donor funded a stale grant. The demo README describes both, and what was changed after them.

## Where the detail is

- The job, the run configuration, the pool tools and every transaction of every proof run: [`demo/README.md`](https://github.com/zelenevn/probono/blob/main/demo/README.md).
- The donor's checks and swap: [Donor checks and swap](https://github.com/zelenevn/probono/wiki/Donor-checks-and-swap).
