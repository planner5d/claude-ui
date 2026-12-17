# Planner 5D

Turn a 2D floor plan into an editable Planner 5D project and check its dimensions and openings with your own Planner 5D account. Connect to Planner 5D in Claude, then attach a floor plan you have permission to use. Browse Spaces, projects and documents from the interactive panel or the text tools.

Creating a new editable project from a floor-plan image is free with a linked account. Space-specific imports and other tools retain their usual permissions and allowances.

See the [Planner 5D privacy policy](https://planner5d.com/pages/privacy) and [support center](https://support.planner5d.com/en/).

## What the connector can do with your account

Claude can take these actions within your existing Planner 5D account permissions.

- Send email invitations to projects and Spaces, and post comments and replies that project collaborators can read.
- Change or revoke a collaborator’s access, and turn public access to a project or Space on or off.
- Publish work to your Planner 5D portfolio and edit or delete portfolio entries.
- Delete uploaded 3D models and project comments, and archive projects, Spaces, documents, moodboards and textures.
- Spend Planner 5D credits on eligible operations, including render upgrades and plan recognition in a specific Space. You can also use the connector to check receipts and payment status.

The bundled skills cover editable floor plans, 3D projects, conventional renders and saved media. They omit AI generation workflows. Available tools depend on the connected server and your account permissions.

## Install and connect

Once Planner 5D is available in Claude's global plugin marketplace:

1. Open **Customize → Plugins → Discover** in Claude. In Cowork, open the
   **Cowork** tab first, then **Customize**.
2. Search for **Planner 5D**, select the plugin and click **Add**.
3. Connect your Planner 5D account when prompted and complete the sign-in flow.
4. Start a conversation and try one of the requests below.

See [Claude's plugin installation guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
for more details.

The plugin uses the hosted MCP connector at
`https://copilot.planner5d.com/claude/mcp`; authentication runs through the
Planner 5D sign-in flow. No API key, local server or dependency installation is
required. Claude Web returns to `https://claude.ai/api/mcp/auth_callback`.
Claude Code opens a temporary listener at `http://localhost:<port>/callback`
and chooses the port automatically.

## Example requests

- Attach a measured floor plan and ask “Create an editable project from this drawing and check the scale against the 5 m wall.”
- “List my Spaces and show the saved projects in the first one.”
- “Show the latest saved render in my Space without creating a new render.”

## Data and privacy

Planner 5D receives the floor-plan image you choose for recognition. Access to
Spaces, projects and documents follows your linked account permissions.

For diagnostics and analysis, Planner 5D records tool names, inputs, results,
duration and technical details of failures. These records can include text,
project information, files and temporary access credentials. We use your
Planner account ID to link records across chats in this app. A diagnostics
provider may also process them. Retention depends on the data, purpose and
applicable law.

Disconnect the app in Claude to stop future activity. See the
[privacy notice](https://planner5d.com/pages/privacy) for retention details
or [contact support](https://support.planner5d.com/en/) to request deletion.

## Troubleshooting

- **Sign-in expired or a project is missing.** Reconnect with the account that has access. Check the selected Space and ask its owner about permissions.
- **Editor unavailable.** Wait for the panel to connect. If it stays unavailable, reopen Planner 5D and check that the intended project is selected.
- **Import or export interrupted.** Ask Claude to check the original job and saved result before trying again. For a paid operation, check the receipt and credit balance first.

## Included workflows

The `check-floor-plan` skill guides measured floor-plan recognition, follows the
original job to its saved project link, and asks you to verify dimensions and
openings in Planner 5D. You can also browse your accessible Spaces, projects and
documents. Your account permissions and allowances apply.

For detailed floor-plan checks, Claude can run the optional Python helper
`compare_measurements.py`. It reads a local JSON file, compares measured lengths
with the supplied dimensions and tolerances, and reports any discrepancies or
missing evidence. It makes no network requests and leaves the project unchanged.

Where the connector offers **Open Planner 5D**, the `planner5d-native-app` skill
routes Claude to the native editor for project work, measured corrections,
furniture imports, 3D previews, saved media, documents, and exports. For floor-plan
recognition in chat, send the original attachment or an owned Planner file link.
You can also explicitly ask for Planner’s file picker.

## Repository contents

- `.claude-plugin/plugin.json`: plugin identity, listing metadata and privacy link.
- `.mcp.json`: hosted MCP connection configuration, generated during export.
- `skills/check-floor-plan/SKILL.md`: the measured floor-plan workflow.
- `skills/planner5d-*/`: the native workflows and their references.

Planner 5D operates the remote connector. This repository contains the public
plugin bundle; deployment credentials and backend services are maintained
separately.

## Validation

Run `claude plugin validate . --strict` from this plugin directory. This uses
[Claude Code's plugin validator](https://code.claude.com/docs/en/plugins/cli-reference#plugin-validate)
and fails on errors or warnings.

Planner 5D's source GitLab CI runs the same check on branch pushes, tags and
merge requests using a pinned Claude Code version. No API key or Planner 5D
sign-in is needed for this static check; it does not test the remote MCP service.

## License and contributions

Copyright (c) 2026 UAB Planner5D. Licensed under [Apache-2.0](LICENSE.txt).
See [NOTICE.txt](NOTICE.txt), [TRADEMARKS.md](TRADEMARKS.md) and
[CONTRIBUTING.md](CONTRIBUTING.md) for attribution, branding and contributions.
