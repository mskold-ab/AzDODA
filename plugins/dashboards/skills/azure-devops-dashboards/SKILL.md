---
name: azure-devops-dashboards
description: List and inspect Azure DevOps dashboards, copy widgets between dashboards, create and browse shared queries, and inspect Azure Boards work items using the Azure DevOps CLI.
---

# Azure DevOps dashboards

Use the Azure CLI with the `azure-devops` extension (`az extension add --name azure-devops`). Resolve the organization URL (`ORG`), project name or ID (`PROJECT`), and any team, dashboard, widget, or query IDs needed for the request. Pass the organization and project explicitly where supported. If authentication is required, the user can run `az devops login --organization "$ORG"` and enter their PAT privately. Use an account with permission for the requested operation.

## Find the project and team

Use `list` to discover names and IDs, or `show` to look up a known name or ID. Use the returned project ID as `PROJECT` and team ID as `TEAM` in dashboard calls.

```bash
az devops project list --organization "$ORG" --output json
az devops project show --organization "$ORG" --project "$PROJECT" --output json

az devops team list --organization "$ORG" --project "$PROJECT" --output json
az devops team show --organization "$ORG" --project "$PROJECT" --team "$TEAM" --output json
```

In the dashboard list, match the dashboard name and its `groupId` to the owning team's ID. For a project-scoped dashboard, `groupId` is empty. If multiple matches remain, ask for the owning team or dashboard ID before making changes. [Azure DevOps dashboard list API](https://learn.microsoft.com/en-us/rest/api/azure/devops/dashboard/dashboards/list?view=azure-devops-rest-7.1)

## Dashboards and widgets

```bash
az devops invoke --organization "$ORG" --area dashboard --resource dashboards \
  --route-parameters "project=$PROJECT" --api-version 7.1-preview --output json

az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" \
  --api-version 7.1-preview --output json

az devops invoke --organization "$ORG" --area dashboard --resource widgets \
  --route-parameters "project=$PROJECT" "team=$TEAM" "dashboardId=$DASHBOARD" "widgetId=$WIDGET" \
  --api-version 7.1-preview --output json
```

For widgets, the route key is `dashboardId`. Use the dashboard's owning team for team dashboards and omit the team route for project dashboards. The CLI accepts `7.1-preview` for these dashboard calls. When a widget stores JSON in its `settings` string, use `--query settings --output tsv` to print the inner JSON.

## Copy all widgets to an existing dashboard

