# Jobs

**Jobs** is the app's single runtime surface — everything you launch anywhere
in the app reports its progress here. Two panes:

- **Running** — what's live right now (training, batch inference, imports,
  model conversion, watchers). Shows progress and lets you cancel/pause where
  the job supports it.
- **Start a job** — launch anything launchable, built from the recipes you
  defined in Configuration (a training config, a task config, a filter chain
  run, etc.)

## Why jobs live here and not in Configuration

Configuration screens define a recipe; they never run or monitor one. That
split keeps "what should happen" separate from "what is happening right now,"
and means the Watch tab's Live view and this tab's Running pane read the same
underlying task stream — they can't disagree about what's using the GPU.

## Jobs that produce a model

Training, model conversion, and model import all finish by writing a new file
into the models directory — after one of these completes, the new model shows
up wherever you pick a model (Model Configs, Canvas inference, Watch Profiles).
