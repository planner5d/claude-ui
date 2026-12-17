---
name: planner5d-model-import
description: Import the user's furniture or custom 3D models from product photos, product links or model files into Planner 5D. Use for testing whether specific furniture fits, showing it in the user's interior, replacing an existing item or comparing furniture variants in a native project. Do not use for standalone illustrations or image edits that explicitly exclude a native project.
---

# Planner 5D model import and furniture fit

For a subscription denial, use [subscription access responses](../planner5d-native-app/references/subscription-access.md). Explain the required plan and link to [Planner 5D pricing](https://planner5d.com/pricing). Keep subscription-state errors, credit limits and technical failures separate.


Use the person's actual product photo, product link or 3D file. Reuse the selected Planner panel and verify its project identity. Read [import workflow](references/import-workflow.md) before starting a new import.

1. Check `getUserModelImportCapabilities` and `listUserModels`. Reuse an existing ready owned model when possible. Do not substitute a catalog lookalike silently.
2. Use `prepareUserModelUpload` for large files, then `startUserModelImport` with the native source and stable requestId. For photo/link imports use the user's supplied source. Recover with `getUserModelImportStatus`, including after reload; do not repeat uncertain admission.
3. Use `inspectUserModel` for configuration. Require finished/submitted state before `editorPlaceCatalogItems` with `user_model/<hash>`.
4. Verify real dimensions, scale, loaded geometry and clearance using [fit evidence](references/fit-evidence.md). Missing measurements remain unknown. State a conditional fit when evidence is incomplete.
5. Save and reopen to verify placement. For “how does it look in my interior?”, finish the requested native scene and check which rendering tools are available. Return the completed image and editable project when both are requested.

A model upload is not a completed import. An imported model is not proof of fit. Native permissions, account limits and quotes remain authoritative.
