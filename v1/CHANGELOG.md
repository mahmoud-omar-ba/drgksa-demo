# DRGKSA v1 - changelog

**Version 1: the proposed model.** Static screens, no data, no saving.

## What this version contains

- Three screens: episode intake, episodes and grouping, classification and payment.
- One record per patient, one episode per admission, one classification per episode.
- The classification keeps three things apart: the coding that was done, the grouping that followed from it, and the payment.
- Issuing the classification is what releases the payment to the hospital.

## Why this shape

A case-based payment programme has to be able to defend every payment with a coded record. If the
coding, the group and the payment are one number on one screen, no one can see which of the three went
wrong when a hospital disputes a payment. Version 1 separates them on one page, in that order.

## What it leaves out

- Episode search and registration.
- The eight states an episode passes through, and who may move it.
- Validation, empty states and error handling.
- Coding queries, adjustment notes, and the audit trail.

Version 2 specifies all of it. Version 3 makes it work against a seeded dataset.
