---
name: hvoy-api-verify
description: Check whether the model this agent session is using is genuine, using hvoyai.com. Use when the user asks if you, this model, this session, or the current API is real, swapped, or a cheaper substitute, or how many free checks are left today. If the user explicitly gives another API address and key, check that endpoint instead. Free daily checks, no sign-up.
---

# Verify the model this session is using

hvoyai.com sends a short set of test requests to an endpoint and tells whether the answers come from the claimed model. One check takes about 1–3 minutes.

This skill runs inside the assistant. The default check is the model and endpoint this conversation is already using. Check a different API only when the user explicitly gives that API's base URL and key.

## Default: this session

Do this when the user asks to check, verify, or test the model, and does not give another endpoint. A model name alone does not start a check. Start only when this session's base URL and key are readable. If they are not, say so and ask for both. Do not ask them to paste a model name first.

1. **Model.** The model the user names for this session, such as "测一下当前会话是不是 Opus 5.5". If they do not name one, use the model this session is running. Do not substitute a different one.
2. **Base URL and API key.** The ones this session uses to call that model. Read them from this process's environment or from the assistant config that launched this session. Use an API key: `ANTHROPIC_BASE_URL` with `ANTHROPIC_API_KEY`, or `OPENAI_BASE_URL` or `OPENAI_API_BASE` with `OPENAI_API_KEY`. Do not send `ANTHROPIC_AUTH_TOKEN` or any login, OAuth or subscription token; those are not API keys and must not leave the machine. If several pairs are set, do not pick one yourself: tell the user the variable names and each pair's host, and ask which pair this session uses. If no base URL is set, use that provider's official base URL only when this session is actually calling the official API; if you are not sure, ask.
3. Run `models` and match the current model to one entry. If this session calls it by a different id, pass that id as `--model-id` and the matched name as `--model`. If nothing on the list matches, say so and stop. Do not pick a nearby model.
4. When it matches, tell the user three things in plain words: the model name, the endpoint host, and that the key is sent only to hvoyai.com for this one check and the key itself is not stored. Never show the key. Then ask the user to confirm, and start the check only after they say yes.

If this session's base URL or key is not available to you, say that you cannot see the endpoint this session is using, and ask for the base URL and the key itself. The user can paste the key in chat. Do not ask them to put it in an environment variable or to tell you the variable's name. Do not invent them, and do not search for unrelated keys.

## Another API

Only when the user explicitly gives both a base URL and a key, check that endpoint instead of this session.

- If they also name a model, match it with `models` the same way. Then tell them the model name, the endpoint host, and that the key is sent only to hvoyai.com for this one check and is not stored. Never show the key. Then ask them to confirm, and start only after they say yes.
- If they do not name a model, run `models` and let them pick. Do not assume it is the model this session is using. After they pick, say the same three things, ask them to confirm, then start.

## Handling the key

The user can paste the key directly in chat. That is enough. Do not ask them to store it in an environment variable or to name the variable that holds it.

- Never repeat the key in your replies, never put it in a command-line argument, never write it to a file.
- You pass it to the script yourself, for that one command only: set `HVOY_TARGET_API_KEY` on the command, or send it on standard input. The user does not set this variable.
- If the user pasted the key in chat, use it as given; do not ask them to paste it again.

## Commands

The script needs only Python 3 (no packages). `SCRIPT` below is `scripts/verify.py` in this skill's folder.

```bash
python3 SCRIPT models --lang en                     # models that can be checked
python3 SCRIPT quota                                # free checks left today for this IP
HVOY_TARGET_API_KEY='<key>' python3 SCRIPT run --base-url '<base url>' --model '<model>' --lang en
python3 SCRIPT resume --id '<id>' --poll-token '<poll_token>' --lang en
```

- `--lang` is the language of check titles and messages: `zh`, `en`, `es` or `ru`. Use the one closest to the user's language; for other languages use `en` and translate when you explain.
- `run` waits up to 110 seconds. If the check is still going it exits with code 3 and prints `resume_command`; run that command (it waits another 110 seconds). Repeat until it finishes.
- Every command prints one JSON object. `ok: false` means the request was rejected; show the user `error.message` (it is already in the chosen language) and, if present, when they can try again (`retry_after_seconds`).

## Explaining the result

From the JSON printed by `run` / `resume`:

- `verdict`: `pass` = the endpoint behaves like the claimed model; `fail` = it does not (likely a different or cheaper model); `error` = the check could not finish, usually because the endpoint rejected the key, ran out of balance or returned errors (`error.message` says which).
- `score`: 0–100.
- `checks`: each item has a `title`, a `status` (`pass` / `warning` / `fail`) and a `detail` sentence. Summarize the ones that are not `pass`.
- `metrics`: latency, output speed and token counts, if the user cares.
- `report_url`: a shareable page with the full result. Give it to the user when it is present. A check that ends as `error` has no report.
- `quota.remaining_today`: free checks left today.

Answer in the user's language. Lead with a one-line conclusion (genuine or not, and the score), then the notable checks, then the report link when there is one. State the result as it is; do not add hedges the result does not contain.

## Limits

- Free use: a daily number of checks per IP (resets at 00:00 Beijing time, UTC+8), one check at a time per IP. The exact numbers are in the script output: `quota.daily_limit` and `quota.remaining_today`, or run `quota`. Do not quote a number from memory. A check that fails because the endpoint rejected the key or has no balance still uses one; a check that fails on hvoyai.com's side does not.
- When the free checks run out, tell the user they can check again tomorrow, or on the hvoyai.com home page.
- Users with an hvoyai.com detection API key can set `HVOY_API_KEY` to use their paid credits instead of the free checks; nothing else changes.

## Network

The script only talks to `https://www.hvoyai.com`. In sandboxes that block outbound traffic (for example claude.ai with network access off), ask the user to allow `www.hvoyai.com`.
