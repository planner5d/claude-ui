---
name: planner5d-native-app
description: Use the Planner 5D app for native projects, Spaces, design, recognition, furnishing, model imports, furniture fit, saved AI Studio images/videos, specifications, quotes, project documents and exports. Route a task to its native workspace and tools before editing.
---

# Planner 5D native app


Explicit user instructions take precedence over these workflow guidelines. Complete the authorized scope and preserve the person's exclusions, accepted design and existing work.

For a standalone floor plan attached in chat, start and poll recognition in chat. Use the original PNG, JPEG or WebP, and ask the user to reattach it if the host cannot access the original. In hosts that support an owned Planner file link, the user may also supply that link. Use the published standalone recognition tool for that input. Open the file chooser only on request.

For interactive work, reuse the selected Planner 5D panel. Call `open_planner5d` when there is no active panel or the user asks for a new view. Start with the public `panel_id` from the selected panel or opener. If context reports unavailable, call `open_planner5d` once to recover the same view, then refresh context with the returned panel ID. Stop dependent calls if recovery fails.

1. Read `get_planner5d_context` with the public panel_id. Require ready status. It returns document_id, path and available registered operation names. Use the returned canonical panel_id for later calls.
2. Choose operations from that context's `available_tools`, then use the host's Tool Search, when available, to load their published schemas. Tool Search can expose tools unavailable on the current page. Call each operation directly with panel_id, the non-null current document_id and a unique operation_id alongside its typed inputs. If context is still connecting, wait for readiness; do not submit null or invented document IDs.
3. Reuse the exact operation_id and input to recover an uncertain call. Native requestId or job IDs have their own lifecycle. Never replay an unconfirmed write under a new ID.
4. After navigation, refresh get_planner5d_context and confirm the intended destination before dependent calls. Reconnect a selected panel in place. Report a connection failure if recovery fails; do not silently create another window.

If the editor does not appear or stays on “Connecting,” check the returned panel ID with `get_planner5d_context`. A launch acknowledgement alone cannot confirm that the editor opened. For `connecting`, wait briefly and check that panel once more. If it still cannot report a ready document, stop editor calls and explain what you observed. Use the host’s `message_if_still_unavailable` when provided. Otherwise, for example, say “Planner 5D accepted the request to open the editor, but the editor hasn’t connected to this chat. I can’t see or edit your plan here yet.” If the launcher returned a public `browser_url`, offer it for opening Planner 5D directly. If a panel is visible and offers **Reconnect**, suggest using it. Mention account reconnection only when the tool reports an authentication or consent error. If the chat exposes no launcher, say that the editor tool is unavailable in this chat; do not claim a launch was attempted.

Use the host’s standalone floor-plan recognition workflow for a saved project link. For editable geometry, measured corrections and downstream workflows, use the native panel unless a preferred Sandbox tool covers the requested step. Explain any native quote or credit charge and obtain approval before submitting it.

If the host cannot load `get_planner5d_context` or a required named operation,
refresh the connection's tool metadata and try discovery again. If it remains
unavailable, report the missing operation and continue independent supported work.
Do not bypass a denied permission, credit limit or rejected native operation.

Choose only the relevant workflow:

- Editable design, rooms, furnishing, kitchens and measured clearance: `planner5d-webmcp`.
- The person's furniture/model, scale and fit: `planner5d-model-import`.
- Image/PDF/CAD recognition and source fidelity: `planner5d-floorplan-recheck`.
- Spaces, documents, specifications, estimates, collaboration and PDF/CAD delivery: `planner5d-project-delivery`.
- For a broad product request or an unfamiliar feature, read [user scenarios and capability boundaries](references/user-scenarios.md). Load only its relevant workflow references.


Use goToSpaces, goToEditor or goToEditorProject for navigation. A tool can be registered but unavailable on the current page. Navigate to its provider, refresh context and keep the same panel. Native ownership, edit access, account limits, quotes and credit checks remain authoritative.

For a combined request, complete plan recognition and comparison, furniture placement and fit, then any requested render. Verify the native business result and saved project or file. Accepted jobs, screenshots and queued exports are not completed deliverables.

Treat a missing provider, missing operation and denied account access as different conditions. Navigate once to the documented provider and refresh context. If no operation supports the requested action, explain that boundary and complete independent supported work. Do not invent a tool or substitute generated pixels for editable geometry.

For subscription access denials, follow [subscription access responses](references/subscription-access.md). State which feature is unavailable without the required plan and include [Planner 5D pricing](https://planner5d.com/pricing). Verify the denial cause first. An active plan with stale session access is a synchronization problem, not a missing subscription.

Do not call app-only delivery or renewal tools, inspect private launch metadata, collect login codes or start purchases through model tools. Use normal user-facing account setup outside the workflow. Keep supporting research separate from native geometry and saving.
