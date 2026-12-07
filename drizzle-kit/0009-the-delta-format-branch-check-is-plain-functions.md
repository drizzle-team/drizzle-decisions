# The branch check of the delta format is a set of plain functions

`check` and `generate --fix-conflicts` find the conflicts of a folder with the delta format through plain functions in `src/commutativity`: `findConflict`, `detectBranchConflicts`, `describeFootprint` and `conflictTargetOf`. They read only the parsed snapshots and their stored `footprints`, so they need nothing from a dialect. The same functions run for every dialect with the delta format. A dialect only builds the footprints when `generate` writes a snapshot.

This record replaces the consequence of ADR 0007 that keeps the abstract commutativity class so that other dialects can extend it. The other parts of ADR 0007 stay valid.

## Considered options

- An abstract commutativity class with one subclass for each dialect, as ADR 0007 planned. Postgres and Cockroach would each have a subclass. Each subclass would hold only its footprint builder, because the check and the report text are the same for both. The class adds a snapshot type parameter and a callback that reads the footprints of a snapshot, although every delta-format snapshot stores them in the same field.
- One check function that takes a dialect object with its rules. The check reads only stored footprints, so the object would carry nothing that the check uses.
- A list of statement types for the report text. Every new statement type of a dialect would need an entry. A rule on the kind of the target covers new types without a change.

## Consequences

- A new dialect with the delta format registers its `DeltaFormat` with its footprint builder. It registers nothing for `check`.
- The commutativity file of a delta-format dialect holds only the footprint builder.
- The registry of commutativity classes lists only the dialects that store a full state in every snapshot. They keep the conflict-list class, and the abstract base class is removed.
- The report text comes from the kind of the target. A statement on an enum, a sequence or a view, and a statement on a table whose type ends in `_table`, name the schema of the target. A constraint, a policy and a privilege name their table. The text is the same as before.
- Stored footprints do not change.
