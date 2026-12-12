# VIXNODE Website Builder

Version **3.5.3**. Plan, design, preview and publish VIXNODE websites from a plain-language brief.

## Capabilities

- Build single-page sites or plan multi-page sites with a Main Layout and optional Child Layout.
- Prepare previews and follow the confirmation workflow before page mutations and publication.
- Use the multi-page website wizard to create drafts in one build, attach references per page, and resume an interrupted build.
- Preserve existing layouts, bindings, placeholder identifiers and unrelated page content when editing.
- Compose website directions from industry, user-need, visual-style, experience and locale modules.
- Start from 14 reusable recipes and a bundled snapshot of 62 platform palettes.
- Coordinate typography, complete heading phrases, spacing and line height for Traditional Chinese, Japanese, Korean and English.
- Design immersive compositions using lines, geometry, layers, negative space and coordinated page motion, with specifications for optional 3D objects and WebGL implementation in the target project.
- Test and configure API data sources belonging to one VIXNODE project, review actual JSON and field structure, and confirm readable field Display Names before saving.
- Update page-level SEO metadata and verify sharing images in the published HTML.

## Components

| Component | Purpose |
| --- | --- |
| Skill `vixnode-website-builder` | Website workflow and progressively loaded design resources |
| MCP server `vixnode-mcp-server` | Remote VIXNODE tools at `https://www.vixnode.com/mcp` |
| `skills/vixnode-website-builder/skills/library/` | Shared modules, composition guidance, 14 recipes and immersive implementation specifications |
| `skills/vixnode-website-builder/skills/themes.json` | Bundled palette snapshot; request live palettes when needed |

The Skill includes 36 bundled resources. Begin at [SKILL.md](skills/vixnode-website-builder/SKILL.md) and read the relevant references from the installed package. The bundled workflow guidance does not require a server connection.

## Installation

### Load the Claude Code plugin from GitHub

