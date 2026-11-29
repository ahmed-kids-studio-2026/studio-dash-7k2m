# events.json schema (v1)
Top level: {"schema":1,"updated":ISO time,"events":[...]}. The pipeline appends one object per step and updates it when the step ends.
Event fields:
- id: unique string
- role: director|writer|proofreader|image|animation|voice|assembly|qa|sender|hr
- task: short Arabic description
- start: ISO time with offset; end: ISO time or null while running
- status: running | done | rejected | error | waiting_approval
- output_summary: short text, no secrets, no private media
- reviewer: {role, verdict: approved|rejected|needs_rework, note} or null
- rework_of: id of the event being redone, or null
- hr_note: text written by the hr role (warning/evaluation) or null
- message: {to: role, text} for a real handoff/chat line, or null
The page invents nothing: a role is "running" only with an event status running and no end. Empty log = everyone idle. Log older than 15 min = idle.
Public site: never put prompts, children's names or media, or keys in events.json.
