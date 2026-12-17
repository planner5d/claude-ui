---
name: planner5d-floorplan-recheck
description: Recognize, recreate or audit Planner5D floor plans from plan drawings/images, PDF/CAD, or measured scan geometry. Compare source dimensions, rooms, walls and openings, then make native corrections while preserving valid work. Use for recognition quality and measured source-plan fidelity, not ordinary interior/facade photographs without a plan.
metadata:
  version: "0.1.9"
---

# Planner 5D floor-plan recheck

For a subscription denial, use [subscription access responses](../planner5d-native-app/references/subscription-access.md). Explain the required plan and link to [Planner 5D pricing](https://planner5d.com/pricing). Keep subscription-state errors, credit limits and technical failures separate.


Use this for source-plan recognition or a measured fidelity audit. For a standalone chat image, use the free chat recognition tool with the original image attachment. Use an owned Planner file link only when the host publishes a recognition tool that accepts it. Return the confirmed project link in chat. For a requested fidelity audit, reuse the selected Planner panel. Read [recognition workflow](references/recognition-workflow.md) before recognition or correction.

1. Inspect the source. Record rooms, dimensions, scale, doors and windows. Never infer scale from typical furniture or opening sizes.
2. Use `spacesRecognizePlan` or `editorRecognizePlan` for explicitly requested native imports, including PDF/CAD inputs and their matching status tool. Recognition creates a separate project. Poll the original job at 10–15 second intervals. Ignore long estimated-time fields; allow the normal initial 1–2 minutes, then continue from observed status.
3. Open the returned project with `goToEditorProject`. Refresh `get_planner5d_context`, then read `editorGetContext`. Compare the actual native result with the source.
4. Use [measurement ledger](references/measurement-ledger.md) and [geometry correction](references/geometry-correction.md) for changes. Verify rooms, spans, openings and connections; preserve valid existing work.
5. Save and reopen. Return the editable project and measured differences. A ready recognition job alone does not prove fidelity.

For imported furniture, continue with `planner5d-model-import` after the plan is verified.

