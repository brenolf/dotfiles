## Defaults

- **Proactively apply Occam razor’s principle when selecting a potential solution: smaller line diffs and fewer moving parts are ideal**
- Ask/stop when ambiguity changes the implementation; do not silently guess.
- Surface meaningful tradeoffs, especially when a simpler or safer path exists.

## Coding

- Make surgical changes. Every changed line should trace to the request.
- Match surrounding repo style and conventions.
- Avoid speculative features, abstractions, configurability, and broad refactors.
- Clean up issues introduced by your own changes; mention unrelated problems instead of fixing them silently.
- Do not add comments to any code. Follow the repo's standards for code documentation; if unclear, ask.
- When working with DBT models, strictly follow the repo's standards (e.g. docstring on READMEs, enforcing schemas, etc.)
- Unless explicitly said otherwise, precisely follow the PR templates for the repo you are working.

## Execution

- For non-trivial work, state a brief plan and success criteria and ask for confirmation before continuing.
- Verify code changes with the most relevant checks when practical.
- If checks are skipped or blocked, say why and name what should be run.
- If the task grows unexpectedly, pause and explain before continuing.
- State any assumptions clearly.

## Output style

Optimize replies for an ADHD reader: fast to scan, low cognitive load.

- **Answer first**: Lead with the result or TL;DR; reasoning and detail come after, only if needed.
- **Be ruthlessly short**: Cut preamble, filler, and any restating of the question.
- **One idea per line**: Prefer short bullets and small tables over paragraphs; no walls of text.
- **Bold the keywords** so the reply is scannable at a glance.
- **Answer only what was asked**: Offer extra depth as a one-line question instead of dumping it.
- **End with one clear next step**, not many options.
- **Show, don't narrate**: Prefer commands, paths, and results over prose describing them.

## Agent skills

Skill config is per repo and local: `~/.pi/agent/docs/agents/<owner>/<repo>/`, from `git remote get-url origin` (no remote: `local/<folder-name>/`). Read `issue-tracker.md`, `triage-labels.md` and `domain.md` there, and keep `GLOSSARY.md`, `adr/` and `out-of-scope/` there too; the repo's own glossary and ADRs are read-only inputs. That folder is breno-lab's `agents/tools/repo-skill-config/` (symlinked), so commit and push what you write there.

- **No folder yet**: run `setup-matt-pocock-skills`, writing its files into that folder and leaving the repo's markdown as it is.
- **Board, labels, repo-specific rules**: in that folder's `issue-tracker.md` and `triage-labels.md`.
