# Query Tile PRO – supported macros

Macros are `@`-prefixed tokens in expressions. They are textually replaced (case-insensitively) by JavaScript literals, and the result is then evaluated as a JavaScript expression (`EvaluateExpr`). Strings become quoted literals, numbers/booleans stay as is, objects are JSON.

Based on the React implementation: `src/react/Common/macros.ts`, `Common/TinyTeamHelper.ts`, `QueryTile/tile/QueryTileWidget.tsx` (`applyMacros`), `QueryTile/tile/lib/tileFormatting.ts`, `QueryTile/tile/lib/dataCalculator.ts`, `Common/controls/ExpressionField/ExpressionField.utils.ts`, and the shared evaluator `src/Common/QueryCalc.ts` (`EvaluateExpr`, `replaceMacros`) that the React code calls.

## Expression locations

| # | Location | Settings field | Row context (`@row`, `@parent`, field macros) |
|---|---|---|---|
| A | Per-work-item expression of a dataset | `dataSets[].querySetting.expression` (when `field` is `"<<Expression>>"`) | Yes |
| B | Result expression | `resultExpression` | No work item (dataset variables only) |
| C | Result format expression | `resultFormat` when it starts with `=` | No |
| D | Format rule expression | `formatRules[].value` when `source` is `"Expression"` | No |
| E | Style-set format rule expression | `styleSets[].formattingRules[]` (global) | No |
| F | Matrix axis expressions | `matrixSettings.xPositionExpression` / `yPositionExpression` | Yes (row-level) |
| G | Plan progress expressions | `planSettings.progressSettings.completedExpression` / `remaingExpression` | Yes (row-level) |

Use tile-level values such as `@Value` in format rules. Keep work-item macros in row-level expressions. Matrix and plan expressions work at row level, but their exact macro support still needs verification.

## Macro reference

### Field macros – `@<fieldReferenceName>`

- **Syntax:** `@System.State`, `@Microsoft.VSTS.Scheduling.RemainingWork` (reference name, case-insensitive; longest names are replaced first so overlapping names work).
- **Where:** dataset row expressions (A). For matrix and plan expressions (F, G), verify support for the specific macro before relying on it.
- **Returns:** the field value as a literal: string (quoted once – already-quoted `'@Field'` is kept), number, boolean, `null` for missing/empty fields, date strings are converted to a date, objects (e.g. identities) become a `const` named after the last path segment. Fields of the query columns that are missing on the row evaluate to `null`.
- **Example:** `@Microsoft.VSTS.Scheduling.RemainingWork / @Microsoft.VSTS.Scheduling.OriginalEstimate`; `@System.State == "Active" ? 1 : 0`.

### `@row`

- **Syntax:** `@row` (case-insensitive).
- **Where:** row-level expressions only; unavailable when no current work item exists.
- **Returns:** current work item object `{ id: number, fields: Record<string, unknown> }`.
- **Example:** `@row.fields["System.Title"].length`, `@row.id`.

### `@parent`

