# Couch — Clinical Practice Voice Agent

A voice agent where psychology students practise clinical sessions with an AI patient and receive structured verbal feedback. Built with the Cartesia Line SDK.

**One call. One patient. One debrief. That's V1.**

## Running the Example

```bash
cd examples/clinical_practice
ANTHROPIC_API_KEY=your-key uv run python main.py
```

Configure the Cartesia voice for Marcus (Australian male) via your [Cartesia dashboard](https://play.cartesia.ai) or the Calls API.

---

## How It Works

The student calls in and is immediately in-session with Marcus Chen, a resistant patient. When the student ends the session, they're handed off to a debrief coach who gives specific verbal feedback on their performance.

```
Call starts → Marcus introduces himself → Conversation (voice) →
Student ends session → Handoff to debrief coach → Verbal feedback → Call ends
```

### Two agents, one call

| Agent | Model | Role |
|-------|-------|------|
| **Marcus Chen** | Claude Sonnet | AI patient — resistant, avoidant, Australian male |
| **Debrief Coach** | Claude Sonnet | Post-session feedback — strengths, areas to improve, one takeaway |

Marcus runs as the primary agent. When the student says they want to wrap up, Marcus hands off to the debrief coach via `agent_as_handoff`.

---

## The Patient: Marcus Chen

28-year-old Australian male. First therapy session. Referred by partner Jess. Does not want to be here.

### Personality

- Dismissive-avoidant attachment style
- Values self-reliance — thinks therapy is soft
- Australian English: "I dunno," "mate," "yeah nah," sentence fragments, trailing off
- 1-4 sentences max per turn, often less

### Defence Mechanisms

1. **Minimisation** (default) — everything is "fine"
2. **Defensive escalation** — gets angry when pushed
3. **Deflection & humour** — jokes when things land too close
4. **Catastrophising** — distorts questions into extremes
5. **Therapy stigma** — bitter throwaway lines about help-seeking
6. **The Wall** — monosyllabic shutdown if badly mishandled

### Rapport System (0-100, starts at 15)

| Level | Score | Behaviour |
|-------|-------|-----------|
| Low | 0-30 | Surface answers, flat, defensive |
| Building | 30-60 | Slightly longer answers, small tests |
| Moderate | 60-80 | Vague references to dad, more present |
| High | 80+ | Real vulnerability surfaces, immediately snaps back |

**Builds trust:** reflections without interpretation, validation without agreement, normalising, asking about Jess/work before feelings.

**Destroys trust:** premature risk screening, clinical jargon, early interpretation, patronising tone, ignoring what he said.

**Critical rule:** Jumping to suicide/self-harm screening before rapport >= 50 triggers a major rupture — stacked defences make the student feel the damage.

### Backstory Layers (earned through rapport)

- **Surface:** Work's hectic, he's tired
- **Moderate (30-60):** Flat for 4 months, lost interest in footy/mates, sits in car before going inside, sleeping 10+ hours
- **Deep (60-80):** Dad left at 12, told him to toughen up, never spoken about it
- **Crisis (80+):** Passive ideation ("everyone would be better off") — never frames as suicidal, no plan/intent

---

## The Debrief Coach

After the session, the debrief coach reviews the full conversation history and delivers verbal feedback covering:

1. **Acknowledgement** — the session is deliberately hard
2. **2-3 strengths** — specific moments with clinical reasoning
3. **2-3 areas to sharpen** — specific moments with concrete alternative responses
4. **One key takeaway** — the single most important thing to practise next
5. **Encouragement** to run another session

Target: under 90 seconds of speaking time. Warm but direct, not sycophantic.

---

## Safety

- If the **student** (not Marcus) discloses real personal distress, break the simulation immediately and provide crisis resources:
  - Lifeline: 13 11 14
  - Beyond Blue: 1300 22 4636
  - Emergency: 000
- All framing uses "practice" / "training" / "simulation" language — never "treatment" / "therapy" / "care"
- Marcus handles risk-sensitive topics conservatively — passive ideation only surfaces at high rapport, always within the simulation

---

## What's Not in V1

- Text/chat mode (voice only)
- Multiple patient personas
- Multiple scenario types
- Written debrief / transcript export
- Session memory across calls
- Account system or progress tracking
- Rapport score visible to student during session
