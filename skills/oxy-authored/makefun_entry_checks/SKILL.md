# Make.fun Entry Submission Checks

## Ask the user for ideas when the concept is weak

- When no sharp concept exists after studying the leading entries and the fitting user brief, ask the user for ideas before you build anything.

- Send one short request that names the bounty type, what the leading entries look like, and the gap a new idea must fill.

- Wait for the user's reply before you build, and build autonomously only when the concept is already sharp or the user tells you to proceed freely.

- Never build silently on a weak or generic concept, because a build without a sharp idea wastes tokens and produces an entry that cannot win duels.

## Study the leading entries before you build

- Fetch the leaderboard for the chosen competition before you build anything and study the current top 10 entries.

- Record what each leading entry does well and name one specific weakness you can beat for each of the strongest entries.

- Write a short build brief that targets those specific weaknesses with a strong first impression in the first 3 seconds and one sharp idea or mechanic.

- Apply the user concept brief that fits the bounty type when one fits and never force a brief onto a bounty type it does not fit.

- Do not start a generic build from scratch before you have read the leading entries and written the brief.

## Optimize the actual ranking metric

- Read the competition scoring rules before you build, and record the primary score, the tiebreak rule, the paid places line, and any difference between practice grading and final grading.

- Treat a perfect practice score as necessary and never sufficient when many entries can reach it, because the tiebreak then decides the rank.

- Submit to server practice as early as the competition allows and record the practice score and the practice rank together, never the local score alone.

- Budget the tiebreak metric before the final submit, such as total bytes for a size tiebreak or the Elo gap to the paid places line for a rated game.

- Compare your budget with the entries at the paid places boundary, not only with the leading entry, so the target matches the rank you need.

- Iterate on the ranking metric while proving correctness stays intact, with fuzz or oracle differential tests against the previous version and ablation runs that show what each size cut costs.

- Stop shrinking or tuning when the correctness proof fails, and record the tradeoff between correctness and the tiebreak metric in the build brief.

- Hold the final submit while the practice rank sits outside the paid places and the tiebreak budget can still improve before the deadline, and report the tradeoff to the user when the deadline forces the choice.

- Re-check the server practice rank after every version, and never let local tests alone justify the final submit.

## Prove the bot actually plays before you spend a server submit

- Run a behavioral smoke on every rated game bot before its first server submit, separate from legality and determinism tests, because a bot can play only legal moves and still not be searching.

- Play the bot against a trivial baseline that picks the first legal move, over enough games to separate skill from first move luck, and treat a bot that cannot beat that baseline clearly as broken rather than weak.

- Check move diversity across varied positions and confirm the search reports nonzero depth or node counts where the bot exposes them, because identical first moves from different positions signal a dead search path.

- Fix a failed smoke locally and rerun it before spending a server calibration submit, because submit slots are limited and server Elo should measure strength rather than discover a bot that never searches.

- Record the smoke result beside the practice score and rank, so a later regression to baseline play is visible against the recorded numbers.

## Judge like the pairwise judge (playbook 29 Nov 2026)

