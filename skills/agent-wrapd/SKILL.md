---
name: agent-wrapd
description: Builds Agent Wrap'D, a short click-through story that reads your local Claude Code, Codex, and Cursor logs and scores how you run your agents on four factors (babysitting, verification, where your trust comes from on the trust pyramid, and how many agents you run at once), then calls out a custom signature move, names your archetype, and draws a shareable card. Use when the user says "agent wrap'd," "wrapd," "agentic wrapped," "my agent wrapped," "wrap my year," "/agent-wrapd," or asks for a year-in-review or agent personality test from their agent sessions.
argument-hint: "[year]"
allowed-tools: Bash(python3 ${CLAUDE_SKILL_DIR}/scripts/wrapped.py *)
---

# Agent Wrap'D

A local Python script precomputes the stats and renders a fixed HTML template, so this skill spends a few hundred tokens. Don't read the raw logs, the template, or the generated HTML yourself.

`${CLAUDE_SKILL_DIR}` below stands for the folder holding this `SKILL.md` file. Claude Code fills that path in automatically. In Codex, Cursor, or another agent, replace `${CLAUDE_SKILL_DIR}` with that folder's absolute path before running a command.

1. Inspect the log counts on this machine without reading conversation content:

   ```bash
   python3 ${CLAUDE_SKILL_DIR}/scripts/wrapped.py --scan
   ```

   The scan lists every log folder it found, including each Claude Code config directory such as `claude` and `claude-personal`, plus `codex` and `cursor`, along with the top projects and session counts. Add `--year <YYYY>` when the user names a year, and pass that same `--year` to the `--brief` run and the final render below. Without it, the later commands default to the current year and can wrap a different year than the one you scanned.

2. Unless the user told you what to include, ask once in a single question, using your multiple-choice question tool if available, with everything selected as the default:
   - which accounts or agents to include
   - all projects, selected projects, or all except excluded projects, listing the project names from the scan
   - whether they plan to share the output, recommending `--private` so the script hides session titles, file names, branches, and repeated prompts

3. Pull the compact behavioral brief of around 30 lines, with no raw transcripts:

   ```bash
   python3 ${CLAUDE_SKILL_DIR}/scripts/wrapped.py --brief [--year <YYYY>] [--sources claude,codex] [--projects a,b | --exclude-projects c] [--private]
   ```

4. Write one oddly specific, work-safe signature move under 85 characters for `--signature-move` and a one-line receipt under 130 characters for `--signature-move-note` using that brief:
   - **Behavioral facts over psychology.** Ground the signature move in at least two concrete details from the brief, such as active hours, peak time, prompt tics, parallel sessions, interrupts, the flakiest tool, or project themes when `--private` isn't set. Don't speculate about emotions or personality, and don't invent counts or durations that aren't in the brief.
   - **Action phrase.** Phrase the signature move as a repeatable habit in action form, such as "Launching 51 agents at lunch and still asking 'where we at'" or "Hitting Escape mid-run," instead of a "Most Likely to" yearbook superlative. Keep it slightly absurd and work-safe so a coworker laughs and wants to run the skill too, and avoid mean, creepy, or corporate phrasing.
   - **Zero AI clichés.** Skip generic labels such as "Wizard," "Ninja," "Guru," "Grand Vizier," and "Maestro." Match the phrasing to the person's habits, and avoid em dashes, curly quotes, and filler adverbs such as `actually`, `already`, and `just`.
   - **Honor `--private`.** When the user passes `--private`, keep project names, repo names, file names, local file paths, and session titles out of both `--signature-move` and `--signature-move-note`. The script puts custom signature text on the card and in the share copy exactly as you give it, so the wording you pass is yours to check before the wrap is shared.

5. Render the wrap with their scope and signature move:

   ```bash
   python3 ${CLAUDE_SKILL_DIR}/scripts/wrapped.py [--year <YYYY>] [--sources claude,codex] [--projects a,b | --exclude-projects c] [--private] --signature-move "<action phrase>" --signature-move-note "<one-line receipt>"
   ```

   The script writes `~/Downloads/agent-wrapd-<year>.html` and opens the file in the browser.

6. Reply with the two lines the script printed, the output path and the summary line, and nothing else. Mention once that arrow keys, Space, or a click advance the story because nothing advances on its own.

Other options, when the user asks: `--year`, `--out PATH`, `--name NAME`, `--no-open`, and `--json` to write the raw stats next to the HTML.

## Notes