1. Follow the [official Claude Code installation guide](https://code.claude.com/docs/en/overview#get-started) and sign in.
2. Follow the [official guide to loading a local plugin](https://code.claude.com/docs/en/plugins/create) using the Vixnode Website Builder repository as the plugin source.
3. The included `.claude-plugin/plugin.json` and `.mcp.json` identify the plugin and its remote MCP server. Sign in to VIXNODE when prompted and review the requested permissions.
4. Ask Claude to identify the connected VIXNODE account and list your projects before choosing a site.

### Connect directly to remote MCP

1. In Claude, open **Customize → Connectors**, then choose **Add custom connector**. In other clients, use the equivalent remote MCP connection settings.
2. Name the connection **VIXNODE** and enter `https://www.vixnode.com/mcp`.
3. Connect and authorize the VIXNODE account you want to use. If your organization manages connectors, ask its administrator to enable the connection.

A direct connection makes the remote tools available according to the client and your permissions. Install the GitHub plugin to load the bundled Skill and design references. For connection steps and supported options, see the [Claude connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) and the [VIXNODE MCP setup guide](https://www.vixnode.com/docs/vixnode_mcp).

VIXNODE hosts the MCP server. The authenticated connection is needed for operations on saved VIXNODE projects, such as reading pages, saving drafts, and publishing. Users can plan sites from the bundled Skill without connecting. Review the [VIXNODE Privacy Policy](https://www.vixnode.com/Privacy) for the service's data practices.

## Tool Overview

| Task | Representative tools | What you can do |
| --- | --- | --- |
| Account and projects | `get_account_info`, `get_website_projects` | Verify the active account and find a project |
| Page creation and editing | `create_project_page_preview`, `modify_project_page_preview` | Review new pages or changes to existing pages before confirming |
| Drafts and publication | `publish_project_page`, `get_published_page_html` | Publish a confirmed page and check its public version |
| Images, videos, and files | `get-photo-gallery`, `get-video-library`, `get-file-library` | Browse project media and locate files; the catalog also lists upload tools |
| SEO, domains, and versions | `get_project_page_seo_setting`, `validate_project_domain`, `get_project_page_html_history` | Inspect SEO, validate domain settings, and review saved versions |
| Documentation and design references | `get_docs`, `get_reference_themes` | Find product guidance and live theme palettes |
| Multi-page website wizard | `preview_website_build`, `get_website_build` | Review a site plan and follow an existing batch |
| Project API data sources | `get_api_connections`, `test_api_connection_get` | Inspect project API definitions and test an authorized GET request |

See the [complete VIXNODE MCP tool catalog](https://www.vixnode.com/docs/vixnode_mcp) for the available tools and their purposes. Use the schemas exposed by your connected client for inputs and confirmation requirements.

## Multi-page Website Wizard

Use the wizard to review a site plan and create drafts for several pages in one build. Review the main layout, optional child layouts, page URLs, and navigation in the widget. Choose which pages to publish when their drafts are ready, or clear all selections to keep every page as a draft.

Attach reference files to the individual pages that need them, such as images, documents, or spreadsheets. In the default external generation mode, the connected AI model reads each page's saved references and generates the drafts without using VIXNODE generation credits. Choose platform AI generation explicitly to use VIXNODE generation credits.

Track the same build in the widget and the VIXNODE project. If the conversation is interrupted, reopen the original build and continue the remaining work using the saved page attachments. When the connected client does not offer the wizard tools, use the VIXNODE platform wizard or the individual page preview workflow.

### Quick start

1. Open an existing VIXNODE project and ask for a main layout plus Home, Classes, and Recipes pages using the multi-page wizard.
2. Review the plan in the preview card. Attach the course PDF to **Classes** and the spreadsheet to **Recipes**.
3. Check the URLs and publishing selections. To keep every page as a draft, clear all publishing selections before confirming.
4. Open the progress tree in the card or the VIXNODE project. Check which drafts are ready and whether any selected pages have been published.
5. If you leave the conversation, ask for the existing build in the same project and resume the unfinished pages using its saved attachments.

See the [interactive wizard walkthrough](https://news.vixnode.com/vixnode-guides/multi-page-website-wizard) and the [platform wizard guide](https://www.vixnode.com/docs/create_multi_page_website).

## Compatibility and Troubleshooting

| If you see this | What to check |
| --- | --- |
| The wizard or its interactive card is missing | Check whether the client exposes the multi-page tools and supports their interactive cards. Use the VIXNODE platform wizard or individual page previews when the card is unavailable. |
| The project is missing | Confirm the connected VIXNODE account and look for the project again. If needed, reconnect with the account that has access. |
| An attachment cannot be read | Check that it is attached to the correct page and that the client accepts the file. Provide a readable replacement if the tool reports an error. |
| A build is still running or the chat was interrupted | Open the existing build in the project or ask the model to reopen it. Check its progress before retrying an item or starting a new build. |
| You want drafts only | Clear the publishing selections on the review card before confirming. Ask to verify draft and publication status after the build. |
| A tool is missing or an action is blocked | Review the live tool list, permissions, and client approval prompt. If needed, reconnect and retry from the existing preview or task. |

## Project API Data Sources

API connections are resources of a single project and use the same project `dataset.json` structure as the VIXNODE editor.

| Tool | Purpose |
| --- | --- |
| `get_api_connections` | Read one project's saved data-source definitions with sensitive values redacted |
| `save_api_connection` | Create or update project configuration without calling its target API or publishing |
| `test_api_connection_get` | Send one real authorized GET request and inspect its response and structure |
| `test_api_connection_post` | Send one real explicitly authorized POST request; remote data may be modified |

GET and POST tests are independently exposed. Their methods are fixed, method overrides are rejected, and a saved definition with a different method is rejected before sending. Consult the live tool schemas and availability; tools subject to host review may be unavailable until approved.

For a test-first flow, show the actual data and structure, ask whether to propose Display Names, use user-defined names or keep original keys, and wait for confirmation before saving. Saving a connection does not update already published pages. Before changing an existing definition, explain possible effects on bindings, forms and other consumers.

The `usageMode` values `binding` and `flexible` are intended-use labels only. They do not create bindings or form code, select requests, or change execution. Actual calls follow the platform workflow and page code. When generating webpage API calls, prefer the native JavaScript fetch API by default. Keep private credentials out of browser code, treat response content as untrusted data, and check browser CORS/CSP separately from server testing.

## Example Prompts

- "Build a landing page for my coffee roastery using warm colors and Traditional Chinese headings."
- "Plan five pages for my law firm with a shared header and footer."
- "Use the multi-page wizard for my bread workshop. Let me attach a course PDF to the Classes page and a spreadsheet to Recipes. After I confirm, create drafts only."
- "Reopen my bread workshop build and continue the remaining pages using the saved attachments."
- "Design an immersive portfolio using continuous lines, geometry and coordinated scrolling."
- "Update my pricing page and show a preview first."
- "Test this project's GET API, show its fields, and let me confirm Display Names before saving."
