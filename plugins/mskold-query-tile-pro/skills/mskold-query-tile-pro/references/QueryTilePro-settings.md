# Query Tile PRO – settings format

Persisted configuration of the **Query Tile PRO** dashboard widget, as implemented by the React widget and config page.

Sources: `src/react/Common/ISettings.ts` (`IWidgetCustomSettings` and related types), `src/react/QueryTile/config/configTypes.ts` (`defaultQueryTileSettings`, `updateConfig`, `serializeSettings`), `src/react/QueryTile/tile/types.ts` (`parseQueryTileSettings`), `src/react/QueryTile/tile/lib/tileFormatting.ts` (`tileFormatting`).

## Storage

The widget SDK exposes the serialized settings as `widgetSettings.customSettings.data`. The Azure DevOps REST API exposes the same JSON string in the widget's top-level `settings` property. For an `az devops invoke` request, decode that string, edit the object, and serialize it once into the top-level `settings` property of the request body. [Widget SDK settings](https://learn.microsoft.com/en-us/javascript/api/azure-devops-extension-api/customsettings) · [Widget REST update](https://learn.microsoft.com/en-us/rest/api/azure/devops/dashboard/widgets/update-widget?view=azure-devops-rest-7.1)

The widget reads the string with `parseQueryTileSettings` → `updateConfig`. Empty or invalid JSON yields the defaults (the tile shows its "configure" state). The widget `name` is always overwritten at load by the dashboard widget name.

