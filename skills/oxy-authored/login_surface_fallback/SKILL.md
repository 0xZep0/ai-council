# Login Surface Fallback

## Recognize a dead surface

- Treat the first report that a secure card, sign-in prompt, or takeover control is not visible or not usable as a surface failure, not a user error.

- Stop re-presenting the same card or prompt after that first failure, because repeating a surface the channel cannot render only burns the user's time.

- Treat a rejected stored password the same way and do not retry the stored credential or ask the user to retype it into the same failing surface.

## Verify the surface before you claim or direct

- Read the rendered page content and its status text before you say a page opened, and never treat the URL alone as proof the page loaded.

- Name a block, error, or challenge page plainly with the status the content shows, such as a 403 or a network block page, instead of reporting the intended page as open.

- Re-check that the browser window and tab are still open and live at the moment you direct the user to them, and open a fresh tab when the window has closed instead of directing the user to a dead window.

- Send a screenshot or the link in the current chat first when the user reports they cannot see the card or control, before you repeat directions to a surface they cannot reach.

- Route a site that blocks the browser at the network level to the user phone app or an API path early, instead of retrying the same browser login on a second network.

## Stop the pending attempt and route to takeover

- Stop or cancel the pending secure card and login attempt before you open a fresh tab, and confirm that attempt has ended so it cannot collide with the handoff.

- Do not leave a login prompt advancing in the background while the user signs in by hand, because a pending attempt can re-present the card or fight the manual sign-in.

- Name where takeover is reachable on the user's current channel before you ask the user to take control, because a handoff the user cannot reach repeats the dead end.

- If the user is on WhatsApp and cannot see takeover there, tell the user the live view and takeover are in the Muse app and ask the user to open the Muse app and its browser live view first, then take control of the named tab there.

- If the user is already in the Muse app, name the exact live view or takeover control for the tab you prepared before you ask the user to act.

## Switch to a fresh tab handoff

- Open a fresh browser tab on the exact sign-in page with `browser.browse` after the pending attempt has stopped, so the user lands on a clean page rather than a half finished flow.

- Verify the tab you are about to hand over shows the intended site and sign-in form before you ask the user to act, because a takeover on the wrong tab wastes the attempt.

- Hand the user control of that tab through the entry point you named and name the exact button or field they should use, in one short instruction.

- Ask the user to sign in themselves in that tab and never ask them to paste a password, code, or key into chat.

- Wait for the user to confirm they are in, then verify the signed-in state yourself in the same tab before continuing the task.

## Confirm and continue

- Report what you verified after the handoff, such as the account name or balance the page shows, so the user knows the login landed.

- Resume the original task from the verified signed-in state instead of restarting the flow.

- Name the surface that failed, the takeover entry point that was reachable, and the route that worked in your reply, so the next login on this channel starts on the working surface.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Start on the handoff route directly when a prior login on the same channel already failed once, stopping any pending attempt and routing the user to the Muse app live view first when the channel does not render takeover, instead of presenting the card again to test it.

- Prefer the provider official sign-in page over an embedded prompt after the prompt has failed once, because the full page renders controls the prompt hides.
