# PurrView Wiki

Self-hosted image annotation, inference, and training for object detection and
image classification — with a live NVR/camera-watching mode on top.

If you haven't installed it yet, start with the [README](https://github.com/cobryan05/purrview#readme)
for Docker setup, deployment topologies, and `.env` configuration. This wiki
covers **using the app** once it's running.

## Pages

- [Getting Started](Getting-Started) — first login, the five main tabs
- [Annotating Images](Annotating-Images) — Canvas, Files, drawing boxes, labels/tags
- [Review Workflow](Review-Workflow) — filtering, bulk verification, model comparison
- [Configuration](Configuration) — labels, tags, datasets, model configs, filter chains
- [Jobs](Jobs) — running and launching training/inference/import tasks
- [Watch (NVR)](Watch-NVR) — live camera monitoring and event review (in progress)
- [Settings](Settings) — storage, hotkeys, service status

## Layout

The app is one web UI at `http://<host>:7999` with five top-level tabs:
**Annotate · Watch · Configuration · Jobs · Settings** (gear icon).
