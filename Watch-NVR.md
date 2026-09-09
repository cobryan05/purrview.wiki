# Watch (NVR)

The **Watch** tab is the surveillance/live-camera half of the app, built on
top of the same annotation and inference stack. It's actively being built out
— this page describes what's actually there today, not the end goal.

## Live

Lists your **watch profiles** (defined in Configuration) and whether each is
currently running. It reads the same task-instance stream as the
[Jobs](Jobs) tab, so the two views can't disagree — Jobs answers "what's
using my GPU," Live answers "is the house being watched." Click through for a
live view of a running watcher.

## Events

The recorded-event browser — meant to show clips/detections a watcher has
captured. **This is not fully built yet.** The database tables it needs
(`watch_events`, `recordings`) exist, so the tab shows a real (currently
low/empty) count rather than fake data, but the media browser itself is still
in progress.

## Setting up a watcher

1. Add a camera/stream as a **Source** in Configuration
2. Create a **Watch Profile** pointing at that source with a model to run
3. Launch it from **Jobs → Start a job**, or from Watch → Live
4. Check Watch → Live to confirm it's running

Once this catches up to the roadmap in the project's `STREAM_WATCHER_PLAN.md`,
this page will get an Events walkthrough too.
