# Review Workflow

**Annotate → Review** is where you verify boxes/images at scale instead of
one-by-one on the Canvas.

## What it does

- A **filterable card grid** of images or bounding boxes — filter by label,
  tag, confidence range, filename, verification state, and more
- **Bulk actions** — apply a label/tag change, or a verification decision, to
  every card currently matching your filter (not just one at a time)
- **Verification tags** — mark boxes as verified / rejected / left unverified;
  these are mutually exclusive per box
- **Run a model on results** — apply an inference model or a filter chain to
  the current filtered set
- **Compare models** — see how two model configs would label the same set
  side by side, useful for judging a new training run before adopting it

## Typical flow

1. Filter down to what you want to check (e.g. "unverified boxes for label X
   from the last import")
2. Skim the grid, fix anything wrong on individual cards
3. Bulk-verify what's correct rather than clicking through one at a time

Filters and bulk actions operate on the same underlying queue the Canvas
edits, so a change here shows up immediately if you switch back to Canvas on
that image.
