---
name: planner5d-ai-studio
description: Create and compare visual concepts, room-photo restyles, image edits, moodboard-like sheets and videos in Planner 5D AI Studio. Use for work on a native AI Studio canvas, including references, selected image areas, variants, resolution changes and saved media. A render from an editable Planner scene starts with planner5d-ai-render.
---

# Planner 5D AI Studio

Follow the person's requested source, variants and exclusions. Use `planner5d-native-app` for panel reuse, schema discovery and page identity. Read [canvas workflow](references/canvas-workflow.md) before creation, editing or generation. Read [concept comparison](references/concepts.md) for restyling, furnishing concepts, moodboards or a presentation sequence.

1. Locate the intended Space and sheet. Reuse existing work. Create a sheet only when needed. Navigate with `spacesNavigate`, refresh context and require the mounted AI Studio provider.
2. Read `aiStudioGetContext` with the actual `expectedSheetHash`. Confirm write access, permitted models, reference roles, current draft revision, jobs, media and credits.
3. Configure the supported request. Review its quote and source before `aiStudioGenerate`. Use a stable requestId, current expectedDraftRevision and authorized maximumCredits. Native billing and permissions remain authoritative.
4. Recover the original operation or media after uncertainty. Check source fidelity, actual resolution and requested output type. Reopen the sheet and verify the saved output. A queued job or prepared edit is not a completed image.
5. Deliver accessible media and the sheet, with any concrete unfinished requirement. A download count means downloads started; verify the file before claiming delivery.

For missing entitlement, read [subscription access](../planner5d-native-app/references/subscription-access.md). Explain the specific restriction and link to [Planner 5D pricing](https://planner5d.com/pricing). Do not start a subscription or credit purchase. An image concept does not change the editable room or establish furniture fit.

Use `show_planner5d_media` to show saved image and video originals inline and expand them to fullscreen. Read current canvas IDs first. This read does not generate, change selection or spend credits. Use the viewer download action when the user needs the original on disk.
