# Shut the project down

Kind: Living. Decision entry.

- **ID:** 2026-12-20-shut-the-project-down-9abb
- **Status:** accepted
- **Date:** 2026-12-20

## Decision

The paper trader is shut down. The GitHub Actions workflow "Trading cycle" is disabled
(`gh workflow disable "Trading cycle"`, read back as `disabled_manually` on 2026-12-20). No cycle runs, no bets are
placed or settled, and nothing writes to `papertrade_data/` any more. The last cycle ran at 2026-12-20 07:04 UTC and
completed. The ledgers, code and page stay as they are, frozen at that cycle.

## Why

Joey, 2026-12-20: "im shutting this project down completely and want it not costing me a thing".

What it cost before the shutdown, read from GitHub's billing page on 2026-12-20: this repository was billed $0.00 for
all of 2026 (gross list price $183.80, fully discounted because the repository is public). The account's real GitHub
charges came from other, private repositories. The Odds API was cancelled on 2026-11-12 (Joey's report, not checked on
the vendor's site). Claude ran on Joey's own plan, and Jev had not been called since 2026-10-11.

## What still exists, and costs nothing

- The public repository and its encrypted secrets. Nothing can use the secrets while the workflow is off.
- The Cloudflare Worker page, on the free plan. Its cron trigger still asks GitHub to start a cycle every 15 minutes;
  GitHub refuses because the workflow is disabled, so nothing runs.

## Alternatives rejected

- **Delete the repository, the Worker or the secrets:** these can't be undone, and they save no money. That is
  Joey's call, not one to make for him.

## Risk

To restart, `gh workflow enable "Trading cycle"`. Open bets at shutdown never settle in the ledger. Making the
repository private, or re-enabling the workflow on a private copy, would start Actions billing.
