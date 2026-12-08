# AzDODA

Azure DevOps Dashboard Assistant provides three independently installable plugins.

| Plugin | Workflows |
| --- | --- |
| [`dashboards`](plugins/dashboards/skills/azure-devops-dashboards/SKILL.md) | List dashboards, inspect and copy widgets, browse and create shared queries and look up work items. |
| [`mskold-query-tile-pro`](plugins/mskold-query-tile-pro/skills/mskold-query-tile-pro/SKILL.md) | Inspect, add and edit Query Tile Pro widgets. |
| [`mskold-query-result-pro`](plugins/mskold-query-result-pro/skills/mskold-query-result-pro/SKILL.md) | Inspect, add and edit Query Result Pro widgets with progress, rollups and styling. |

## Prerequisites

Install the [`Azure CLI`](https://learn.microsoft.com/cli/azure/install-azure-cli) and run `az extension add --name azure-devops`. Authenticate with `az devops login --organization "$ORG"`, where `ORG` is the Azure DevOps organization URL. Enter the PAT privately and use an account with permission for the operation. Query Tile Pro and Query Result Pro also require [`jq`](https://github.com/jqlang/jq) for payload editing and the Query Tile Pro extension installed in the target Azure DevOps organization.

## Install

Register the AzDODA marketplace from `mskold-ab/AzDODA` on GitHub once in each client, then install the plugin you want.

### Dashboard skills

| Client | Register marketplace | Install plugin |
| --- | --- | --- |
| Codex CLI | `codex plugin marketplace add mskold-ab/AzDODA` | `codex plugin add dashboards@azdoda` |
| Claude Code CLI | `claude plugin marketplace add mskold-ab/AzDODA` | `claude plugin install dashboards@azdoda` |
| GitHub Copilot CLI | `copilot plugin marketplace add mskold-ab/AzDODA` | `copilot plugin install dashboards@azdoda` |

### Query Tile Pro

| Client | Register marketplace | Install plugin |
| --- | --- | --- |
| Codex CLI | `codex plugin marketplace add mskold-ab/AzDODA` | `codex plugin add mskold-query-tile-pro@azdoda` |
| Claude Code CLI | `claude plugin marketplace add mskold-ab/AzDODA` | `claude plugin install mskold-query-tile-pro@azdoda` |
| GitHub Copilot CLI | `copilot plugin marketplace add mskold-ab/AzDODA` | `copilot plugin install mskold-query-tile-pro@azdoda` |

### Query Result Pro

| Client | Register marketplace | Install plugin |
| --- | --- | --- |
| Codex CLI | `codex plugin marketplace add mskold-ab/AzDODA` | `codex plugin add mskold-query-result-pro@azdoda` |
| Claude Code CLI | `claude plugin marketplace add mskold-ab/AzDODA` | `claude plugin install mskold-query-result-pro@azdoda` |
| GitHub Copilot CLI | `copilot plugin marketplace add mskold-ab/AzDODA` | `copilot plugin install mskold-query-result-pro@azdoda` |

### Desktop apps

- **ChatGPT or Codex desktop.** Open **Plugins** and look for the plugin under your workspace name if your workspace provides AzDODA. For a personal installation, run the Codex CLI marketplace registration command above, then reopen the desktop app and select **AzDODA** in **Plugins**. Open the plugin you want and select **Install** or **+**. [ChatGPT and Codex plugin guide](https://learn.chatgpt.com/docs/plugins) · [Marketplace registration](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
- **Claude Desktop.** Open **Customize → Plugins** and choose **Add → Add marketplace → Add from a repository**. Enter `mskold-ab/AzDODA`. In **Discover**, select the plugin you want and click **Add**. [Claude plugin guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- **GitHub Copilot desktop.** Open **Customize** in the sidebar. Use the settings control next to the marketplace dropdown to add `mskold-ab/AzDODA`. In **Browse**, find the plugin you want and click **Install**. [GitHub Copilot app guide](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app)

### Visual Studio Code

With GitHub Copilot, enable `chat.plugins.enabled` in VS Code settings if needed. Run **Chat: Open Customizations** from the Command Palette, open **Browse**, and choose **Configure Marketplaces → Add Marketplace** from the source menu. Enter `mskold-ab/AzDODA`, select **AzDODA** as the source, then install the plugin you want. [VS Code agent plugin guide](https://code.visualstudio.com/docs/agent-customization/agent-plugins)

Start a new session and ask the assistant to list dashboards for an organization and project or to add a Query Tile Pro count tile for a named shared query.

## Update an installed plugin

- **Codex CLI and personal ChatGPT/Codex desktop marketplace.** Run `codex plugin marketplace upgrade azdoda`. If you use the desktop app, reopen it to pick up the refreshed catalog. [Codex marketplace guide](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
- **Claude Code CLI.** Run `claude plugin marketplace update azdoda`, then `claude plugin update dashboards@azdoda`.
- **GitHub Copilot CLI.** Run `copilot plugin marketplace update azdoda`, then `copilot plugin update dashboards@azdoda`. [Copilot CLI plugin commands](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)

Use `mskold-query-tile-pro@azdoda` when updating Query Tile Pro or `mskold-query-result-pro@azdoda` when updating Query Result Pro. If you installed AzDODA from a managed workspace marketplace, updates follow your workspace's settings.

See [AGENTS.md](AGENTS.md) for development and release instructions.

## Troubleshooting

If Codex reports `terminal prompts disabled` while cloning over HTTPS, and your GitHub SSH key has access to the repository, register the marketplace with `codex plugin marketplace add ssh://git@github.com/mskold-ab/AzDODA.git`. [Codex marketplace registration](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
