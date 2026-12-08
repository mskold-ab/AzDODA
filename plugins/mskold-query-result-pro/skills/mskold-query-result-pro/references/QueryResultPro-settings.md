# Query Result PRO settings format

Persisted configuration of the **Query Result PRO** dashboard widget (`QueryResultPROWidget`).

Implementation references:

- `src/react/QueryResult/types.ts` (`QueryResultReactSettings`, `parseSettings`, `serializeSettings`)
- `src/react/Common/ISettings.ts` (`IQueryResultSettings`)
- `src/react/SETTINGS_REFERENCE.md` (formats, rollups, HTML fields, and widths)
- Legacy `src/AdvancedQueryTileWidget/scripts/isettings.ts` (`parseResultData`)

## Storage

Settings are stored as a JSON string in `customSettings.data`:

```json
{ "data": "{\"name\":\"Query Result React\"}" }
```

`serializeSettings` writes `JSON.stringify(settings)`. `parseSettings` handles empty or invalid JSON with defaults and normalizes fields individually.

## Versioning and backward compatibility

Query Result PRO has no `formatVersion`. The format is additive: `parseSettings` supplies defaults for optional fields, so settings from the legacy AMD widget and older React builds continue to load. Unknown root properties are dropped on load and the next save; unknown properties inside `columns` and `formatRules` entries are preserved because those arrays pass through without per-item validation.

| Field | Normalization on load |
|---|---|
| `name` | Trimmed; empty becomes the widget name |
| `tileIdentifierKey` | Kept if a non-empty string, otherwise undefined; set on the next configuration save |
| `query.*` | Strings are trimmed and default to `""`; `globalDataSource` is true only when `=== true` |
| `columns` | Array or `[]` |
| `outputSort` | Invalid entries removed |
| `treeExpandLevel` | Number ≥ 0, otherwise `1` |
| `showWorkItemIcons` | `?? true` |
| `fontSize` | `?? ""` |
| `maxItems` | `?? null` |
| `rowFilter` | Kept only when `expression` is non-empty |
| `formatRules` | Array or `[]` |
| `rowFormattingField` | `?? null` |
| `backgroundColor`, `foregroundColor` | Passed through; may be undefined. Legacy `parseResultData` defaulted empty values to `green` / `white`; React defaults do not set them. |

