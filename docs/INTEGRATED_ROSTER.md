# Integrated roster configuration

Use a new, versioned study ID: `python3 scripts/studio/studio.py study start <slug> --name "<name>" --mode integrated`.

The recorder discovers the current agent files and records the roster on the activation event. Legacy studies retain the original seven when no integrated roster is recorded; actual observed additional consultant tasks are still shown. Do not change the roster of an active study. Never reuse an old study slug for a different scope.

Full integrated independent research needs all 16 specialist findings, not only the original six. The dashboard's evidence checklist adds these directed cross-reviews to the legacy matrix:

- `mechanical-engineering`: `electrical-engineering`, `sustainability-engineering`
- `electrical-engineering`: `mechanical-engineering`, `lighting-design`
- `construction-delivery`: `project-technology`, `traffic-transport`
- `traffic-transport`: `construction-delivery`
- `lighting-design`: `electrical-engineering`, `leed-platinum`
- `sustainability-engineering`: `environmental-technologies`, `mechanical-engineering`
- `robotics-automation`: `ai-strategy`, `hospitality-operations`
- `hospitality-operations`: `real-estate-hospitality`, `robotics-automation`
- `leed-platinum`: `sustainability-engineering`
- `senior-cost-accounting`: `investment-banking`, `construction-delivery`
- `investment-banking`: `senior-cost-accounting`
- `real-estate-hospitality`: `hospitality-operations`

The expected paths follow `research/cross-review/<reviewer>__on__<target>.md`. The Director must report any missing required review as an unresolved gate. Do not change a historical event or fabricate an execution to satisfy the checklist. Existing visual-office quality gates and private export still need to be reconciled with this roster logic before deployment; see `prompts/CONTINUE_17_AGENT_INTEGRATION.md`.
