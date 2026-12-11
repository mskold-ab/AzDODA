---
name: mskold-query-tile-pro
description: Inspect, add, or reconfigure mskold Query Tile Pro widgets on Azure DevOps dashboards, including the saved query behind a tile. Use for the Query Tile Pro extension and its widget settings.
---

# Query Tile Pro

Use the Azure CLI with the `azure-devops` extension and authenticated access to the target organization. For local payload editing, use `jq`. Resolve the organization URL (`ORG`), project (`PROJECT`), dashboard ID (`DASHBOARD`), and owning team (`TEAM`) from the requested target. For a project dashboard, omit the team route parameter. The Query Tile Pro extension must be installed in the organization.

To verify that Query Tile Pro is available, check the installed extensions for publisher `mskold` and extension ID `mskold-Query-Tile-PRO`. Check whether the matching extension is enabled if it appears in the list. If the lookup fails, report the error and ask the user to verify the extension in the organization settings.

```bash
az devops extension list --organization "$ORG" --include-disabled true --output json
```

List widgets with this call. To read a single widget, add `"widgetId=$WIDGET"` to the route parameters.

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --output json
```

Identify Query Tile Pro by contribution ID `mskold.mskold-Query-Tile-PRO.QueryTilePROWidget`. To inspect its settings, pipe the single-widget JSON through `jq '.settings | fromjson'`. The outer API property is a string containing JSON.

## Add a count tile

Resolve the exact saved query from the same project and retain its API-returned ID, name, and full path. To look it up, use the `wit` area and `queries` resource with `"project=$PROJECT" "query=$QUERY_PATH"` as route parameters and API version `7.1`. Read the existing widgets to choose a free position that fits the tile's size.

Set `TEMPLATE` to the absolute path of the bundled [count tile template](assets/count-tile.json). Set `WIDGET_BODY` to a new temporary file, `TITLE` to the requested title, `ROW` and `COLUMN` to the chosen grid coordinates, and `QUERY_ID`, `QUERY_NAME`, and `QUERY_PATH` to the saved query values. The template creates a 1-by-3 tile.

```bash
jq --arg title "$TITLE" --argjson row "$ROW" --argjson column "$COLUMN" \
  --arg id "$QUERY_ID" --arg name "$QUERY_NAME" --arg path "$QUERY_PATH" '
  {id: $id, name: $name, path: $path} as $query
  | .name = $title
  | .position = {row: $row, column: $column}
  | .settings.categoryTitle = $title
  | .settings.querySetting.query = $query
  | .settings.dataSets[0].querySetting.query = $query
  | .settings |= tojson
' "$TEMPLATE" > "$WIDGET_BODY"
```

Once the payload is generated, create the widget on the intended dashboard.

```bash
az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --http-method POST --in-file "$WIDGET_BODY" --output json
```

Read back the created widget and check its ID, grid position, and query. If the create result is unclear, list the widgets before retrying.

## Add a percentage tile

When the requested percentage is the share of items in one population satisfying a condition, prefer One Query over dividing counts from multiple queries. Use a query containing the entire denominator population, not just the matching items. Select `Average` of a per-work-item expression that returns 1 for a match and 0 otherwise, and use a percentage result format. Reserve multiple queries for calculations that actually require different populations or cannot be expressed per item.

For example, for the percentage of resolved bugs, resolve a saved query containing all relevant bugs, including both resolved and unresolved bugs, with `System.State` available in its columns. Generate the count payload above, then set `PERCENT_BODY` to a different temporary file and run:

```bash
jq '.settings |= (fromjson
  | .resultFormat = "P0"
  | .querySetting.aggregation = "Average"
  | .querySetting.field = "<<Expression>>"
  | .querySetting.expression = "@System.State == \"Resolved\" ? 1 : 0"
  | .dataSets[0].querySetting = .querySetting
  | tojson)' "$WIDGET_BODY" > "$PERCENT_BODY"
WIDGET_BODY=$PERCENT_BODY
```

Post and read back this payload as above. It remains a single dataset with `advancedMode: false`; `P0` formats the average fraction as a percentage (for example, 1 resolved bug out of 4 displays as 25%). Do not multiply by 100 as well. If the query returns no items, the percentage has no denominator; do not interpret an empty result as a measured 0%.

## Edit an existing tile

Read the current widget and verify its contribution ID. Decode its settings, edit only the requested fields, and preserve the other settings. Use the [settings reference](references/QueryTilePro-settings.md) to identify the saved format, choose the correct fields, and keep any legacy compatibility fields in sync. Use the [macros reference](references/QueryTilePro-macros.md) when writing a dataset expression, result expression, or formatting rule.

For a percentage of one population, use the same single-query Average pattern above when editing a tile. Keep the first dataset and any root `querySetting` mirror consistent; if converting a multi-dataset tile, ensure its result expression and compatibility fields also represent the single dataset.

Encode the full edited settings object back to a JSON string and prepare a partial widget body with that `settings` property. Include the current widget's `eTag` if returned. Send it using `--http-method PATCH --in-file "$WIDGET_BODY"` on the single-widget route above. If the widget has changed since it was read, fetch its latest settings and reconcile before retrying. Re-read the widget and verify the requested fields. [Azure DevOps widget update API](https://learn.microsoft.com/en-us/rest/api/azure/devops/dashboard/widgets/update-widget?view=azure-devops-rest-7.1)
