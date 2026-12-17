# Route the user's product scenario

This inventory adapts “Planner 5D Web — Features for Partners”, read on 2026-10-08. The source describes web features, not a guarantee that every feature has a native model tool. Use live schemas, mounted providers and account policy for availability. Do not copy old prices, time promises or subscription tiers into a result.

| User goal | Workflow and actual tools | Completion evidence and boundary |
|---|---|---|
| Upload a plan image, PDF or CAD | `planner5d-floorplan-recheck`; `spacesRecognizePlan` or `editorRecognizePlan` | Original job, editable returned project, room/opening measurements, save/reopen. For multiple pages verify page-to-floor assignment; do not assume one page creates every floor. |
| Explore interior design ideas | `planner5d-ai-studio` | Reviewed generated concepts and saved media. A concept image does not create editable room geometry. |
| Import furniture from a 3D file or photo | `planner5d-model-import`; `startUserModelImport` | Finished owned model, correct configuration, native placement and measured fit. File import and photo conversion are different source types. |
| Obtain a 4K render | `planner5d-ai-render` for the available AI path; inspect existing `listProjectRenders` | Report actual pixel dimensions and generation type. Current scene tools do not submit conventional 4K renderer jobs; an AI quality setting does not prove 4K. |
| Create or edit a 2D/3D layout | `planner5d-webmcp` | Native room geometry, openings, floor identity, useful views and saved/reopened project. |
| Start with Smart Wizard | `spacesStartProjectRoomWizard` or `welcomeStartProjectWizard` opens the ordinary flow | Opening a wizard does not complete its shape/style choices or generation. Use native scene construction for an editable plan when the requested outcome allows it; explain that method. |
| Furnish from the catalog | `planner5d-webmcp`; `editorSearchCatalogQueries`, previews and `editorPlaceCatalogItems` | Real catalog IDs, appropriate dimensions, clear circulation, loaded 3D objects and persistence. |
| Find similar items using a photo | Inspect the photo; use catalog search by observed features | The current native catalog has no dedicated image-search operation. Explain visual similarity and uncertainty. Do not claim a catalog search created the user's exact custom model. |
| Compare finishes or custom textures | `planner5d-webmcp`; material search, physical part description, material palette and native texture upload | Correct physical slots, object permission, scale/grain, before/after view and saved scene. Read [finish workflow](../../planner5d-webmcp/references/finishes.md). |
| Build a moodboard | `planner5d-ai-studio` for a visual comparison; inspect `createMoodboard`, templates and `getMoodboard` for a native board | Identify whether the result is an AI Studio sheet or a Moodboard. Current board creation tools do not prove editable page composition or PDF export. Never label an empty created board complete. |
| Create a 360° panorama | Existing panorama lookup can use `getPanoramaShareUrl` | Current native model tools do not submit panorama generation. A public sharing URL is a publication action; use only within the user's sharing scope. |
| Create a 360° walkthrough | Read current native capabilities; explain unsupported generation | No current native model operation creates a camera tour. Multiple still images do not constitute a walkthrough. |
| Organize Spaces and Recents | `planner5d-project-delivery`; resource search, current action inspection and navigation | Verified Space/resource IDs, intended destination and fresh listing. Preserve unrelated contents. |
| Share or collaborate | `planner5d-project-delivery` | Exact project versus entire Space scope, recipients and Can view/Can edit permission. Opening a sharing modal is not an invitation receipt. |
| Generate or edit AI Studio media | `planner5d-ai-studio` | Correct mounted sheet, reviewed quote/draft, one admission, completed media and reopen. |
| Turn an idea into a presentation | Native plan/furniture work, then `planner5d-ai-studio` and `planner5d-project-delivery` | Original/variants/selected design remain distinct. Deliver the requested editable project, images and files separately. |
| Delegate a whole design stage to Copilot | Use the plugin's native design workflows | Fulfill the brief through real native operations. Do not start another agent, private Copilot session or server design runtime. |
| Hire a designer | Prepare an authorized project brief and verified project/files | There is no native tool for ordering this paid digital service. Explain the available external service only if requested; do not book, upsell or initiate its checkout. |
| Estimate home repairs from an inspection PDF | `planner5d-project-delivery` for reading and a source-based estimate | No native Home Repair Estimator tool exists. Label calculated ranges and assumptions; do not claim its commercial report, turnaround or contractor quote. |
| Explain feature availability | Live native policy and [subscription access](subscription-access.md) | Name the specific missing entitlement and informational pricing link. Active plan plus stale rights is a session synchronization problem. |

## Carry a combined brief to completion

Example: “Use this plan, show my sofa in it and prepare drawings for a contractor.” Verify the source plan first. Import or reuse the actual owned sofa. Configure measured dimensions, place it and check clearance. Finish only the requested design scope. Reopen the saved project. Compose and inspect the source camera before paid rendering. Export the requested drawing and verify the delivered file. Keep every unfinished requested output visible; success in one stage does not close the other stages.

Example: “Try three warmer styles for this room photo.” Work in an AI Studio sheet. Preserve the source geometry and use the same source/reference roles across variants. The deliverable is visual concepts unless the user also requests editable native modeling.

For incomplete input, ask only for information that changes the action: the source file, selected project, a measured span, target furniture or requested recipient/access. Continue useful work that does not depend on the answer. Never invent attachment URLs, account rights, native IDs, measurements or contractor rates.
