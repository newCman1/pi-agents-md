# pi-agents-md

My global `AGENTS.md` for the [Pi coding agent](https://github.com/badlogic/pi-mono) — the rules every session starts with.

## What it does

It tells the agent how to work, not what to build:

- **Which tool to use** — default to `codemode` so raw file lists and logs stay inside the script and only the filtered result reaches the context; one direct call only when a single small lookup finishes the job.
- **How to investigate** — read selectively; a "no matches" claim must come with the pattern, the searched paths, and the hit count; fix the cause, not the symptom.
- **How to change code** — define done first, keep the diff to what was asked, match existing style, report dead code instead of deleting it.
- **How to report** — conclusion first, no step-by-step narration, ASCII call chains, state what was verified and what was not.
- **Background work** — long commands go to `bg_run`, never poll, one writer per tree.

## What it improves

- **Less context burned** — exploration and multi-file edits stay in one script; the agent keeps the answer, not the raw output.
- **Fewer wrong claims** — "done" requires a build and a test run; a negative claim requires a receipt; APIs are confirmed in the code instead of guessed.
- **Smaller, safer diffs** — scope stays on the request, unrelated code is left alone.
- **Answers you can act on** — conclusion first, what was verified is named, blockers are stated.

## Use

Pi reads `~/.pi/agent/AGENTS.md` as its global instruction file:

```bash
git clone https://github.com/newCman1/pi-agents-md.git ~/src/pi-agents-md
cp ~/src/pi-agents-md/AGENTS.md ~/.pi/agent/AGENTS.md
```

Other agents (Claude Code, Codex, …) use a similar file; drop the Pi-specific tool names and keep the rest.

## License

MIT — see [LICENSE](LICENSE).
