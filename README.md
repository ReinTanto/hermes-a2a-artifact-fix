# a2a-reply-text

Fix for Hermes Agent's A2A plugin: `a2a_call` surfaces the wrong artifact when a
peer emits sideband data artifacts (e.g. trace events) before the final text
answer.

## The bug

`_reply_text_from_result()` in `plugins/platforms/a2a/tools.py` returned the
**first** artifact with extractable text. `extract_text()` renders data parts as
JSON, so any data-only artifact (a trace/lifecycle sideband) that precedes the
real answer wins.

Reproduced against the `a2a-opencode` adapter, which emits artifacts in this
order:

1. `trace.lifecycle` — data part (JSON: `state: started`)
2. `response` — **text part: the actual answer**
3. `trace.lifecycle` — data part (JSON: `state: finished`)

Result: `a2a_call` displayed the `state: started` JSON instead of the answer,
even though the task completed successfully.

## The fix

Two-pass artifact selection:

1. **Prefer** the first artifact carrying a non-empty **text part** (the final
   answer — v1.0 `{"text": ...}` and v0.3 `{"kind": "text", ...}` both match).
2. **Fall back** to the first artifact with any extractable text (data parts
   render as JSON), preserving the old behavior for data-only replies.

The status-message and bare-Message fallbacks are unchanged.

## Applying

```bash
cd hermes-agent
git apply a2a-reply-text.patch
uv sync --group dev
uv run pytest tests/plugins/test_a2a_plugin.py -q
```

Note: a running gateway loads the plugin at startup, so restart the gateway
(`hermes gateway restart`) after applying for live sessions to pick it up.

## Tests

Adds `TestReplyTextFromResult` to `tests/plugins/test_a2a_plugin.py` — 5 cases:

- text artifact wins over a leading data artifact (the regression)
- data-only artifact falls back to the JSON render
- status message when there are no artifacts
- v1.0 text-part shape
- wrapped `{"task": ...}` payload unwrapping

Full A2A suite after the fix: **170 passed, 17 deselected** (integration/live).
