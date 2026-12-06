# Bug Bounty Program Triage

## Check the program before you audit

- Verify the submission cost on the live bounty page before you read any code.

- Read the bounty outline, the program FAQ and the submit flow for a credit fee, a deposit, an anti spam fee or a submission fee.

- Treat the absence of a fee banner as unproven and confirm the cost at the submit button preview before you start the audit.

- Confirm the account, KYC, payout method and payout currency the program needs before payout, and record each one with its source.

- Record the in scope contracts, the pinned commit, the out of scope items, the known issues list and the privileged role exclusions.

- Tell the user any money, KYC or account requirement up front in one short line and get an explicit go ahead before you spend audit effort on a paid path.

- Stop the program choice and move to the next program when the user refuses a fee or a requirement.

## Triage findings before you build a proof of concept

- Check whether a candidate finding needs a privileged role, an admin key, an operator role, a multisig signer or any other trusted permission to reach the vulnerable path.

- Check the program scope, the code comments, the design documents, the README and the known issues list for a statement that the behaviour is intended or already known.

- Downgrade or deprioritise a finding that needs a privileged role or contradicts documented design, and record the downgrade reason before you spend proof of concept effort on it.

- Treat a passing proof of concept as proof of the mechanism only, never as proof of a payout.

- Rank findings by submittability first and by severity second, and put the findings with no privileged role and no documented design counter in front.

- Tell the user plainly when the lead finding carries a privileged role risk and a payout downgrade risk, and never promise a payout amount.

## Report and submit only what is submittable

- Write one report per root cause and cover every affected contract in that report.

- Verify the live state behind the lead finding on chain before you submit, and record the contract, the call, the result and the time of the check.

- Keep the draft report, the proof of concept and the live verification together in one folder for each program.

- Submit only after the fee, KYC and account checks pass and the user has approved the exact drafts to send.

- Record the submission time, the channel and the response for each report, and move to the next program when a report is closed.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading the audited repository at the pinned commit.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending a submission email when the program accepts email reports.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Immunefi](https://immunefi.com/) for program pages and submission rules. Carry the program name into the browser task and verify the fee, the scope, the known issues and the KYC requirement on the live page.

- [Cantina](https://cantina.security/) for program pages and submission rules. Carry the program name into the browser task and verify the deposit requirement, the scope, the known issues and the payout terms in the bounty outline.

## Alternatives for better results

- Run a short program comparison before a deep audit and pick the free program with the widest in scope surface and the fewest privileged role exclusions.

- Use a quick code and documentation triage to test the lead finding idea before you build a full proof of concept.

- Ask the user one short question when the fee, KYC or scope is unclear, and only after you have searched the program page, the documentation and the repository yourself.
