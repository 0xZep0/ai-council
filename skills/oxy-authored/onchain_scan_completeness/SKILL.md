# On-Chain Scan Completeness

## Plan the scan before you run it

- Pin the chain, the contract address, the exact event signatures or topics, and the start and end blocks before you scan.

- Translate any date range the user asked about into block numbers, and state that block range in your notes so the coverage claim can be checked later.

- Choose a window size the RPC provider can actually serve for log queries, and record the window size before the first call.

- Find a positive control before you trust an empty result, such as a known listing, mint, transfer, or sale that a correct scan of the same range must reproduce.

- Identify the exact token id, rarity, and traits of the user's token before you use any sale as a price benchmark for it.

## Run windows and prove each one

- Record each window separately as succeeded with events, succeeded empty, or failed, and never merge a failed window into an empty count.

- Treat a window as empty only when the call returned successfully with no matching logs, not when it timed out, hit a rate limit, or returned an error body.

- Retry every failed window with a smaller window, a pause for rate limits, or a different RPC endpoint, and keep retrying until it succeeds or you report it as a named gap.

- Reconcile the totals across windows, and recheck the boundary windows when a count changes between passes.

- Reproduce the positive control inside the scanned range, and treat the whole scan as unproven when the control event does not appear.

## Report zero only on proven coverage

- Claim zero sales, no buyers, or no events only when every window in the range succeeded, the positive control reproduced, and no failed window remains unretried.

- State the covered block range, the window size, the number of windows, the failed window count after retries, and the positive control result in every zero or absence report.

- Report a partial scan as partial when gaps remain, name the uncovered ranges, and give the count found so far without presenting it as the total.

- Compare a sale to the user's token only after matching token id, rarity, and traits, and name any sale that is not a fair benchmark instead of using it as one.

- Correct a premature zero plainly in the same exchange when a recount changes it, and name what the first scan missed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Cross check a zero result against a block explorer or indexer query for the same contract and range when one is available.

- Shrink the window size and rerun the full range when the first pass shows rate limits, instead of patching only the windows that visibly failed.

- Extend the range beyond the asked window when listings or events cluster just outside it, and say plainly that the wider range changed the picture.
