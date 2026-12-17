---
name: planner5d-webmcp
description: Build, furnish, edit, or assess native Planner5D homes from briefs, measurements, floor plans, furniture/model sources or interior/exterior reference pictures. Use for room and house design, furniture fit, showing the user's furniture in their interior, plan-to-render workflows, and verified project handoff through the Planner 5D app or browser WebMCP. Keep observed, measured and proposed details distinct.
metadata:
  version: "0.2.5"
---

# Planner 5D native design

For a subscription denial, use [subscription access responses](../planner5d-native-app/references/subscription-access.md). Explain the required plan and link to [Planner 5D pricing](https://planner5d.com/pricing). Keep subscription-state errors, credit limits and technical failures separate.


Use the selected Planner panel and the direct published tools described in `planner5d-native-app`.

1. Read the available editor context with `editorGetContext` when listed. Use the current `available_tools` and workflow guide to check capabilities and keep unsupported limits explicit. Coordinates use world centimeters. Keep the project identity, revision and permission checks.
2. For a new plan, use the available `projectCreateScene` or `editorCreateScene`. Read [design workflow](references/design-workflow.md) and [room construction](references/room-construction.md) before geometry work. Confirm the native floor limit before bulk floor creation. Verify the access graph, openings and measured dimensions.
3. Use `editorSearchCatalogQueries` and `editorPlaceCatalogItems` when available to find and place furniture. Use returned catalog data and inspect placed objects for fit. For a complete kitchen, use the available `editorGetKitchenCapabilities` and `editorGenerateKitchen`. Use the person's imported product when requested; follow `planner5d-model-import`.
4. Use [fit evidence](references/fit-evidence.md) for dimensions, loaded bounds and clearance. Use [picture reconstruction](references/picture-reconstruction.md) for interior or exterior references. Keep observed, measured and proposed details distinct.
5. Inspect the result, save through normal native behavior, reopen the project and confirm the requested layout. A preview or AI image does not replace a saved editable project.

Load only the relevant reference and operation schemas. Preserve undo, partial receipts and uncertain-operation recovery. For a final scene image, check which rendering workflows the host provides.
