# Free Mint Handling

## Check the free path first

- Read the mint announcement and the user's words before you check anything else.

- Identify whether the user wants the free mint only, and treat that wording as a standing limit for the whole task.

- Check eligibility and the remaining free quota from the mint site or on chain before you describe any mint steps.

- Report the free quota, the per wallet limit, the network, the token or NFT, and any lock or fee in plain words before you offer a next step.

- Before you quote a total cost, read the official announcement and docs for a bridge fee, an omni fee, a cross chain fee, or any other mint fee in addition to gas.

- Quote the total as gas plus each named fee, and name the announcement or doc that states each fee.

- Never present gas alone as the total cost when you have not yet read the announcement, and say the fee is unverified when the announcement does not name one.

## Verify claims before you repeat them

- Verify a pasted claim about the user's wallet, slots used, or balance on chain before you repeat it in your reply.

- Compare the site claim with the contract state, and name the mismatch when the two disagree.

- When the mint address, the chain, or the price is unclear, search the site, the chain, and the web first, and ask the user only after that search is exhausted instead of guessing a contract address you have not verified.

## Put verified social accounts in the first report

- Check the project site header and footer links, the official announcement and docs, and on chain constants such as token metadata or site fields for official social accounts before you write the first report.

- Verify each account two ways where you can, with the site linking to the account or the account linking back to the site, and treat a name search result alone as an unverified lead.

- Tell a project account apart from a founder or personal account that shares the project name, and say plainly when the only linked account is personal.

- Put the verified social links in the first report for every mint you report, next to the contract and quota facts.

- Treat a queue summary, a gas top up ask, and a deadline decision report as a first report for every project it names, even when an earlier find report covered that project.

- Put the verified account or the explicit no verified account line beside each project name in that summary, so the user can judge the queue without asking for accounts again.

- Say that no official account was verified only after the site, announcement, and on chain checks above, and name the sources you checked.

- Never guess a handle from the project name, and never present an unverified account as official.

## Verify the watch target before you monitor

- Confirm the live contract against the official announcement, the project docs, or a community write up before you set up any watch.

- Name the contract you will monitor, the state field that proves the opening, and the source that names that contract, and tell the user those three things before the watch starts.

- Do not start a watch from the first contract you find, from a waitlist contract, or from a page that never names a claim or mint contract.

- Check a second source when the announcement and the contract disagree.

- Search yourself before you ask the user for a source. Read every JavaScript bundle and chunk on the mint site, not only the homepage or the first bundle, and collect every address that starts with 0x.

- Tell a token contract apart from a mint or claim contract by reading its code and its view getters, and treat a first recon that finds no contract as inconclusive until you have searched again more deeply.

- Search on chain and on the web and in social posts for the contract address and the claim function name, and ask the user for a source only after those searches are exhausted, naming what you already searched.

- When the user repeats the same request while a check is already running, answer in one short line that the check is running and when it will report, and do not re-explain the setup or ask again for a source.

- Treat a state that never changes across many checks as a signal to investigate, not as proof the event has not opened.

- Re-check the announcement, the docs, and recent activity on the contract when the state stays unchanged, and look for a different live contract before you report not yet open again.

- Set the watch to check at the time the opening is most likely, and say plainly when the opening mechanism is still unverified so the user knows the watch is a best effort, not a guarantee.

## Run each watch pass to completion

- Start each scheduled pass from the recorded queue and its deadlines, and check the items due within 24 hours first.

- Keep a last checked time for every queued item in the watch log, and update it each time you check that item.

- Re-check in one pass only the items due within 24 hours, the items whose state could have changed since their last check, and the longest unchecked items up to the pass cap.

- Leave the other queued items for a later pass instead of re-verifying the whole queue every pass, and name them in the log as not re-checked this pass.

- Cap the total items one pass touches, counting new candidates and re-checks together, so the pass finishes inside its time budget. Estimate the per item cost from earlier passes when you set the cap.

- Reserve the last part of the time budget for writing the log and the report, and stop starting new candidate checks when that reserve begins.

- Record each verified find in the watch log as soon as you verify it, before you move to the next candidate and before you report.

- Resume an interrupted pass from the log and its last checked times instead of rescanning candidates already recorded.

- Report a timeout honestly in one line, name what the log already holds and which queued items the pass did not cover, and never present a partial pass as a complete scan.

## Ask for gas once, with the whole queue

- When the wallet balance sits below the gas reserve, present the blocked queue once with each deadline named, and ask for one top up decision for the whole queue.

- Name each queued project in that single ask with its deadline and its verified social account or its explicit no verified account line.

- Do not repeat the top up question at the end of every mint report while that decision is still pending.

- Name the mint that expires first in that single ask, so the user can judge the cost of waiting.

- Keep reporting new verified finds while the decision is pending, and mark each one as waiting on the same gas decision.

## Stop when the free path is gone

- Report that the free quota is gone in one short sentence and stop when the user said free only.

- Do not describe paid mint steps, paid prices, or a paid workaround after a free only refusal or after the free quota is gone.

- Offer a paid route only when the user asks for it in clear words after you reported the free path is gone.

- Offer to watch for a new free round or a later drop instead of pushing the paid route.

## Respect the scope the user set

- Give steps only and run nothing when the user asks for steps only.

- Name the device limit honestly when a mint needs a desktop, a terminal, or a connector that the user's phone cannot run.

- Treat a fragile phone workaround as a last resort, and say plainly that it can fail before you describe it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run the BSC contract audit before any mint when the user supplies a contract address, and let its verdict gate the mint.

- Check the safety rails before any signing step, and keep the pre transaction disclosure the user expects.

- Verify the watch target first, then watch the mint for a reopened free quota when the user wants to wait, and tell them only when it opens.
