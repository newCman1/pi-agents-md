# pi-agents-md

My global `AGENTS.md` for the [Pi coding agent](https://github.com/badlogic/pi-mono) — the rules every session starts with.

## What it does

It tells the agent how to work, not what to build: which tool to reach for, how to prove a claim, how far a change may go, and how to report back.

## Before / after

**Exploring a bug** — four direct calls, raw output in context, versus one script that returns only the answer:

```text
# before — each call dumps its raw output into the context
grep -rn "NOT_READY" src/          # 300 lines
head -20 src/protocol/Codec.cpp
grep -n "decode" src/protocol/Codec.cpp
sed -n '120,160p' src/protocol/Codec.cpp
```

```js
// after — one codemode script; only the picked lines come back
const out = await tools.grep({ pattern: "NOT_READY", path: "src" });
const hits = out.split("\n").map((l) => l.match(/^(.+?):(\d+): /)).filter(Boolean);
const rs = await Promise.allSettled(
  hits.slice(0, 5).map(([, path, line]) =>
    tools.read({ path: path.startsWith("src/") ? path : "src/" + path,
                 offset: Math.max(1, +line - 5), limit: 12 })));
text(hits.slice(0, 5).map(([, p, l], i) => `## ${p}:${l}\n${rs[i].value}`).join("\n"));
```

**A negative claim** — a cut-off list, versus a receipt:

```text
before: "There is no NOT_READY handling in src/."     # came from head -5 of a long list
after:  "rg -c NOT_READY src/ -> 0 hits across 42 files (src/, tests/ excluded nothing)"
```

**"Done"** — an opinion, versus a verified statement:

```text
before: "Done — refactored the parser."
after:  "Done. python3 -m pytest tests/test_parser.py -> 18 passed.
         Not run: the GUI smoke test (no display in this environment)."
```

**Scope** — the request touches one function, versus the whole diff:

```text
before: adds a helper, reformats the file, deletes two dead functions, renames a parameter
after:  changes only the requested function; the dead functions are reported, not deleted
```

**Long commands** — foreground and polling, versus background and waiting:

```text
before: runs the full build with a timeout, retries, asks "is it done yet?"
after:  bg_run "full build" + waits for the completion notification
```

## What is inside

- **Tool routing** — default to `codemode` for exploration and batched edits, with a table for when a single direct call is enough, plus two copyable script patterns.
- **Investigation & debugging** — read selectively; a negative claim needs a pattern, searched paths, and a hit count; fix causes, not symptoms.
- **Implementation & scope** — define done first, surgical changes, stay in scope, verify before claiming done.
- **Reply style** — conclusion first, ASCII call chains, concise docs.
- **Comments & markers** — short "why" comments only; never delete existing factual comments.
- **Precedence, docs & Gerrit** — project rules override this file; code wins over docs; Gerrit push via `refs/for/*`.
- **Background tasks, goals & subagents** — long commands in the background, never poll, one writer per tree.

## Use

Pi reads `~/.pi/agent/AGENTS.md` as its global instruction file:

```bash
git clone https://github.com/newCman1/pi-agents-md.git ~/src/pi-agents-md
cp ~/src/pi-agents-md/AGENTS.md ~/.pi/agent/AGENTS.md
```

Other agents (Claude Code, Codex, …) use a similar file; drop the Pi-specific tool names and keep the rest.

## License

MIT — see [LICENSE](LICENSE).
