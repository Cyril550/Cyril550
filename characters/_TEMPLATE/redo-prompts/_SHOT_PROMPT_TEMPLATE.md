# {{Redo | Shot}} Prompt — "{{Shot name}}", {{CHARACTER NAME}}

Source clip / reference: `{{file or id}}` ({{why it's being redone, if a redo}}).
Duration {{s}}, {{resolution}}, {{fps}}.

## What the source shows (transcribed)
- Character / action: {{}}
- Props and which hand holds what: {{}}
- Camera: {{framing, height, angle, movement}}
- Lighting: {{}}
- Set dressing: {{}}

## Instructions — what to keep, what to change
Regenerate {{this exact shot | this new shot}} using **{{CHARACTER NAME}}**
per the locked master reference:
`characters/{{folder}}/reference-sheet.{{ext}}` +
`characters/{{folder}}/STYLE_GUIDE.md`.

Attach the reference sheet image to the generation call alongside this text
prompt — do not rely on text alone for the character design.

### Character specifics
- Outfit: {{locked base outfit, or a logged variant}}
- Pose = closest locked pose: **"{{pose label}}"**{{ blended with "..."}}
- Expression = **"{{expression label}}"**
- Props / blocking: {{}}
- Palette: character stays on its locked palette; {{accent}} is the one
  warm note in frame.
- Render style: {{direction from the guide's Render Style table}}

### Continuity rule
Do not freelance a new pose/expression outside the locked sets. If the shot
genuinely needs something not on those lists, define it as a new approved
entry in `STYLE_GUIDE.md` first, then generate from that.
