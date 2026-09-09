# Getting Started

## Install & run

Full Docker/`.env` setup is in the [README](https://github.com/cobryan05/purrview#readme).
Short version:

```bash
git clone https://github.com/cobryan05/purrview.git
cd purrview
./setup.sh                     # answer a few questions -> writes .env
docker compose up -d --build
```

Then open **http://localhost:7999**.

## The five tabs

| Tab | What it's for |
|---|---|
| **Annotate** | Draw/edit bounding boxes on images, review/verify tags in bulk |
| **Watch** | Live camera monitoring and recorded event review (NVR mode) |
| **Configuration** | Define labels, tags, datasets, model configs, filter chains |
| **Jobs** | See what's running (training/inference/import) and start new runs |
| **Settings** (gear icon) | Storage cleanup, hotkeys, service status |

A first-time setup usually goes: **Configuration** (create labels/tags, add an
image source or dataset) → **Annotate** (draw boxes, or run a model to
pre-label) → **Jobs** (train, or run batch inference) → **Watch** (once you
have a working model and want live camera detection).

See [Annotating Images](Annotating-Images), [Review Workflow](Review-Workflow),
[Configuration](Configuration), [Jobs](Jobs), and [Watch (NVR)](Watch-NVR) for
each tab in detail.
