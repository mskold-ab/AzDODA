# AzDODA contributor guide

## Development

Keep the general Azure DevOps skill in `plugins/dashboards/`. It covers organization context, projects, teams, dashboards, generic widget operations and shared queries.

Put each mskold widget in its own plugin with one skill. Use the `mskold-<widget-name>` naming pattern and register each plugin in the Codex, Claude and Copilot marketplace catalogs. Query Tile Pro lives in `plugins/mskold-query-tile-pro/`. Include the dashboard or query lookup steps a widget needs in its skill so users can install it on its own.

When changing the Query Tile Pro payload example, run its `jq` command with a sample query name containing spaces and quotes. Check that `settings` decodes from a JSON string and both query references retain the supplied ID, name and path.

## Release updates

Keep plugin names stable and use Semantic Versioning. When releasing a changed plugin, bump its version in its portable and Claude manifests and in the Claude and Copilot marketplace entries. Tag the release in Git. Refresh the marketplace and verify the installed version in a test profile before announcing the update.

The GitHub marketplace distributes the plugin directories directly. If submitting to the public ChatGPT and Codex plugin directory, package each plugin in its own ZIP and upload a new package when its skills or metadata change. [OpenAI submission guide](https://developers.openai.com/plugins/deploy/submission)
