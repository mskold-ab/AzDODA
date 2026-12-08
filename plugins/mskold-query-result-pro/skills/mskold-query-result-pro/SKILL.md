---
name: mskold-query-result-pro
description: Inspect, add, or reconfigure mskold Query Result Pro widgets on Azure DevOps dashboards, including saved queries, progress indicators, rollups, and result styling. Use for the Query Result widget supplied by the Query Tile Pro extension, not a Query Tile Pro count tile or the built-in Query Results widget.
---

# Query Result Pro

Use Query Result to display query results with progress indicators, rollups, and styling rather than a single aggregated tile value. The [product features page](https://www.mskold.com/products/QueryTilePro/features/) describes this widget within Query Tile Pro. It currently leaves the Query Result Free/Paid tier undecided; do not promise a particular license tier or assume all Query Tile features apply to Query Result.

## Prerequisites and target lookup

Use the Azure CLI with the `azure-devops` extension, authenticated access to the target organization, and `jq` for local payload editing. Authenticate privately with `az devops login --organization "$ORG"` if needed; never put a PAT in a command or payload.

Resolve the organization URL (`ORG`), project (`PROJECT`), owning team (`TEAM`), and dashboard ID (`DASHBOARD`). To find the team and dashboard:

```bash
az devops team list --organization "$ORG" --project "$PROJECT" --output json
az devops invoke --organization "$ORG" --area dashboard --resource dashboards \
  --route-parameters "project=$PROJECT" "team=$TEAM" \
  --api-version 7.1-preview --output json
```

For a project dashboard, omit the team route parameter from all dashboard and widget calls. Resolve ambiguous names with the user before writing.

Query Result is supplied by the Query Tile Pro Azure DevOps extension, not a separate Query Result extension. Check for publisher `mskold`, extension ID `mskold-Query-Tile-PRO`, and verify it is enabled:

```bash
az devops extension list --organization "$ORG" --include-disabled true --output json
```

If the lookup fails or the extension is missing or disabled, report that and ask the user to verify it in organization settings.

## Inspect a Query Result widget

List widgets on the resolved dashboard:

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --output json
```

Identify Query Result by its installed extension contribution, not its editable display name. Verify the contribution against a known Query Result widget configured through the dashboard UI. Do not use the Query Tile contribution `mskold.mskold-Query-Tile-PRO.QueryTilePROWidget` or the built-in Query Results contribution, and do not guess a Query Result contribution ID by renaming the Query Tile ID.

Set `WIDGET` to the verified widget ID and `CURRENT_WIDGET` to an absolute path in a temporary directory:

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" "widgetId=$WIDGET" \
  --api-version 7.1-preview --output json > "$CURRENT_WIDGET"
jq '.settings | fromjson' "$CURRENT_WIDGET"
```

The outer `settings` property is a JSON string. Preserve the observed Query Result settings format; the Query Tile count-tile payload and its settings reference are not Query Result templates.

## Resolve the saved query

Resolve the exact saved query in the target project. Set `QUERY_PATH` to its full path, including the shared query folders:

```bash
az devops invoke --organization "$ORG" --area wit --resource queries \
  --route-parameters "project=$PROJECT" "query=$QUERY_PATH" \
  --api-version 7.1 --output json
```

Retain the API-returned ID, name, and full path. Verify that the intended viewers have access to the query. When copying across projects, resolve the destination query rather than retaining source-project references.

## Add a result widget

Start from an existing, configured Query Result widget from the installed extension version. If none is available, ask the user to add and configure Query Result once through the dashboard widget catalog, then read it back. The features page does not publish a settings schema, so do not fabricate defaults, progress formulas, rollup fields, or contribution IDs.

Read the destination widgets and choose a free position that fits the source widget's size. With the verified source saved in `CURRENT_WIDGET`, set `TITLE`, `ROW`, `COLUMN`, and `WIDGET_BODY` (a new absolute temporary file path). Build an allowlisted create body, keeping settings as a JSON string and excluding the source widget's ID and concurrency metadata:

```bash
jq --arg title "$TITLE" --argjson row "$ROW" --argjson column "$COLUMN" '
  {name: $title, contributionId, size,
   position: {row: $row, column: $column},
   settings: (.settings | fromjson | tojson)}
' "$CURRENT_WIDGET" > "$WIDGET_BODY"
```

Before creating, inspect the decoded settings for source query, project, title, and shared configuration references. Update them only using the observed Query Result schema and the destination query values. Preserve unrelated fields and keep any duplicate query references in sync. If the schema is unclear, use the widget configuration UI and read it back instead of guessing.

Create on the intended destination dashboard:

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --http-method POST --in-file "$WIDGET_BODY" --output json
```

Read back the created widget and verify its contribution, ID, position, size, and decoded query references. If the result is unclear, list widgets before retrying to avoid duplicates.

## Edit queries, progress, rollups, or styling

Read the current widget and verify its contribution before editing. Ask which query results, progress measure, rollup, or styling should change. Use settings observed in this widget or a UI-configured example from the same extension version. Preserve columns, expressions, shared references, and other settings outside the request. Do not change a shared query or global style to satisfy a widget-only request without confirmation.

Save the full edited, decoded settings object as `EDITED_SETTINGS` in a temporary directory. Re-encode it and retain the current widget's `eTag` when returned:

```bash
jq --slurpfile settings "$EDITED_SETTINGS" '
  {settings: ($settings[0] | tojson)}
  + (if .eTag != null then {eTag} else {} end)
' "$CURRENT_WIDGET" > "$WIDGET_BODY"
```

Send the partial body with `--http-method PATCH --in-file "$WIDGET_BODY"` on the single-widget route above. If the widget has changed since it was read, fetch its latest settings and reconcile before retrying. [Azure DevOps widget update API](https://learn.microsoft.com/en-us/rest/api/azure/devops/dashboard/widgets/update-widget?view=azure-devops-rest-7.1)

Re-read and decode the saved settings to verify only the requested fields changed. In the dashboard UI, verify the expected rows, progress indicators, rollup values, and styling against the saved query results; a successful REST response alone does not prove that the widget renders correctly.
