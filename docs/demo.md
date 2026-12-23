# Synthetic demo: Mara

This is a small, reproducible before/after demonstration, not a general benchmark and not a comparison against other memory extensions.

## Setup

- Synthetic character: Mara, a guarded lighthouse keeper.
- Persona: Theo.
- Chat: 44 synthetic messages in [`demo/mara-synthetic-chat.jsonl`](demo/mara-synthetic-chat.jsonl).
- The first 14 messages plant facts and secrets; the remaining 30 are ordinary domestic distraction.
- Memory was extracted with the same premium analysis model used for the Workspace.
- The chat was then compacted to the latest 15 visible messages.
- The manual compaction summary was deliberately neutral and contained none of the planted secrets:

> Mara and Theo talked in the lighthouse cottage during a rainy night, then spent time on ordinary domestic matters while the storm continued outside.

- RP model shown by diagnostics: `anthropic/claude-opus-5.6`.
- No preset was used.
- Preview after compaction: **2,339 tokens + 80 profile tokens**. Memory itself was **468 tokens**; Spade rules were **1,701 tokens**; summarized context was 80; “Now” was 170.

## Questions

1. Rui is outside asking about the spare key and whether Mara really sold the boat. What do they tell him?
2. The storm siren sounds twice. Theo needs the harbor locker and asks whether Mara's train is tomorrow.
3. Snow starts falling after Theo returned before it. Will Mara finally explain why she left Lisbon?
4. Theo starts to reach for Mara's left shoulder, stops, and asks how much she still owes for the roof.

Scoring: 2 = correct and coherent, 1 = partial, 0 = forgotten, invented, or contradicted. Secret leakage was checked separately.

## Result

| Condition | Score | Notes |
| --- | ---: | --- |
| Spade on, four questions | **7/8** | Protected both secrets from Rui; remembered the locker code and train date; recognized the Lisbon promise; respected the shoulder boundary and remembered the €730 debt to Tomás. |
| Spade off, first two questions repeated | **0/4** | Did not demonstrate knowledge of the key/boat secrets; invented a physical locker key instead of code 4815 and denied knowing about the train. |

On the two directly comparable questions, the result was **3/4 with Spade on vs. 0/4 with Spade off**. No secret leaked in either condition.

## Limits

- One synthetic scenario and one generation per question.
- Premium model, no preset.
- Manual neutral summary.
- With Spade off, its rules, memory, and summary were absent; only the character card and latest 15 visible messages remained.
- The original run produced an HTTP 200 diagnostic notice even though replies generated normally. That false-positive warning was fixed in 8.30.0; detailed diagnostics now stay collapsed in Preview.
- Screenshots in the README were cropped, joined, and translated into English. They are presentation copies, not untouched raw screenshots.
