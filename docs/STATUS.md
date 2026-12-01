# Status

Implementation has not started.

## Done

- Intent refined (2026-12-01) after an interview: the user is a B2B services/SaaS rep; deleting a record detaches linked records instead of cascading; sized for hundreds of records; success means real daily use.

## Open

- The Deal record in `docs/intent.md` still says a deal has an organization and a main contact. With detach-on-delete, those fields must be optional, and the wording needs updating.
- Undecided: default probability per stage, timezone for follow-ups, and backup of the local data.
