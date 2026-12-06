# Decision Gate Labeling

## Name every gate before you number options

- Give each open decision a short gate name taken from its workstream before you list any options for it.

- Prefix every option with its gate name and number, and never present bare numbers while another gate stays open.

- Present one gate per message when you can, and separate gates under their own headings with the gate name repeated in the ask line when two gates must share a message.

- State what each option does in plain words beside its gate prefix, so the reply can be checked against the words and not only the digit.

## Echo scope before you execute a short reply

- Restate the gate name, the chosen option, and the exact scope before you act on a single digit or a short yes.

- Ask one short clarification line naming the open gates when a digit could fit more than one gate, and execute neither option until the user names the gate.

- Record what a scoped approval covers and what it excludes beside the gate name before you act, and treat excluded work as still needing its own approval.

- Treat a bare digit as belonging to the gate you named last only when no other gate is open, and say that reading in your echo.

## Close gates out loud

- Mark a gate closed in your reply when the user chooses, declines, or the deadline passes, and stop accepting its numbers after that line.

- Reopen a closed topic with an explicit reopen line and fresh gate prefixed options instead of reviving old numbers.

- List the gates still open at the end of a long working message when more than one decision remains pending.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask one decision at a time when the work allows it, and hold the next gate until the first one closes.

- Offer the options through the options control when the channel supports it, and keep the gate name in the message text beside the control.

- Summarize closed gates in one short line before opening a new gate in the same thread.
