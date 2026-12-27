# pi-agents-md

Compact global `AGENTS.md` (~3.8 KB) and slim companion settings for the [Pi coding agent](https://github.com/badlogic/pi-mono). Keeps `codemode`, `high` thinking effort, and full C++ coding rules while cutting step-1 system prompt size by ~50% (~19.6K → ~9.6K tokens).

## Files

- [`AGENTS.md`](./AGENTS.md) — global rules: `codemode` routing, surgical edits, verification receipts, C++ style + `cpp-coding-rules` §8 audit, Gerrit `refs/for/*`, `bg_run` & `worker`/`reviewer` subagents, concise replies.
- [`settings.example.json`](./settings.example.json) — `codemode: "on"`, `defaultThinkingLevel: "high"`, `worker`/`reviewer` subagents, no `goal`/`todo` bloat, excludes noisy cross-tool `~/.agents/skills/*`.

## Use

```bash
git clone https://github.com/newCman1/pi-agents-md.git ~/src/pi-agents-md
cp ~/src/pi-agents-md/AGENTS.md ~/.pi/agent/AGENTS.md

# Optional: apply slim settings & restrict pi-background-tasks to process tools
cp ~/src/pi-agents-md/settings.example.json ~/.pi/agent/settings.json
echo 'export PI_BG_FEATURES=process' >> ~/.bashrc
```

## License

MIT — see [LICENSE](LICENSE).
