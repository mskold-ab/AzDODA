---
name: mskold-query-result-pro
description: Inspect, add, or reconfigure mskold Query Result Pro widgets on Azure DevOps dashboards, including saved queries, progress indicators, rollups, and result styling. Use for the Query Result widget supplied by the Query Tile Pro extension, not a Query Tile Pro count tile or the built-in Query Results widget.
---

# Query Result Pro

Use Query Result to display query results with progress indicators, rollups, and styling rather than a single aggregated tile value. The [product features page](https://www.mskold.com/products/QueryTilePro/features/) describes this widget within Query Tile Pro.

## Prerequisites and target lookup

Use the Azure CLI with the `azure-devops` extension, authenticated access to the target organization, and `jq` for local payload editing. Authenticate privately with `az devops login --organization "$ORG"`; never put a PAT in a command or payload.

Resolve the organization URL (`ORG`), project (`PROJECT`), owning team (`TEAM`), and dashboard ID (`DASHBOARD`). To find the team and dashboard:

```bash
az devops team list --organization "$ORG" --project "$PROJECT" --output json
az devops invoke --organization "$ORG" --area dashboard --resource dashboards \
  --route-parameters "project=$PROJECT" "team=$TEAM" \
  --api-version 7.1-preview --output json
```

For a project dashboard, omit the team route parameter from all dashboard and widget calls. Use the resolved project, team, and dashboard IDs for all subsequent operations.

Query Result is supplied by the Query Tile Pro Azure DevOps extension, not a separate Query Result extension. Check for publisher `mskold`, extension ID `mskold-Query-Tile-PRO`, and verify it is enabled:

```bash
az devops extension list --organization "$ORG" --include-disabled true --output json
```

Confirm the extension is installed and enabled before creating or editing widgets.

## Inspect a Query Result widget

List widgets on the resolved dashboard:

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --output json
```

Identify Query Result by its installed extension contribution, not its editable display name. Read the contribution ID from a Query Result widget configured through the dashboard UI. Distinguish it from the Query Tile contribution `mskold.mskold-Query-Tile-PRO.QueryTilePROWidget` and the built-in Query Results contribution.

Set `WIDGET` to the Query Result widget ID and `CURRENT_WIDGET` to an absolute path in a temporary directory:

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" "widgetId=$WIDGET" \
  --api-version 7.1-preview --output json > "$CURRENT_WIDGET"
jq '.settings | fromjson' "$CURRENT_WIDGET"
```

The outer `settings` property is a JSON string. Query Result stores its configuration in `customSettings.data`, also as a JSON string. Use the [Query Result settings reference](references/QueryResultPro-settings.md) for its fields, column types, sorting, formatting, expressions, and compatibility behavior. The Query Tile count-tile payload and its settings reference are not Query Result templates.

## Resolve the saved query

Resolve the exact saved query in the target project. Set `QUERY_PATH` to its full path, including the shared query folders:

```bash
az devops invoke --organization "$ORG" --area wit --resource queries \
  --route-parameters "project=$PROJECT" "query=$QUERY_PATH" \
  --api-version 7.1 --output json
```

Retain the API-returned ID, name, and full path. Verify that the intended viewers have access to the query. When copying across projects, resolve the destination query rather than retaining source-project references.

## Add a result widget

Add and configure Query Result through the dashboard widget catalog, then read the widget back to use its settings as the template. Use the contribution ID and settings fields from that configured widget.

Read the destination widgets and choose an available position that fits the source widget's size. With the configured source saved in `CURRENT_WIDGET`, set `TITLE`, `ROW`, `COLUMN`, and `WIDGET_BODY` (a new absolute temporary file path). Build an allowlisted create body, keeping settings as a JSON string and excluding the source widget's ID and concurrency metadata:

```bash
jq --arg title "$TITLE" --argjson row "$ROW" --argjson column "$COLUMN" '
  {name: $title, contributionId, size,
   position: {row: $row, column: $column},
   settings: (.settings | fromjson | tojson)}
' "$CURRENT_WIDGET" > "$WIDGET_BODY"
```

Before creating, inspect the decoded settings for source query, project, title, and shared configuration references. Update them using the fields from the configured Query Result widget and the destination query values. Preserve unrelated fields and keep any duplicate query references in sync.

Create on the intended destination dashboard:

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --http-method POST --in-file "$WIDGET_BODY" --output json
```

Read back the created widget and verify its contribution, ID, position, size, and decoded query references. List dashboard widgets before submitting any additional create request to avoid duplicates.

## Edit queries, progress, rollups, or styling

Read the current widget and verify its contribution before editing. Ask which query results, progress measure, rollup, or styling should change. Use the [Query Result settings reference](references/QueryResultPro-settings.md) and settings observed in this widget or a UI-configured example from the same extension version. Preserve columns, expressions, shared references, and other settings outside the request. Do not change a shared query or global style to satisfy a widget-only request without confirmation.

Save the full edited, decoded settings object as `EDITED_SETTINGS` in a temporary directory. Re-encode it and retain the current widget's `eTag` when returned:

```bash
jq --slurpfile settings "$EDITED_SETTINGS" '
  {settings: ($settings[0] | tojson)}
  + (if .eTag != null then {eTag} else {} end)
' "$CURRENT_WIDGET" > "$WIDGET_BODY"
```

Send the partial body with `--http-method PATCH --in-file "$WIDGET_BODY"` on the single-widget route above. If the widget has changed since it was read, fetch its latest settings and reconcile before retrying. [Azure DevOps widget update API](https://learn.microsoft.com/en-us/rest/api/azure/devops/dashboard/widgets/update-widget?view=azure-devops-rest-7.1)

Re-read and decode the saved settings to verify only the requested fields changed. In the dashboard UI, verify the expected rows, progress indicators, rollup values, and styling against the saved query results; a successful REST response alone does not prove that the widget renders correctly.
