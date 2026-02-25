See the project-level CLAUDE.md at the repository root and `examples/basic_chat/CLAUDE.md` for Line SDK patterns.

## This Example

Two-agent voice app for clinical skills training:

- **Marcus Chen agent** — primary agent, plays a resistant therapy patient
- **Debrief Coach agent** — handoff agent, gives verbal feedback after the session

The handoff uses `agent_as_handoff` (same pattern as `examples/transfer_agent`). Marcus stays in character until the student explicitly ends the session, then transfers to the debrief coach.

### Key files

- `main.py` — Agent definitions, system prompts, and app entry point
- `README.md` — Simplified product spec and persona documentation

### Running

```bash
ANTHROPIC_API_KEY=your-key uv run python main.py
```

### Customisation

- **Voice**: Configure Marcus's voice (Australian male) via your Cartesia dashboard or the Calls API `voice_id` parameter
- **Model**: Both agents default to Claude Sonnet. Swap Marcus to Haiku for lower latency if the persona holds up
- **System prompts**: All persona rules are in `MARCUS_SYSTEM_PROMPT` and `DEBRIEF_SYSTEM_PROMPT` in `main.py`
