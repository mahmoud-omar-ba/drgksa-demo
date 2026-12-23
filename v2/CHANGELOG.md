# DRGKSA v2 - changelog

**Version 2: the functional requirements.** Every screen, every state, every rule. Nothing is saved.

## What changed from v1, and why

- **Episode search and registration.** The programme receives episodes from hospitals, not from a blank
  form. Search comes first so a second episode for the same patient attaches to the same record.
- **The eight episode states.** v1 showed three. An episode waits for coding, is coded, is grouped, is
  priced, and can be rejected or returned to the hospital unanswered. Each state has an owner.
- **The admission date.** Payment rules and length of stay depend on it, so it drives the target.
- **The coding checks before grouping.** Discharge summary present, dates that agree with the record,
  principal diagnosis sequenced first, no outstanding query. Without them an episode is held: this is
  what stops a payment resting on an incomplete record.
- **Coding queries.** A record that does not support the codes cannot be issued silently: the reviewer
  records who was asked and how, and the answer is held with the episode.
- **Adjustment notes instead of edits.** An issued classification is read-only. What follows is a note
  with a name and a time, which is what a hospital appeals against.
- **Roles.** A hospital submits episodes and reads classifications. A coder codes and groups. A reviewer
  prices and issues. An administrator does neither.

## What is still missing

Nothing is saved. Every screen resets on reload and the numbers are sample values. Version 3 runs the
same screens against the dataset, saves changes, and writes the audit trail.
