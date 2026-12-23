# pi-agents-md

My global `AGENTS.md` for the [Pi coding agent](https://github.com/badlogic/pi-mono) — the rules every session starts with.

## What it does

It tells the agent how to work, not what to build:

- **Which tool to use** — default to `codemode` so raw file lists and logs stay inside the script and only the filtered result reaches the context; one direct call only when a single small lookup finishes the job.
- **How to investigate** — read selectively; a "no matches" claim must come with the pattern, the searched paths, and the hit count; fix the cause, not the symptom.
- **How to change code** — define done first, keep the diff to what was asked, match existing style, report dead code instead of deleting it.
- **How to report** — conclusion first, no step-by-step narration, ASCII call chains, state what was verified and what was not.
- **Background work** — long commands go to `bg_run`, never poll, one writer per tree.

## Before / after

| Before this file | After |
|---|---|
| The agent reads files one `cat`/`grep` at a time and the raw output floods the context | Exploration and multi-file edits go through one `codemode` script; only the filtered result reaches the context |
| "No matches" from a `head -5` list that was cut off | A negative claim carries the pattern, the searched paths, and the hit count |
| "Done" without building or testing | Done is defined first, the build and tests are run, and what was verified is stated — and what was not |
| The diff also refactors unrelated code and deletes dead code it noticed | The diff stays on the request; unrelated findings are reported instead |
| Long step-by-step narration, answer buried at the end | Conclusion first, short bullets, ASCII call chains |
| Long builds run in the foreground; the agent polls while waiting | Long commands go to `bg_run`; the agent waits for the notification instead of polling |

## Use

Pi reads `~/.pi/agent/AGENTS.md` as its global instruction file:

```bash
git clone https://github.com/newCman1/pi-agents-md.git ~/src/pi-agents-md
cp ~/src/pi-agents-md/AGENTS.md ~/.pi/agent/AGENTS.md
```

Other agents (Claude Code, Codex, …) use a similar file; drop the Pi-specific tool names and keep the rest.

## License

MIT — see [LICENSE](LICENSE).
