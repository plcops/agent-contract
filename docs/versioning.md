# Contract Versioning Rules

## Within v1 (backward compatible)
Allowed:
- Add new fields with new field numbers
- Add new enum values (never reuse numbers)
- Add new messages
- Add new job types

Not allowed:
- Renaming fields in a way that changes meaning
- Changing a field type
- Reusing or renumbering fields
- Removing fields
- Changing enum numeric values

## Breaking changes
If you must break compatibility:
- Create a new package namespace: `plcops.agent.v2`
- Keep `v1` indefinitely (agents in the wild will exist)