Cross-widget settings (style sets, groups, functions, data sources, templates) are not part of this JSON; they live in the global settings document (see [Global settings](#global-settings)).

## Versioning and backward compatibility

`formatVersion` identifies the format. The current value is **`2`**: a query tile always has a `dataSets` array (also for a single query), a `resultExpression` that combines them, and nested `chartSettings`. The loader (`updateConfig`) always emits `formatVersion: 2` and upgrades older documents:

- Missing `useNewCalc` → `true`.
- Documents without `formatVersion: 2`: datasets come from `dataSets` when `advancedMode` is true; otherwise from a root `querySetting` as a single dataset `Query1` (only if it has a query id; a missing `querySetting` is first built from root `query`, `filter`, `aggregation`, `field`, `expression`).
- `resultExpression` for such documents comes from `advancedExpression` (only when `advancedMode`); if empty and datasets exist it becomes `ds0`.
- Old `groupId` (≠ "---") → `groupSettings` with `showHeader: false`, header style `#FFFFFF` on `#000000`; `groupId` set to `null`.
- Flat chart fields (`chartType`, `chartField`, `chartShowEmptyValues`, `chartColors`, `chartInterval`, `chartIntervalCnt`, `chartFilter`, `chartExcludedCategories`, `chartShowDataLabels`) → `chartSettings.{type, field, showEmptyValues, colors, interval, intervalCount, filter, excludedCategories, showDataLabels}`. Nested values win per field.
- `matrixSettings`, `planSettings` and `planSettings.progressSettings` are shallow-merged over the defaults; unspecified keys get default values.
- `querySetting`, `advancedMode`, `advancedExpression` and the flat chart fields are removed from the in-memory settings.

**Save:** `QueryTileConfig.tsx` saves `serializeSettings(toLegacyCompatibleSettings(settings))`. The saved JSON therefore contains all v2 fields **plus** derived compatibility fields for older runtimes: `querySetting` (first dataset), `advancedMode` (`true` if more than one dataset or `resultExpression` is not exactly `ds0`), `advancedExpression` (`dsN` replaced by dataset names), the flat `chart*` mirrors and `chartColors`. Datasets whose name is not a valid identifier or is duplicated are renamed `Query<n>` in that projection only. The React loader uses the v2 fields. Live configuration-change notifications use plain `serializeSettings` without the projection.

### Editing saved settings through REST

- **Legacy single-query tile.** Update the root `querySetting.query` and the corresponding `dataSets[].querySetting.query` if present. The bundled count-tile template populates both.
- **v2 tile.** Edit the selected entry in `dataSets`. When changing the first dataset's query, also update the existing root `querySetting.query` mirror if present. Treat derived fields as projections of the v2 settings. If a change requires regenerating compatibility fields such as `advancedExpression`, use the widget configuration UI to save the change.

Preserve the saved format and unrelated fields for targeted edits.

## Key capabilities

- Aggregate Azure DevOps work-item queries using counts, sums and other aggregations, on fields or expressions, with filters for all, top-level, or child work items.
- Expression follow javascript syntax with support for macros and functions defined in QueryTilePro-macros.md
- Combine multiple query datasets with result expressions, per-work-item expressions, macros, and global functions.
- Present results as combinations of text or value tiles, charts, Plan & Progress views, or matrices.
- Chart types supported (Pie, Pie (%), Bar, Column, StackedBar, StackedColumn, ClusteredBar, ClusteredColumn, Line, Scatter)
- Customize tile appearance with colors, conditional formatting
- Share settings queries and expressions as globaly defined Stylesets, DataSources and functions) 
- Track trends against fixed values or other datasets, and organize tiles with global groups.

## Top-level fields (`IWidgetCustomSettings`)

| Field | Type | Default | Notes |
|---|---|---|---|
| `formatVersion` | number | `2` | See above |
| `name` | string | `"Please configure"` | Overwritten by the widget name on load |
| `categoryTitle` | string | `""` | Caption of the tile |
| `backgroundColor` | string | `"green"` | CSS color name or hex |
| `foregroundColor` | string | `"white"` | CSS color name or hex |
| `fontSize` | string | `""` | CSS size, e.g. `"14px"`; empty = automatic |
| `resultFormat` | string | `""` | Format applied to the tile value |
| `resultExpression` | string | `"ds0"` | Combines dataset results (see [Expressions](#expressions-and-macros)). Normalized to `""` when there are no datasets, and to `ds0` when datasets exist but it is blank |
| `styleSet` | string? | – | Id of a global style set (`IGlobalSettings.styleSets[].id`) |
| `formatRules` | `IFormatRule[]` | `[]` | Conditional background color |
| `dataSets` | `IDataSet[]` | one dataset `Query1` | See below |
| `groupSettings` | `IGroupSettings`? | – | Grouping by a global group |
| `displayType` | string | `"Text tile"` | See [Display modes](#display-modes) |
| `chartSettings` | `IChartOption` | see below | Chart options |
| `trendType` | string | `"---"` | `"---"` (none), `"Fixed value"`, `"Dataset value"` |
| `trendSource` | string? | – | Dataset used when `trendType` is `"Dataset value"` |
| `trendFixedValue` | number? | – | Baseline when `trendType` is `"Fixed value"` |
| `planSettings` | `IPlanProgressSettings` | see below | Plan & Progress modes |
| `matrixSettings` | `IMatrixSettings` | see below | Matrix mode |
| `useNewCalc` | boolean | `true` | Calculation-engine switch; defaulted to `true` when missing |

### `IFormatRule` (`formatRules`)

| Field | Type | Notes |
|---|---|---|
| `color` | string | Background color applied when the rule matches |
| `source` | string | `"Expression"` → `value` is a boolean expression. Any other value (the value-based rules) compares the tile's raw result using `condition` |
| `condition` | string | `==`, `!=`, `>`, `<`, `>=`, `<=`, `Contains`; unknown operators never match. Ignored for `"Expression"` |
| `value` | string | Compare value, or the boolean expression when `source` is `"Expression"`. Style-set properties are substituted in it |

Rules are evaluated in order; the **last matching rule wins**. `>`/`<`/`>=`/`<=` compare as numbers or dates.

### `IDataSet` (`dataSets`)

| Field | Type | Notes |
|---|---|---|
| `name` | string | Default `Query1`, `Query2`, … Used for series/colors in series charts |
| `querySetting` | `IQuerySettings` | See below |
| `value` | string? | Optional |
| `expanded` | boolean? | UI state only |

### `IQuerySettings`

| Field | Type | Default | Allowed / notes |
|---|---|---|---|
| `query` | `{ id, name, path, globalDataSource? }` | `{ id:"", name:"", path:"" }` | `id` is an Azure DevOps query id, or a global data-source id when `globalDataSource: true` |
| `filter` | string | `"All"` | `"All"`, `"TopLevel"`, `"Children"` (tree queries) |
| `aggregation` | string | `"Count"` | `"Count"`, `"Lead time"`, `"Cycle time"`, `"Sum"`, `"Average"`, `"Min"`, `"Max"` |
| `field` | string? | `""` | Field reference name for field-based aggregations; may be the marker `"<<Expression>>"` |
| `expression` | string? | `""` | Per-work-item expression used with the `"<<Expression>>"` marker |
| `operationParameter` | any? | – | Extra aggregation parameter |
| `avgCntExpr` | string? | – | Count expression for Average |
| `id`, `__etag` | string? | – | Document metadata; ignore |

### Display modes

`displayType` ∈ `"Text tile"`, `"Tile"`, `"Tile (left) & Chart"`, `"Tile (top) & Chart"`, `"Chart"`, `"Tile (left) Plan & Progress"`, `"Plan & Progress"`, `"Matrix"`.

### `chartSettings` (`IChartOption`)

| Field | Type | Default | Notes |
|---|---|---|---|
| `type` | string | `"Pie"` | `Pie`, `Pie (%)`, `Column`, `Bar`, `Line`, `Scatter`, `StackedBar`, `StackedColumn`, `ClusteredBar`, `ClusteredColumn`. Stacked, clustered and `Line` charts use datasets as series |
| `field` | string | – | Field reference name used for categories |
| `showEmptyValues` | boolean | `false` | |
| `colors` | `Record<string,string>` | `{}` | Category (or dataset name for series charts) → color |
| `interval` | string | `"Day"` | Date fields: `Day`, `Week`, `2 Weeks`, `Month`, `Quarter`, `Year` |
| `intervalCount` | number | `1` | |
| `filter` | string | `""` | Inclusion list (migrated legacy value); used only when `excludedCategories` is absent |
| `excludedCategories` | string[] | – | Exact labels to exclude; `[]` = none |
| `showDataLabels` | boolean | – | When absent, labels are shown only for `Pie` and `Pie (%)` |

Changing the chart field, selected queries, query filter, or interval resets `excludedCategories` to `[]` and `filter` to `""`.

### `planSettings` (`IPlanProgressSettings`)

Defaults: `planType: "Tree"`, `levelsToRender: 2`, `showChildScheduleWarning: false`, `showWorkItemNumbers: true`, `barsRenderProgress: true`, `markers: []`, `timeLineFormat` `#000000` on `#ffffff`, `workItemFormat` `#ffffff` on `#0078d4`, `barsFormat` `#ffffff` on `#107c41`, `progressSettings: { progressType: "Count", completedExpression: "", remaingExpression: "" }` (`remaingExpression` is the actual spelling).

- `planType`: `"Tree"` or `"Verticaly grouped tree"` (actual spelling).
- `progressSettings.progressType`: `"Count"`, `"Remaining & Completed"`, `"Expression"`.
- `markers[]`: `{ title, markerDate, style }`.
- `IFormat`: `{ foregroundColor?, backgroundColor?, backgroundUseWiColorType?, thirdColor? }`; `backgroundUseWiColorType` is `"useWorkItemColorFill"`, `"useWorkItemColorCard"` (left border), or empty.

### `matrixSettings` (`IMatrixSettings`)

Defaults: `positioning: "byCell"`, `matrixSizeX: 3`, `matrixSizeY: 3`, `xPositionExpression: ""`, `yPositionExpression: ""`, `titleX: ""`, `titleY: ""`, `colorScale: ["#e1dfdd", "#107c41", "#d13438"]`, `poinStyle` (actual spelling) `{ foregroundColor: "#ffffff", backgroundColor: "#0078d4", backgroundUseWiColorType: "" }`. `positioning` ∈ `"byAxels"` | `"byCell"`.

### `groupSettings` (`IGroupSettings`)

`{ groupId?, showHeader?, headerTitle?, headerStyle?: IFormat }`. `groupId` references `IGlobalSettings.groups[].id`.

## Expressions and macros

- `resultExpression` combines dataset results; datasets are bound by position as `ds0`, `ds1`, … (e.g. `ds0 / ds1 * 100`). A single-query tile uses `ds0`.
- Dataset expressions run per work item. Field macros are expanded before evaluation. `@row` (current work item) and `@parent` (hierarchy parent, `null` when not available) expose `{ id, fields }`. Each dataset resolves parents within its own query.
- Tile format rules use the tile result context. Use `@Value` for the raw result. Keep work-item fields and `@row` in row-level expressions. A tile format rule containing `@team` triggers team-macro loading. See [macro contexts](QueryTilePro-macros.md#expression-locations) for the available values and the matrix and plan cases that still need verification.
- Global functions (`IGlobalSettings.functions`) are callable from expressions.

## Licensing

Paid vs free use is determined in code, not stored in the settings. Existing paid chart types remain paid (the data-labels option adds no requirement). A complete list of paid options is not enumerated here.

## Global settings

Separate extension-data document `settings` (id `42`, `IGlobalSettings`): `styleSets`, `groups`, `functions`, `dataSourceWIQL`, `widgetTemplates`, `previewInfo`, `businessHoursSettings`, `queryResultDisplayFormats`. Referenced from tile settings by id (`styleSet`, `groupSettings.groupId`, `query.id` with `globalDataSource`).

## Example (v2, as loaded)

This illustrates combining two datasets. For a percentage of one population that can be expressed per work item, prefer the single-query Average pattern in [Add a percentage tile](../SKILL.md#add-a-percentage-tile).

```json
{
  "formatVersion": 2,
  "name": "Open bugs ratio",
  "categoryTitle": "Bugs",
  "backgroundColor": "#0078d4",
  "foregroundColor": "white",
  "fontSize": "",
  "resultFormat": "",
  "resultExpression": "ds0 / ds1 * 100",
  "useNewCalc": true,
  "displayType": "Tile (left) & Chart",
  "formatRules": [
    { "color": "red", "source": "Value", "condition": ">", "value": "50" }
  ],
  "dataSets": [
    {
      "name": "Query1",
      "querySetting": {
        "query": { "id": "00000000-0000-0000-0000-000000000001", "name": "Open bugs", "path": "Shared Queries/Bugs" },
        "filter": "All",
        "aggregation": "Count",
        "field": "",
        "expression": ""
      }
    },
    {
      "name": "Query2",
      "querySetting": {
        "query": { "id": "00000000-0000-0000-0000-000000000002", "name": "All bugs", "path": "Shared Queries/Bugs" },
        "filter": "All",
        "aggregation": "Count",
        "field": "",
        "expression": ""
      }
    }
  ],
  "chartSettings": {
    "type": "Pie",
    "field": "System.State",
    "showEmptyValues": false,
    "colors": { "Active": "#d13438" },
    "interval": "Day",
    "intervalCount": 1,
    "filter": "",
    "excludedCategories": []
  },
  "trendType": "---"
}
```

The persisted document additionally carries the derived compatibility fields described under [Save](#versioning-and-backward-compatibility).

## Uncertain / to verify

- Exact `IFormatRule.source` strings offered by the config UI besides `"Expression"` (code treats every other value as a value comparison; the UI appears to use `"Value"`).
- The authoritative list of paid options.
- Exact field-macro syntax accepted in row expressions.
- `ISettings.chartTimeInterval` lists only Day/Week/2 Weeks/Month, but the chart code and config UI also support Quarter and Year.
