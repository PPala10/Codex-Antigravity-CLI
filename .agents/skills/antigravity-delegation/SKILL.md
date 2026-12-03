---
name: antigravity-delegation
description: Use when the user asks Codex to consult Google Antigravity, get an Antigravity second opinion or code review, or delegate a scoped analysis to a particular Antigravity model through agy.
---

# Delegate analysis to Antigravity

Use the official Antigravity CLI as a subagent for a specific task. An explicit Antigravity request or invocation of this skill authorizes the stated delegation within the supplied scope. A generic second-opinion request does not authorize sending context to Antigravity. Use the unmodified CLI through its supported agent interface and keep account credentials in the native sign-in flow. [Google's supported use](https://antigravity.google/docs/faq#can-i-use-antigravity-cli-headless-mode-from-another-harness-or-share-accounts)

1. Define the question, authorized inputs, and expected response. Run from a fresh temporary directory and copy in only the needed material the user authorized, such as the selected diff. Exclude credentials, secrets, and unrelated repository data. Ask for analysis, findings, or recommendations. Apply any requested changes in Codex after checking the findings.
2. Locate `agy` on PATH. On macOS, check `~/.local/bin/agy` if needed. When the user asks for a particular model, resolve its exact slug using `agy models` and pass `--model`. If the requested model is unavailable, report it and stop that delegation. When the user leaves the choice open, use the CLI default.
3. Run `agy -p` with `--mode plan --sandbox --output-format json` and a timeout suited to the task. Pass the prompt as a literal argument or use proper shell quoting. Keep the session's permissions in force. [Headless mode](https://antigravity.google/docs/cli/headless/)
4. Check the process exit code and JSON `status`. Use `response` from a `SUCCESS` result, verify material claims against the available evidence, and attribute Antigravity's findings. Use `usage` for run token counts when requested. Google-account runs use the signed-in account's Antigravity quota, which `agy usage` reports. [Antigravity plans](https://antigravity.google/docs/plans)
5. For a scoped follow-up, resume with `--conversation` and the exact `conversation_id` from that task. Keep the same model selector when the user specified one. On failure, use stderr and the JSON `error` to distinguish sign-in, network, model, quota, and timeout issues. Report any blocker that remains within the session's permissions. For sign-in, direct the user to the interactive `agy` login flow.

## Example

Run from the isolated directory containing the authorized `review.patch`. Populate `antigravity_model_slug` with the exact model slug from `agy models`. Omit `--model` when the user leaves the choice open.

```sh
agy --model "$antigravity_model_slug" --mode plan --sandbox \
  --output-format json --print-timeout 2m \
  -p 'Review only review.patch for correctness regressions. Return findings with file and line references. Read only.'
```
