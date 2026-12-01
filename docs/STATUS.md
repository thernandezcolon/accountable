# Status

Implementation has not started.

## Done

- Intent refined (2026-12-01) after an interview: the user is a B2B services/SaaS rep; deleting a record detaches linked records instead of cascading; sized for hundreds of records; success means real daily use.

- `docs/specs.md` drafted (2026-12-01) from the intent, with proposed defaults for stage probabilities, timezone, follow-up window and backup.

- `docs/design.md` drafted (2026-12-01): tokens, layout, components and screens. Library picks added to `docs/TECH_STACK.md`.

- Three dashboard and pipeline mockups in `docs/mockups/` (2026-12-01): A classic, B midnight sidebar, C top navigation. Each has an HTML file and a Playwright screenshot (PNG). B was chosen (2026-12-01) and `docs/design.md` now describes it.

## Open

- The Deal record in `docs/intent.md` still says a deal has an organization and a main contact. With detach-on-delete, those fields must be optional, and the wording needs updating.
- Undecided: default probability per stage, timezone for follow-ups, and backup of the local data.
