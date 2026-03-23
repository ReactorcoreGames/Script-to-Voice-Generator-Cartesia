# Cohesive Script Template

Use this when you want a **continuous scene** — characters talk to each other, the
dialogue flows from start to finish as a story or performance.

**Tips:**
- Give each character a distinct speaking style — sentence length, vocabulary, and
  rhythm should differ between characters. Ask the AI to avoid having everyone speak
  in the same register.
- After generating, load the file into Tab 1 and check the parse log for formatting
  errors. Fix and reload if needed.
- Test individual voices in Tab 2 with "Test Voice" before running full generation.

---
<!-- Everything below this line is the prompt. Select from the next line downward. -->

I need you to write a script for an audio performance. I will describe the scenario and
characters below. Write the dialogue so it reads naturally when spoken aloud by a
text-to-speech voice.

---

**SCENARIO:**
[Describe the scene, setting, and situation. A short paragraph is enough.]

**CHARACTERS:**
[List each character:
- SpeakerID: Who they are, how they speak, their personality.]

**LENGTH:**
[Roughly how many lines or exchanges, or describe the scene length.]

---

**FORMAT RULES:**

Write every spoken line as:
```
SpeakerID: Dialogue line.
```

- `SpeakerID` must be the same short identifier every time that character speaks.
  Alphanumeric, spaces, hyphens, and underscores are allowed. 20 characters maximum.
- One dialogue line per text line. Never wrap a single speech across multiple lines.
- Keep lines under 4000 characters each (shorter is almost always better).
- End every line with a period, question mark, or exclamation mark.
- For pauses, write `(1.5)` on its own line. The number is seconds.
- For stage directions or comments, write `// Direction here` on its own line.
  These will not be voiced.
- Text in square brackets on a dialogue line `[like this]` is passed through to
  Sonic-3 as-is. `[laughter]` triggers AI-generated laughter at that point. Other
  bracket content is stripped from the reference sheet but reaches the API unchanged.

**IMPORTANT — Writing for Cartesia Sonic-3 TTS:**

**`[laughter]`** — Place inline anywhere to trigger AI-generated laughter:
- `JACE: I told him it was cancelled [laughter] and he believed me.`
- `DANA: [laughter] You are unbelievable.`

**`<break time="Xs"/>`** — Mid-sentence pause (API-native, inside the clip):
- `I know... <break time="0.8s"/> I just can't do it.`
- Use `<break>` for pauses within a line. Use `(1.5)` on its own line for pauses between lines.

**`{emotion: X}`** — Per-line emotion override. Place immediately after the SpeakerID, before the dialogue:
- `ARIA: {emotion: angry} You never listen!`
- `ARIA: {emotion: sad} I know. I just don't know how to fix it.`
- Falls back to the Tab 2 speaker default when not set.
- **Critical rule: emotion must match the dialogue content.** Mismatched emotion degrades output.
- The 6 primary emotions give the most reliable results: `neutral`, `angry`, `excited`, `content`, `sad`, `scared`
- Full list of all 56 values: neutral, happy, excited, enthusiastic, elated, euphoric, triumphant, amazed, surprised, flirtatious, curious, content, peaceful, serene, calm, grateful, affectionate, trust, sympathetic, anticipation, mysterious, proud, confident, angry, mad, outraged, frustrated, agitated, threatened, disgusted, contempt, envious, sarcastic, ironic, distant, skeptical, sad, dejected, melancholic, disappointed, hurt, guilty, bored, tired, rejected, nostalgic, wistful, apologetic, hesitant, insecure, confused, resigned, anxious, panicked, alarmed, scared, contemplative, determined

Ellipses `...` produce a natural pause. Em-dashes and commas affect pacing naturally.
`**bold**`, `_italic_`, and `~~strikethrough~~` are all stripped silently — they have
no effect on delivery. Use punctuation, word choice, `[laughter]`, and `<break>` instead.