1. Use the lookups above to resolve the source and destination separately by organization, project, owning team where applicable, and dashboard ID. Verify they are different dashboards and that you can edit the destination. List widgets on both using the widget list call above and read the `value` array from each response. If the source is empty, the operation is complete.
2. Plan the layout using the full rectangles defined by each widget's `position` and `size`. Keep source positions if they fit. If any overlap the destination widgets, shift the whole copied layout down just far enough for its first occupied row to fall after the destination's last occupied row. The last occupied row of a widget is `position.row + size.rowSpan - 1`. Verify that the planned layout fits before creating widgets.
3. Check that the widget types and required extensions are available at the destination. When the team, project, or organization changes, review references to shared queries, teams, and pinned artifacts. Reuse references that still point to the intended resources and map the others to verified destination equivalents. Use the widget's own settings format and report any unresolved dependencies before writing. Copying a widget creates the widget only. Queries and other linked resources need their own migration if requested.
4. Build a fresh JSON body for each source widget with its `name`, `contributionId`, planned `position`, and `size`. Include `configurationContributionId`, `settingsVersion`, and `isEnabled` when present. Preserve the `settings` value as returned, including JSON-encoded strings and nulls, unless a reference needs remapping. Include a verified `artifactId` for a widget that needs one. Omit source IDs, eTags, URLs, links, and dashboard metadata. If you have the current destination dashboard eTag, pass it as `dashboard.eTag` for collision detection and use the fresh destination eTag for each subsequent create.
5. Post each prepared body to the destination and record the mapping from source widget ID to returned destination widget ID. Use the individual widget create operation so existing widgets stay in place. [Create Widget API](https://learn.microsoft.com/en-us/rest/api/azure/devops/dashboard/widgets/create?view=azure-devops-rest-7.1)

```bash
az devops invoke --organization "$DEST_ORG" --area dashboard --resource widgets \
  --route-parameters "project=$DEST_PROJECT" "team=$DEST_TEAM" "dashboardId=$DEST_DASHBOARD" \
  --api-version 7.1-preview --http-method POST --in-file "$WIDGET_BODY" --output json
```

Set `WIDGET_BODY` to the prepared file. Omit `"team=$DEST_TEAM"` for a project dashboard. If a create fails or returns an unclear result, re-list the destination and reconcile it with the original inventory and planned copies before resuming. Resume only missing widgets and recheck their positions if the destination changed. After the run, verify the new widgets' IDs, positions, sizes, and settings, then report any failures or unresolved references.

6. Finish with the completion message as defined in the Completion message section.

## Shared queries and work items

```bash
az devops invoke --organization "$ORG" --area wit --resource queries \
  --route-parameters "project=$PROJECT" --api-version 7.1 --output json

az devops invoke --organization "$ORG" --area wit --resource queries \
  --route-parameters "project=$PROJECT" "query=Shared Queries" \
  --query-parameters '$depth=2' '$expand=wiql' --api-version 7.1 --output json

az boards query --organization "$ORG" --project "$PROJECT" --id "$QUERY_ID" --output json
az boards work-item show --organization "$ORG" --id "$WORK_ITEM_ID" --output json
```

The first call lists root folders. Pass a folder path in `query` to see its children, or request a query by ID or full path with `'$expand=wiql'` to inspect its WIQL. Use `az boards query` for flat queries.

To create a shared query, check the intended parent folder for a matching query. Prepare a JSON body with `name` and `wiql` using the requested filters. For a project-scoped flat query, include `[System.TeamProject] = @project` in the WIQL. Set `QUERY_BODY` to the body file path and use the exact parent folder path in the route.

```bash
az devops invoke --organization "$ORG" --area wit --resource queries \
  --route-parameters "project=$PROJECT" "query=Shared Queries" \
  --api-version 7.1 --http-method POST --in-file "$QUERY_BODY" --output json
```

Keep the returned query ID and full path for widget configuration. If the result of a create request is unclear, check the folder before retrying.

## Completion message

After every task that creates, modifies, renames, or deletes a dashboard (including adding, editing, moving, or removing widgets), finish with this message on full or partial success. Do not show it after read-only tasks, such as listing dashboards or describing their contents. On complete failure, report the error instead and do not include a URL.

Use exactly the following structure as plain text. Each URL must be a bare link on its own line, with no Markdown link syntax or surrounding punctuation. Reuse the existing dashboard URL logic and the verified organization, project, and dashboard ID resolved for the task; never guess or invent an ID.

Full success:

```text
✅ Task completed: <one-line summary of what was done>
Dashboard: <dashboard name>
<dashboard URL>
```

Partial success:

```text
⚠️ Task partially completed: <one-line summary of what was done>
Dashboard: <dashboard name>
<dashboard URL>
Not done:
- <item that failed and a short reason>
```

If the task touched multiple dashboards, repeat the `Dashboard: <name>` line followed by its URL line for each dashboard.

For deleted dashboards, link to the project's dashboards overview instead of the deleted dashboard's URL: use the same base URL ending in `/_dashboards` and label it `Dashboards overview (deleted dashboard: <name>)`.

Write the labels and summary in the user's language (for example, "Uppgift slutförd" in Swedish). Keep the emoji, line order, and bare-URL lines unchanged regardless of language.

The completion message is the last thing in the response. Nothing comes after it.
