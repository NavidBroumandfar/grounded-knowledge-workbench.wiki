# Grounded Knowledge Workbench

**Which documents should be available before an AI assistant starts answering?** This example lets you inspect the selection directly using three fictional documents.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/grounded-knowledge-workbench/71b40a44b7880577f918c64c0c5ca3400d777d7d/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/grounded-knowledge-workbench/71b40a44b7880577f918c64c0c5ca3400d777d7d/docs/visuals/workflow.svg" alt="The implemented policy filters a synthetic corpus by role. An unknown role returns an error. Model-based retrieval remains planned.">
</picture>

## Compare the same collection across roles

After following the [quick start](https://github.com/NavidBroumandfar/grounded-knowledge-workbench/blob/main/README.md), run these commands from the repository root.

```bash
uv run gkw status --json
uv run gkw access --role reader --json
uv run gkw access --role engineer --json
uv run gkw access --role reviewer --json
```

| Role | Expected evidence |
| --- | --- |
| Reader | Operations overview |
| Engineer | Operations overview and maintenance runbook |
| Reviewer | Both documents plus the review register |

Start with the reader result and identify exactly which document each additional role introduces. A reader result containing the review register would fail this example, regardless of the quality of any later answer.

The [release evidence](https://github.com/NavidBroumandfar/grounded-knowledge-workbench/blob/main/docs/RELEASE_EVIDENCE.md) covers the manifest, provenance and role-based selection. Model-generated answers are outside this exercise.