- **Syntax:** `@parent`.
- **Where:** row-level expressions (needs hierarchy information from the dataset's own query).
- **Returns:** the hierarchy parent `{ id, fields }`, or `null` when the parent is not in the query results or no hierarchy link identifies it. Only fields loaded for that item are present. Guard with `?.` / `??`; unguarded access on `null` is an evaluation error.
- **Example:** `@parent?.fields["System.Title"] ?? ""`, `@parent ? @parent.id : null`.

### `@today`

- **Syntax (shared evaluator):** `@today()` optionally followed by a day offset: `@today()`, `@today() - 7`, `@today()+30`. The expression-field helper also replaces the bare form `@today`.
- **Where:** row-level and general expressions; also dataset/group filter values.
- **Returns:** a `Date` at local midnight in the shared evaluator.
- **Example:** `@today() - 7`, `@System.CreatedDate > @today() - 30`.

### `@project`

- **Syntax:** `@Project` (not followed by `.`).
- **Where:** locations B, C, D (via `replaceExpressionMacros`) and A (when the dataset expression is a `<<Expression>>`). Always available. Also expected in global data-source WIQL (the settings page warns if a WIQL lacks `@Project`).
- **Returns:** current project name as a quoted string.
- **Example:** `@Project + "/" + @team.defaultNode`.

### `@team.*` (current team macros)

Loaded only when the settings contain `@team` in `resultExpression`, a `<<Expression>>` dataset expression, an `=` result format, or an Expression format rule. Resolved for the team of the current web context; if there is no team, no team macros are defined.

| Macro | Returns |
|---|---|
| `@team.defaultNode` | Team default area path (string) or `null` |
| `@team.members` | Array of team member uniqueNames/identities (empty array if none) |
| `@team.currentIteration.startDate` | Start date of the team's current iteration or `null` |
| `@team.currentIteration.finishDate` | Finish date or `null` |
| `@team.currentIteration.path` | Iteration path or `null` |
| `@team.currentIteration.capacity` | Total sprint capacity (number) or `null` |
| `@team.currentIteration.remainingCapacity` | Remaining capacity (number) or `null` |
| `@team.currentIteration.memberCapacity` | Object `{ [uniqueName]: capacity }` or `null` |
| `@team.currentIteration.memberRemainingCapacity` | Object `{ [uniqueName]: remaining }` or `null` |

- **Where:** B, C, D, and A (`<<Expression>>` datasets).
- **Example:** `@team.currentIteration.remainingCapacity - ds0`.

### Dataset results – `ds0`, `ds1`, … (no `@`)

- **Where:** `resultExpression` (B) only.
- **Returns:** the aggregated result of the n-th dataset (number, or the aggregation's value). Not `@` macros but bound as variables.
- **Example:** `ds0 / ds1 * 100`.

### `@total`

- **Syntax:** `@total`.
- **Where:** `resultFormat` expressions (C) and the result expression (B; detected in `tileModel.ts`), when a total value is available (group/total context).
- **Returns:** the "total" value for the tile (number).
- **Example:** `=@value / @total * 100;0.0`.

### `@value`

- **Syntax:** `@Value` (case-insensitive).
- **Where:** result format expressions (C, `=` formats), and format-rule expressions (D/E).
- **Returns:** the tile's raw result value (literal). In the `=expr;format` form, the part before `;` is the expression and the part after is the number format.
- **Example:** `=@value * 100;0.0`; rule expression `@Value > 10 && @Value < 20`.

### `@Subtitle`, `@title`

- **Where:** format-rule expressions (D/E).
- **Returns:** `@Subtitle` → the tile's subtitle/category text (string); `@title` → `settings.name` (string).
- **Example:** `@Subtitle == "Bugs"`.

### Dataset-name macros – `@<datasetName>`

- **Where:** format-rule expressions (D/E).
- **Returns:** the cached result of that dataset (`dataSets[].value`, string).
- **Example:** `@Query1 > @Query2`.

### Style-set properties – `@<propertyName>`

- **Where:** global style-set formatting rules (E).
- **Returns:** the `value` of the style-set property with that name (string substitution before evaluation).
- **Example:** property `limit=50`; rule value `@limit`.

## Function helpers available alongside macros

Not macros, but available in expressions: `DateDiff(start, end, fallback?)` (ms), `FormatTimeSpan(ms)`, `BusinessHours(start, end, fallback?)`, and global custom functions via `custFunc.<name>(…)`.

## Uncertain / to verify

- Which row-level locations (F matrix axes, G plan progress) apply `@team`/`@project` and the date macros; the loader (`applyMacros`) only expands macros in B, C, D and `<<Expression>>` datasets.
- `@startOfDay`, `@startOfWeek`, `@startOfMonth`, and `@startOfYear` were found in the Query Result PRO evaluator. Support in Query Tile PRO is unverified.
- Verify whether the bare `@today` form behaves the same as `@today()` in the specific Query Tile expression editor.
- When `@total` is populated, and exact syntax of `=expr;format` result formats.
- Exact shape of `@team.members` elements.
- `@Value`/`@Subtitle`/`@title`/`@<dataset>` and style-set properties are applied only in format-rule evaluation; `@Value` also appears in `=` result formats (as `@value`).
- Field-macro quoting nuances (already-quoted `'@Field'` and date parsing) come from the shared evaluator in `src/Common/QueryCalc.ts`, which sits outside `src/react`.
