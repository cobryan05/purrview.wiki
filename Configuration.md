# Configuration

The **Configuration** tab is where you define the building blocks everything
else in the app runs on. It's an editor — it defines recipes, it doesn't run
them (that's [Jobs](Jobs)).

The landing page groups sub-tabs by purpose, each showing a live count pulled
from the API (not a static mockup).

## Sub-tabs

- **Labels & Tags** — define your hierarchical label tree and generic tags;
  also where the inference class map (model output class → your label) lives
  as a column in this pane
- **Model Configs** — assign which ONNX model handles which label,
  hierarchically (a label can defer to a sub-model)
- **Dataset Management** — datasets and views: which images belong to a
  training/eval set, and saved filtered "views" over your image library
- **Sources** — file paths, URLs, and camera/RTSP streams that feed images
  into the app
- **Task Configs / Training Configs** — reusable job definitions (what a
  training run or a batch task should do) that Jobs launches from
- **Filter Chains** — composable filters you can run against a set of images,
  reusable from Review or from a Job
- **Watch Profiles** — camera-watching rules for the [Watch (NVR)](Watch-NVR)
  tab

## Rule of thumb

If you're defining *what something should be* (a label, a model assignment, a
dataset, a reusable job recipe), it's here. If you're *running* it, that's
Jobs.
