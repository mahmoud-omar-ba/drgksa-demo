# DRGKSA v3 - changelog

**Version 3: the working version.** The same screens, against the seeded dataset, with saving.

## What changed from v2, and why

- **A real dataset.** 24 patients, 37 episodes, 24 grouped records, 19 classifications, 16 review slots
  and a seeded audit trail. Every episode's dates follow from its state, so a settled episode has a
  submission date before its signature and a returned one has no classification.
- **One place for the words.** Episode, MDC, funding stream, patient number and classification come from
  the project configuration, not the code.
- **Persistence.** An episode raised in the intake screen appears in the list, survives a reload, and
  carries its audit entries. Reset returns the seed.
- **The coding record and the payment stay linked.** The coding panel on the grouping screen and the
  payment text on the classification come from the same episode, so a classification cannot cite coding
  that was never done.
- **The checks.** `node build/check.mjs` drives a browser through the flows end to end: create, validate,
  issue, add an adjustment note, reset. Fifteen checks, all passing on the shipped data.

## What a reviewer should look at first

1. Open a grouped episode, read the coding panel, then the classification.
2. Issue a classification and confirm the episode becomes Claim settled.
3. Switch to the hospital in the header and confirm the classification is readable and not editable.
4. Try to issue with an empty payment text, and with the attestation unticked.

## Known limits

- No grouper is bundled. The coding panel is a stand-in for the grouping record.
- Tariffs on the classification are demo values, not a published schedule.
- The role switch is a demo convenience: it changes who the screen thinks you are, not what you may do.
