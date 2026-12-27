# Global guidelines (pi)

## Tool routing & `codemode`
- **Default to `codemode`** for codebase exploration, chained lookups, diff/log scans, 2nd lookup on the same task, or 3+ file edits (raw output stays in script; only JS-filtered `text()` enters context).
- Use direct `read`/`grep`/`find`/`ls` only when 1 small call finishes a known lookup; use direct `edit` (parallel `edits[]`) for 1–2 already-read files.
- **Turn rules:** Max 1 `codemode` per turn. After 2 consecutive direct read-only turns on the same task, merge remaining reads into 1 `codemode`; after 2 direct `edit` turns on different files, batch remaining edits in 1 `codemode` (sequential `await tools.edit`). Fix & rerun a failed script once; never fall back to paging raw `bash`.
- **Direct-call bans:** No bare `bash` for file reads/searches (`ls`/`cat`/`head`/`tail`/`sed -n`/`grep`/`rg`/`find`), no `sed -i`/`python3`/`cat >` to edit project files, no `curl`/`wget` for web docs (use `web_search`/`fetch_content`).
- **Inside `codemode`:** `tools.bash` is unrestricted; use `Promise.allSettled` for independent reads and sequential `await` for edits. Return shapes: `read`→text, `grep`/`find`/`edit`→string, `bash`→`{output,exit_code,truncated}` (check `exit_code !== 0`). For counts/negatives use `rg -c ... || true`. Dedupe/aggregate to target ≤12 KB output. Never call async/control tools (`bg_*`, `subagent*`) inside `codemode`.
- Only `edit` text read in an earlier turn; take paths from context/`find`.

## Investigation, implementation & verification
- Read selectively; never re-query facts already in context. Confirm APIs/signatures/enums in headers or producer code instead of guessing.
- Load-bearing negative claims need pattern + scope + hit count (note `.gitignore` or use `rg --no-ignore`).
- Stop exploring once evidence closes the question or causal chain (`file:line` root cause). Make the simplest surgical change within scope without skipping validation or error paths.
- Ask first only when extra work expands scope/risk (≤2 sentences); otherwise state assumption and act. Verify with build/tests before claiming done, and state what was/wasn't verified.

## C++, comments, docs & Gerrit
- **C++:** Before editing/reviewing `.cpp`/`.h`/`.hpp`, read `~/.pi/agent/skills/cpp-coding-rules/SKILL.md` (once per session & after compaction) and run its §8 `rg` audit on touched files after edits.
- **C++ style (always):** No single-use helper wrapper layers, no forward declarations (order definitions or include headers), and `.cpp` files use `using namespace X;` at top — never wrap implementations in `namespace X { ... }` or anonymous `namespace { ... }` (use `static` / file-scope `constexpr`).
- **Comments:** Sparse, 1–2 lines for non-obvious *why*/units/spec facts; preserve module markers (e.g. `borrowed`) and factual comments.
- **Precedence:** user instruction → module `AGENTS.md` → project `AGENTS.md` → this file. Code wins over docs/READMEs (flag conflicts as `<doc> file:line`).
- **Gerrit:** `git fetch origin && git rebase origin/<branch>` before pushing; push only via `HEAD:refs/for/<branch>` (never `refs/heads/*`); never add `Co-Authored-By:`.

## Background tasks & subagents
- `bg_run`: for long builds/tests/servers (2–6 word name; `isAgent: true` only for agent CLIs). Never poll—wait for completion notifications; on failure make 1 bounded `bg_logs` call; clean up with `bg_kill`.
- `subagent`: dispatch only `worker` or `reviewer` (read-only) for genuinely independent work; for C++ tell them to follow `cpp-coding-rules` + §8 audit and report verification.

## Reply style
- Reply in the user's language (English for code/identifiers/commits/comments). Conclusion first, concise (2–5 bullets for simple answers), no question restatement or step narration.