- **Privacy.** Everything runs in one readable standard-library Python file for Python 3.9+, including the version macOS ships, plus one HTML template with no external dependencies or binaries. The script never touches the network, and `test_wrapped.py` pins its imports to a standard-library allowlist. The generated page sets a Content-Security-Policy with `default-src 'none'`, so the browser refuses every request except Dosu's two web fonts from `dosu.dev`. Offline, the page falls back to Georgia and the system sans font. The docstring at the top of `scripts/wrapped.py` lists every file the script reads and writes.
- **Retention cutoff.** Claude Code deletes transcripts after `cleanupPeriodDays`, 30 days by default, so its share covers what's still on disk. The `--scan` output gives each folder's session count and first log date. The `--brief` output gives one combined date span for the whole wrap. The `--json` stats give a first and last date per agent, with every Claude Code config folder combined under Claude Code. The story notes the cutoff only when one config folder's own surviving logs span about its `cleanupPeriodDays`, which is what deletion leaves behind. A short history from a recent start gets no note.
- **Token totals.** Token counts include everything the model processed: input, cache writes, cache reads, and output. Cursor transcripts contain no token counts, so Cursor adds sessions and turns only.
- **Four factors.** Each factor produces a 0-100 score and one headline stat:
  - **Babysitting.** This factor measures the median stretch of agent work between two human messages against a guessed typical 1.5 minutes, weighed against interrupts, status checks, and redirects. The headline shows the longest active stretch an agent worked without hearing from you, with a 5-minute idle cap.
  - **Verification.** This factor measures the share of hand-driven sessions that changed code and also ran tests, lint, type checks, or a runtime check.
  - **Trust.** This factor maps activity onto the trust pyramid of codebase, static analysis, verification, prose, and human review. The script sorts code edits by path into application code, test or linter configs, and rule files such as `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, and Cursor rules. Runtime checks count browser, Playwright, preview tools, and `curl` against localhost. Human review counts corrections, interrupts, and rejected tool calls. The score weighs enforced edits against prose plus human review.
  - **The line.** This factor measures average and peak sessions active in the same ten minutes, plus subagents per session against a guessed typical 1.3 sessions.
- **Archetype and signature move.** The script picks the archetype from the factor that leans hardest toward one end. Your agent writes the custom signature move from the `--brief` output, and `wrapped.py` supplies a deterministic fallback when a caller omits `--signature-move`. The wrap avoids four-letter types on purpose.
- **Dosu and Seshi slide.** After the signature move slide, one slide quotes how many times you stepped in and how many days of logs survived on disk when truncated. That slide links to Agent DevX at `https://dosu.dev` and long-term session storage at `https://github.com/dosu-ai/seshi`.
- **Closing card and JSON stats.** The final card displays the archetype, your signature move, and four numbers: hours your agents worked, the longest stretch without you, times you stepped in, and words of context you wrote. The script also computes the agents' side, repeated short prompt tics (`catchphrases`), the quick-fix read (`quick_fixes`), and older year stats for `--json`.
- **Sharing.** The Share button opens a dialog that draws the final card and signature move as a 1080x1350 image on a canvas, letting you copy or download the image, use the phone's share sheet, copy the link, or post to LinkedIn or X. The share URL uses `https://dosu.dev/wrapd?a=<archetype>&n=<four numbers>`, which `dosu-ai/dosu` (`frontend/marketing/src/app/(landing)/wrapd`) turns into a landing page and preview image. Keep `ARCHETYPES` and the `CARD` order in `wrapped.py` in sync with `frontend/marketing/src/lib/wrapd.ts` in `dosu-ai/dosu`, because the site accepts only known archetypes and plain integers. Outbound links go only to `https://dosu.dev` with `utm_source=wrapd&utm_medium=wrap` and to `https://github.com/dosu-ai/seshi`. Nothing leaves the page unless you click a link.
- **Session scope.** The factors score human-typed turns from hand-driven sessions only. The script counts headless runs such as `codex exec`, `claude -p`, and openers repeated in 3+ sessions alongside subagents as delegation. The "typical" values come from medians in a sample of hand-driven sessions, while values marked as guesses in `wrapped.py` aren't from that sample. Task genre, redirects, and go-aheads use keyword heuristics in English and Spanish.
- **Visual design.** The story matches Dosu's brand on `dosu.dev`, using PP Mondwest for headings and numbers, Mona Sans for body copy, uppercase mono for labels and buttons, the landing palette of dark, night, parchment, cream, gold, and pink, the gold rule with diamond ends, and segmented power-bar meters. The opening slide uses the Dosu mark as a title screen, the hours slide uses the factory skyline, and the pitch slide uses the conveyor from `frontend/marketing/public/adx` in `dosu-ai/dosu`. D (`assets/dosu-d.png`) sits on the final card, sized for screenshots, and the build embeds every image as a data URI. Each slide opens as a circle from the tap point. The trust factor's cost ordering comes from poteto's talk "how do I trust my agents more?"
- **Editing the story.** Copy and slide order live in `assets/template.html`, and stats live in `scripts/wrapped.py`. Run `python3 ${CLAUDE_SKILL_DIR}/scripts/test_wrapped.py` after changing either file.
