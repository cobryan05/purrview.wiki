# Annotating Images

The **Annotate** tab has two section tabs: **Canvas / Files** (the workspace)
and **Review** (see [Review Workflow](Review-Workflow)).

## Canvas

The main annotation surface — a Konva.js canvas for drawing and editing
bounding boxes on one image at a time:

- Draw a box, assign it a **label** (hierarchical — labels can have
  sub-labels) and optional **tags**
- Edit/resize/delete existing boxes
- Run a model on the current image to auto-generate boxes, then correct them
  by hand instead of drawing from scratch
- Hotkeys for common actions — see the hotkey panel in **Settings**

## Files

Browse the image set backing the current source/dataset — pick which image to
load onto the Canvas.

## Labels vs. tags

- **Labels** are hierarchical and drive what a bounding box *is* (e.g. a
  parent label with sub-labels for finer classes). Model configs can be
  assigned per-label.
- **Tags** are flatter and generic — used for things like verification state
  (unverified / verified / rejected) and other per-box or per-image metadata.
  A tag can belong to a mutually-exclusive `exclusive_group` (verification
  tags all belong to one such group, so a box can't be both verified and
  rejected at once).

Create and manage both in **Configuration → Labels & Tags**.
