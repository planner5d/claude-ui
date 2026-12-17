# Planner 5D

Turn a 2D floor plan into an editable Planner 5D project and check its dimensions and openings with your own Planner 5D account. Connect to Planner 5D in Claude, then attach a floor plan you have permission to use. Browse Spaces, projects and documents from the interactive panel or the text tools.

Try “Check my floor plan against the 5 m wall.” Creating a new editable project from a floor-plan image is free with a linked account. Space-specific imports and other tools retain their usual permissions and allowances.

See the [Planner 5D privacy policy](https://planner5d.com/pages/privacy) and [support center](https://support.planner5d.com/en/).

## What the connector can do with your account

Claude can take these actions within your existing Planner 5D account permissions.

- Send email invitations to projects and Spaces, and post comments and replies that project collaborators can read.
- Change or revoke a collaborator’s access, and turn public access to a project or Space on or off.
- Publish work to your Planner 5D portfolio and edit or delete portfolio entries.
- Delete uploaded 3D models and project comments, and archive projects, Spaces, documents, moodboards and textures.
- Spend Planner 5D credits on eligible operations, including plan recognition in a specific Space. You can also use the connector to check receipts and payment status.

The plugin works with editable floor plans and 3D projects. You can inspect the current editor view and browse or download existing media. It does not prepare or queue new renders, images, videos, or audio.

## Install and connect

Once Planner 5D is available in Claude's global plugin marketplace:

1. Open **Customize → Plugins → Discover** in Claude. In Cowork, open the
   **Cowork** tab first, then **Customize**.
2. Search for **Planner 5D**, select the plugin and click **Add**.
3. Connect your Planner 5D account when prompted and complete the sign-in flow.
4. Start a conversation, attach a measured floor-plan drawing and ask:
   “Check my floor plan against the 5 m wall.”

See [Claude's plugin installation guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
for more details.

The plugin uses the hosted MCP connector at
`https://copilot.planner5d.com/claude/mcp`; authentication runs through the
Planner 5D sign-in flow. No API key, local server or dependency installation is
required. Claude Web returns to `https://claude.ai/api/mcp/auth_callback`.
Claude Code opens a temporary listener at `http://localhost:<port>/callback`
and chooses the port automatically.

Uploaded floor-plan images go to Planner 5D for recognition. Access to account,
Space, project and document data follows your linked account permissions.

## Included workflows

The `check-floor-plan` skill guides measured floor-plan recognition, follows the
original job to its saved project link, and asks you to verify dimensions and
openings in Planner 5D. You can also browse your accessible Spaces, projects and
documents. Your account permissions and allowances apply.

Where the connector offers **Open Planner 5D**, the `planner5d-native-app` skill
routes Claude to the native editor for project work, measured corrections,
furniture imports, 3D previews, saved media, documents, and exports. Use Planner’s
file picker for local originals when Claude cannot provide attachment bytes.

## Repository contents

- `.claude-plugin/plugin.json`: plugin identity, listing metadata and privacy link.
- `.claude-plugin/icon.png`: Planner 5D listing icon.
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
