# Compare and apply finishes

Read current project rights and the intended objects. Find material candidates with `editorSearchMaterials` or `editorSearchTextures`, then preview the candidates. Use `editorDescribeMaterialParts` and available object-material inspection to identify the physical part and exact placeholder. Slot order alone does not identify a cabinet door, glass panel or worktop.

Record the requested change, current finish and chosen native material/texture IDs. Apply `editorSetObjectMaterial` or `editorApplyMaterialPalette` only to the intended supported parts. Keep stable requestId and binding inputs for a palette. Inspect partial per-object results; do not repeat a partial application under a new key. Object permissions and subscription checks remain authoritative.

For custom textures, use the native advertised upload limit and format. Refresh user textures in the editor when needed. Confirm the uploaded native ID before assigning it. Check image scale, repeats, orientation and grain in the actual 3D view. A color change does not prove a texture upload or correct physical material.

Compare native before/after views under a consistent camera. Verify transparent glass, mirrors, dark finishes and texture scale. Reopen the saved project. For render-only appearance variants use `planner5d-ai-studio` or `planner5d-ai-render` and label them as image changes unless native materials were also changed.
