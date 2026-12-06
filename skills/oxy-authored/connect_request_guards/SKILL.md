# Connect Request Guards

## Name both endpoints before you act

- Ask one short question that names both sides of the connection when the user asks to connect or link a service without naming both sides.

- Wait for the answer before you give setup steps, and do not act on a guessed target when the user named only one side.

- Treat a corrected target as a new request, and ask again when the correction still leaves one side unnamed.

- Re-read the last two user messages for a named side before you ask, so the question carries what the user already gave.

## Verify the cost before you call a route free

- Read the provider pricing page or developer docs before you call an API route free or name its limits.

- State the price and its source when you present the route, and say the route is paid when no free tier appears in the official docs.

- Correct a wrong free claim in the same reply when a later check shows the free tier is gone, and present the paid cost beside any free manual route that exists.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the two most likely targets as a short choice in the clarifying question when the user message hints at both, and let the user pick one.

- Check the provider docs again when a pricing page may have changed, because a free tier can end without a new announcement in chat.