## Settings fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `name` | string | Widget name (`"Query Result React"`) | |
| `tileIdentifierKey` | string? | — | Stable ID (`tile-<10 hex>`) generated on first configuration save; keys browser-local column widths. Duplicated settings share widths. |
| `query` | `{ id, name, path, globalDataSource? }` | `{ id: "", name: "", path: "" }` | Azure DevOps query GUID, or global data-source ID when `globalDataSource: true`. Flat and tree queries are supported. |
| `rowFilter` | `{ expression: string }?` | — | Row filter expression; see [Expressions and macros](#expressions-and-macros). |
| `columns` | `ColumnItem[]` | `[]` | Empty means all query result columns are shown. |
| `outputSort` | `QueryResultSortRule[]` | `[]` | Ordered sort rules. |
| `treeExpandLevel` | number | `1` | Initial expanded tree depth; configuration UI offers 0–5. |
| `showWorkItemIcons` | boolean | `true` | |
| `fontSize` | string | `""` | For example `"13px"`; empty means automatic. |
| `backgroundColor` | string? | See notes above | CSS color name or hex. |
| `foregroundColor` | string? | See notes above | |
| `maxItems` | number \| null | `null` | Row display limit; `null` or ≤0 means no limit. `QueryResultWidget.tsx` currently passes a fixed `20000` to the grid; which value takes precedence needs verification. |
| `formatRules` | `FormatRule[]` | `[]` | Row conditional formatting. |
| `rowFormattingField` | string \| null | `null` | Field reference compared by `source: "Value"` rules. |

Legacy `IQueryResultSettings` also has `categoryTitle` (default `""`). The React type does not model it, so it is dropped on load.

## Column items

`ColumnItem` is discriminated by `type`. Common optional fields are `width` (pixels), `formatRules` (per-column `FormatRule[]`), and `label` (header). `id` is a generated string (`col-<10 hex>`).

| `type` | Extra fields | Notes |
|---|---|---|
| `Field` | `fieldRef` (reference name), `fieldType?` (ADO `FieldType` enum; Html = 4), `expandRowHeight?` (HTML only, default false), `aggregation` (`none`, `sum`, `average`, `count`, `min`, `max`), `displayFormat?` | |
| `Expression` | `expression`, `aggregation`, `displayFormat?` | Example: `"[System.RemainingWork]"`. Requires the existing license. |
| `Parent` | — | Parent work item. Paid. |
| `Rollup` | `title`, `fieldRef`, `includeSelf?`, `displayFormat?` | Sums descendants; `includeSelf: true` adds the row's own value. Requires the existing license. |
| `Progress` | `progressType` (`"WorkItemCnt"` \| `"FieldSum"`), `progressFieldRef?`, `progressVisualization` (`"Completed"` \| `"StackedState"`), `progressStates` (string) | Paid. |

## Display formats

`displayFormat` is available on `Field`, `Expression`, and `Rollup` columns:

```json
{ "source": "preset", "kind": "number", "pattern": "n2" }
```

```json
{ "source": "global", "formatId": "<id of a global display format>" }
```

Preset number patterns: `f0`, `n0`, `n1`, `n2`, `f2`, `p0`, `p1`, `p2`. Preset date patterns: `date`, `datetime`, `short-date`, and ISO (`yyyy-MM-dd`). `kind` is `"number"` or `"date"`.

Global formats live in the global settings document (ID `42`) under `queryResultDisplayFormats`; each has `{ id, name, kind, pattern }`. Selecting a global format is paid. Display formatting does not affect sorting or calculations, which use raw values. See `src/react/SETTINGS_REFERENCE.md` for details.

## Sort rules

```ts
{
  key:
    | { type: "Field", fieldRef }
    | { type: "Expression", columnId }
    | { type: "Rollup", columnId }
    | { type: "Progress", columnId, metric: "completedPercent" },
  direction: "asc" | "desc"
}
```

Entries with an invalid direction, missing key, or empty `fieldRef` / `columnId` are removed on load.

## Format rules

| Field | Type | Notes |
|---|---|---|
| `color` | string | CSS color |
| `source` | string | `"Value"` or `"Expression"` |
| `condition` | string | `==`, `<`, `>`, `<=`, `>=`, `!=`, `Contains`; ignored for `Expression` |
| `value` | string | Compare value; ignored for `Expression` |

`"Value"` rules compare `rowFormattingField` at row level or the column value for per-column rules. `"Expression"` rules color by the expression result.

## Expressions and macros

Expressions are used by `Expression` columns, `rowFilter`, and format rules with `source: "Expression"`.

- Field values use field macros such as `[System.RemainingWork]`, expanded by `expressionEvaluator` before `EvaluateExpr`. Verify exact accepted syntax in `QueryResult/src/lib/expressionEvaluator`.
- `@row` is the current work item `{ id, fields }`; `@parent` is the hierarchy parent or `null`. Use optional chaining, for example `@parent?.fields["System.Title"] ?? ""`.
- Global custom functions are read from `functions` in global settings.

## Browser-local data

Column widths and query title are stored outside the saved JSON:

```text
localStorage["QTP-QR-" + tileIdentifierKey] = {
  QueryTitle,
  columnWidths: { [columnId]: px }
}
```

This data is written when columns are resized and applied over configured widths.

## Example

```json
{
  "name": "Sprint backlog",
  "tileIdentifierKey": "tile-1a2b3c4d5e",
  "query": {
    "id": "00000000-0000-0000-0000-000000000001",
    "name": "Active User Stories",
    "path": "Shared Queries/Reports",
    "globalDataSource": false
  },
  "rowFilter": { "expression": "@row.fields[\"System.State\"] != \"Removed\"" },
  "columns": [
    { "type": "Field", "id": "col-abc123def0", "fieldRef": "System.Title", "aggregation": "none", "label": "Title", "width": 320 },
    {
      "type": "Field",
      "id": "col-0011223344",
      "fieldRef": "Microsoft.VSTS.Scheduling.StoryPoints",
      "aggregation": "sum",
      "label": "SP",
      "displayFormat": { "source": "preset", "kind": "number", "pattern": "n1" }
    },
    { "type": "Expression", "id": "col-xyz789pqr0", "expression": "[System.RemainingWork]", "aggregation": "sum", "label": "Remaining" },
    { "type": "Rollup", "id": "col-5566778899", "title": "Remaining (children)", "fieldRef": "Microsoft.VSTS.Scheduling.RemainingWork", "label": "Rollup", "includeSelf": false },
    { "type": "Progress", "id": "col-aabbccddee", "progressType": "WorkItemCnt", "progressVisualization": "StackedState", "progressStates": "New,Active,Closed", "label": "Progress" }
  ],
  "outputSort": [
    { "key": { "type": "Field", "fieldRef": "System.Title" }, "direction": "asc" }
  ],
  "treeExpandLevel": 2,
  "showWorkItemIcons": true,
  "fontSize": "13px",
  "backgroundColor": "white",
  "foregroundColor": "#333333",
  "maxItems": null,
  "formatRules": [
    { "color": "#ff6b6b", "source": "Value", "condition": "==", "value": "Blocked" }
  ],
  "rowFormattingField": "System.State"
}
```

## Details to verify

- Effective colors when `backgroundColor` / `foregroundColor` are absent.
- Precedence of `maxItems` versus the hard-coded `20000` in `QueryResultWidget.tsx`.
- Exact field-macro syntax and the authoritative list of paid column types; licensing is decided in code, not stored.
- Format of `progressStates` (assumed comma-separated state list).