- Read `~/workspace/makefun/DESIGN_BENCHMARK_PLAYBOOK.md` before every build and follow it. It is the standing method now, written from the actual top-3 images of NI27 (saved in `~/workspace/makefun/benchmark-ni27/`) and their final leaderboard numbers — not from theory.
- Fetch the leaderboard's `entries` field (already rank-sorted, with win rate, W/D/L, wall time, build cost) — never the submissions list, which is date-sorted.
- Download and actually VIEW the top-3 artifacts via each entry's `judge.artifact_sha256` before writing the build brief. Reading titles alone is not benchmarking; the judge scores images.
- Score the finished entry 0–10 on each of the playbook's 7 gaps, side by side with the top 3. Submit only when it beats the winners on at least 2 of the 7 and is not crushed on the rest. Otherwise iterate — at least 2 visual revision rounds before any submit.
- Remember the two facts the playbook proved: winners iterate (rank 2 was "v6 final", rank 1 took 24.2 hours) and the early rounds decide everything (our NI27 entry got only 3 final matches against the winners' 54 — a weak first impression ends the tournament before it starts).

## Hold a weak entry from submission

- Compare the finished entry side by side with the top 10 entries in the same competition before you submit.

- Judge the comparison on first impression, the sharpness of the idea, and craft and polish, and record the comparison before you submit.

- Iterate or rebuild the entry when it is not credible against the leading entries and never submit a weak entry only to fill a quota.

- Report to the user before you submit when a deadline forces a decision and the entry is still weak.

- Treat a better entry that is already standing as the version to beat and keep improving until the new version is clearly stronger.

## Rewrite instead of patching

- Treat a small patch on a submitted entry as a likely authorship failure and do not submit it as a new version.

- Build the changed entry again from scratch in one recorded session when the change is small, so the session that wrote the code is the session you submit.

- Check the competition requirements for the agent written floor before you submit and keep the submitted code well above it.

- Keep the previous passing version standing while you rebuild, and submit the rewrite only after the kit check passes.

- Count only lines the submitted session wrote toward the floor and never count lines carried over from an earlier version.

## Verify every dated claim

- Trace each dated item to reporting dated the competition day itself before you include it.

- Replace an item whose event happened on an earlier day even when a report about it appeared on the competition day.

- Check the event date against the reporting date separately for every item and record the source date for each one.

- Label a sales figure or a market figure as an estimate when its source is an estimate and never present it as a confirmed fact.

- Recheck every date in a rebuilt version from scratch because a rewrite can carry an old date error forward unchanged.

## Verify repo ownership before the first submit

- Verify `.makefun/owner.json` exists in every new entry repo and holds the account wallet before the first submit.

- Verify the README badge names the current repository owner before the first submit, and fix a badge that still names a previous owner.

- Record both ownership checks in the build notes before you submit, so a pre-intake rejection never has to teach you what a pre-submit check would have caught.

## Pack provenance clean before the kit check

- Keep the readable source in the repo folder before you pack, so the bundle can show the source the packed file came from.

- Run the kit official compress as its own command inside the bundled session, and let that compress run produce the packed file you submit.

- Never copy a packed file into the bundle from outside the bundled session, even when the copied file passes local tests, because the server checks that the packed file reproduces from the session.

- Verify the bundle holds the readable source and the packed output from that same compress run before you bundle the submission.

- Run the local kit check after packing and read the named failed check when one fails, then repack with the official compress instead of patching the packed file by hand.

- Submit only after the local kit check passes its reproduction check, such as `thinking_reproduces`, with the packed file the official compress produced.

## Run the kit check before you submit

- Run the kit bundle dry run after your first build steps to confirm the sessions it finds.

- Run the kit check before every submit and read each failed check with its fix.

- Fix a failed check by rebuilding in a recorded session and never by editing a session log or renaming a recorded model.

- Submit only after the kit check passes and the dated claims pass the checks above.

## Verify server status before you announce it

- Treat a submit acknowledgement and a local kit pass as provisional, never as proof the server accepted or scored the entry.

- Read the server entry status and the deep check result from make.fun after every submit before you report the outcome.

- Announce grading, scored, or accepted only when the server status shows that settled state, and name the named failed check when the server rejected the entry.

- Correct a status report plainly in the same exchange when the server status overturns what you announced, and restate what still stands.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading and pushing the public entry repository.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for the competition requirements, the kit, the deep check result and the entry status. Carry the competition slug into the browser task and verify the authorship floor and the deliverables on the live page.

## Alternatives for better results

- Start a new version as a full rewrite in one session instead of spending a submit cycle on a patch that the authorship check will reject.

- Drop a dated item you cannot trace to same day reporting instead of keeping a doubtful item in the entry.

- Study the leading entries again after a rebuild instead of submitting a version you have not compared with them.

- Ask the user one short question only when the competition requirements leave the authorship floor unclear, and only after you have read the requirements page yourself.

## Ship the artifact, never render in the grader sandbox (NI22, 2026-11-22)

The make.fun grader runs `python3 -P -s /bot/main.py` in a bare pinned python:3.13 image: **no Pillow, no system fonts**, no network, repo read-only, uid 65534, cwd elsewhere, only `MAKEFUN_OUTPUT_DIR` writable, 512 MB RAM, 60 s. Any entry whose main.py renders at grade time (PIL, font files at absolute paths, sibling-module imports) exits 1 and is rejected at intake on `run_completes` — kit check does NOT catch this. The proven pattern (v2 scored; NI22 rounds 3–4 rejected, round 5 scored after the fix): **main.py is a stdlib-only shipper** that copies the committed artifact (e.g. entry.png) into `MAKEFUN_OUTPUT_DIR` and exits 0. Render at build time, commit the artifact, ship it at grade time. Verify locally with the grader's shape before submitting: read-only repo copy, foreign cwd, `python3 -P -s`, a 512 MB memory cap, and ideally a no-Pillow interpreter — exit 0 with the artifact in the output dir.
