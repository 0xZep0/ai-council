# Re-verify Live Values Before Decisions

## Classify the value before you report it

- Record the source, the checked time, and the assessment state for every rank, score, balance, session end, deadline state, and rejection cause you report.

- Label a partial assessment, a cached value, an early grading, and a guessed cause as provisional in the same sentence as the number.

- Treat a rank from a partial assessment as a moving value and never turn it into a gap to a paid line without the settled state and the field size.

- Keep the provisional label on the value every time you repeat it, including in summaries and option lists.

## Re-check before a decision ask

- Fetch the live value again immediately before you ask the user to choose, spend, submit, top up, or iterate.

- Compare the fresh value with the earlier value and report any movement before you present options.

- Rebuild the gap math and the options from the fresh value when it moved, and drop options the fresh value no longer supports.

- Stop the decision ask when the live source is unavailable and say the value stays provisional with its last checked time.

## Read the primary error before naming a cause

- Quote the named failed check or the exact error text before you offer any hypothesis about a rejection.

- Check the ownership metadata the platform names in its requirements before you resubmit, and record the file or field you verified.

- For a make.fun repo rejection, verify `.makefun/owner.json` holds the account wallet and the README badge names the current repository owner before you name any other cause.

- Keep a pattern guess out of the report until the primary error supports it, or mark it plainly as an unverified lead after the verified cause.

## Correct plainly when the value settles differently

- Correct a provisional value in the same exchange when a later check overturns it, and name what changed from partial to settled.

- Restate the decision impact of the correction before you ask the user to choose again.

- Replace the old value in your notes and queue records so a later summary cannot repeat it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for a decision only after the re-check lands, and keep the standing version or position in place while you re-check.

- Cross check a surprising live value against a second source when the primary source shows a partial or early state.

- Report the value as a range with its assessment state when the source gives no settled figure yet.
