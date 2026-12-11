# prediction-loop plugin draft (2026-12-11)

Tested locally with a plugin directory: context injection seen, entry written; script cases pass (notification turns skipped, block on no entry, no block after write, stop_hook_active respected, silent where no work dir). Kept here until its home is decided.

## .claude-plugin/plugin.json

```
{
  "name": "prediction-loop",
  "version": "0.1.0",
  "description": "Keeps the prediction loop running: on each user message, injects the loop reminder and the latest entry; at the end of a turn, blocks once if no entry was written."
}
```

## hooks/hooks.json

```
{
  "hooks": {
    "UserPromptSubmit": [{"hooks": [{"type": "command", "command": "python3 \"${CLAUDE_PLUGIN_ROOT}/hooks/loop.py\" prompt"}]}],
    "Stop": [{"hooks": [{"type": "command", "command": "python3 \"${CLAUDE_PLUGIN_ROOT}/hooks/loop.py\" stop"}]}]
  }
}
```

## hooks/loop.py

```
"""Prediction-loop hooks. prompt: inject reminder and latest entry. stop: block once if no entry since the user's message."""
import json, os, sys, tempfile, time

NOT_USER = ("<task-notification>", "<agent-message", "Base directory for this skill", "<system-reminder")

def log_path(data):
    root = os.environ.get("CLAUDE_PROJECT_DIR") or data.get("cwd") or os.getcwd()
    return os.environ.get("PREDICTION_LOG") or os.path.join(root, "work", "predictions.local.md")

def marker(data):
    d = os.path.join(tempfile.gettempdir(), "prediction-loop")
    os.makedirs(d, exist_ok=True)
    return os.path.join(d, (data.get("session_id") or "default") + ".ts")

def last_entry(path):
    try:
        text = open(path, encoding="utf-8").read()
    except OSError:
        return ""
    i = text.rfind("\n## ")
    return text[i + 1:].strip() if i >= 0 else text.strip()

def main():
    mode = sys.argv[1]
    data = json.load(sys.stdin)
    path = log_path(data)
    if not os.path.isdir(os.path.dirname(path)):
        return  # loop not set up in this project
    if mode == "prompt":
        if data.get("prompt", "").lstrip().startswith(NOT_USER):
            return
        with open(marker(data), "w") as f:
            f.write(str(time.time()))
        ctx = ("Prediction loop: before replying, grade the previous entry against this message, "
               "update a model or rule on a partial or miss, then add a new prediction entry to "
               f"{path}. Latest entry:\n{last_entry(path) or '(none)'}")
        print(json.dumps({"hookSpecificOutput": {"hookEventName": "UserPromptSubmit", "additionalContext": ctx}}))
    elif mode == "stop":
        m = marker(data)
        if data.get("stop_hook_active") or not os.path.exists(m):
            return
        since = float(open(m).read())
        written = os.path.exists(path) and os.path.getmtime(path) >= since
        os.remove(m)
        if not written:
            print(json.dumps({"decision": "block", "reason": f"No prediction entry was written for this user message. Grade the previous entry and add a new one in {path}, then finish the reply."}))

main()
```
