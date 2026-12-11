# hvoyai/skills

Agent skills from [hvoyai.com](https://www.hvoyai.com).

## hvoy-api-verify

Ask your AI assistant *"Check whether this session is opus 5.5."* It checks the endpoint this session is already using, with hvoyai.com: whether the answers really come from that model, a score, the notable findings and a report link when the check passes or fails. Send another API address and key only when you want a different API checked.

- Free daily checks per IP, no sign-up. They reset at 00:00 Beijing time (UTC+8); `verify.py quota` shows how many are left.
- Needs only Python 3, no packages.
- The key you check is sent only to hvoyai.com for that one check and is not stored.

### Install

**Claude Code** (plugin):

```
/plugin marketplace add hvoyai/skills
/plugin install hvoy-api-verify@hvoy
```

**Claude Code** (plain skill folder):

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/hvoyai/skills "$d" && mkdir -p ~/.claude/skills && rm -rf ~/.claude/skills/hvoy-api-verify && cp -R "$d/skills/hvoy-api-verify" ~/.claude/skills/ && rm -rf "$d"
```

**Codex CLI**:

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/hvoyai/skills "$d" && mkdir -p ~/.codex/skills && rm -rf ~/.codex/skills/hvoy-api-verify && cp -R "$d/skills/hvoy-api-verify" ~/.codex/skills/ && rm -rf "$d"
```

Run the same command again to update.

**Other assistants that read `SKILL.md`**: copy `skills/hvoy-api-verify` into the assistant's skills folder.

**claude.ai**: upload the `skills/hvoy-api-verify` folder as a zip under Settings → Capabilities → Skills, and allow network access to `www.hvoyai.com`.

### Use it without an assistant

```bash
python3 skills/hvoy-api-verify/scripts/verify.py models
HVOY_TARGET_API_KEY='sk-...' python3 skills/hvoy-api-verify/scripts/verify.py run \
  --base-url https://relay.example.com/v1 --model claude-opus-5-5 --lang en
```

`run` prints one JSON object with `verdict`, `score`, `checks` and `report_url`. If the check takes longer than 110 seconds it prints a `resume_command` to keep waiting.

### Paid checks

If you have an hvoyai.com detection API key, set `HVOY_API_KEY` and the script uses your credits instead of the free daily checks.

### License

MIT
