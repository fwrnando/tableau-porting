# Transplanting views into another workbook

Use when dashboards from a legacy workbook must live inside a *different*, already
modern workbook (its datasource, shared filters and dashboards stay as they are), rather
than swapping the model under the legacy workbook. The swap recipes in
[transform-recipes.md](transform-recipes.md) still apply to field mapping; this file
covers what is different when the target is someone else's workbook.

## Decide the unit and the anchor before mapping fields

- **Unit = dashboards.** Port a dashboard with every worksheet it hosts; skip scratch
  sheets that no dashboard shows unless asked. Count both before starting.
- **Prefer the target's existing building blocks** (its calendar, latest-date LODs,
  brand display field) inside new formulas, but give every *displayed* measure its own
  field when the target already shows a same-named field differently. Measure Names
  aliases are datasource-global (below).
- **Anchor row-level week logic on a parameter**, not a FIXED field, when any sheet
  filters on that logic in context: the FIXED is re-evaluated inside the context and
  shifts (failure mode 23). A dynamic parameter refreshed from the FIXED field on open
  keeps the data-driven default.
- **Time anchors are a semantic decision.** A legacy data-driven "current week" (latest
  week with sales) and a target parameter-driven "reporting week" differ on the day the
  week turns over. Keep one per dashboard family and say which in the notes.

## Write native definitions as a catalog, map legacy ids onto them

Keep native calcs in a data file (name, formula, type, folder, the legacy ids they
replace). The transform maps every legacy reference onto them and fails on anything
unmapped. Rules that paid off:

- Resolve references against the **known legacy names**, not by parsing derivation
  syntax: `pcto:cum:usr:X:qk`, `usr:X:vtnone:qk`, names containing `:` and lowercase
  physical names all defeat a regex. `twblib.split_reference(inner, known_names)`.
- Do the same on the native side when rebuilding dependencies: `none:retailer:nk` is
  `retailer`, not a stack of tokens.
- Enforce altitude: a legacy `sum:` instance may only map to a row-level native field,
  `usr:` only to an aggregate or table calc. Raise instead of rewriting the prefix.
- Carry default number formats and table-calc ordering from the legacy field when the
  catalog does not set them.
- Prune catalog fields nothing reaches (sheets, sets, parameter default fields) so
  retired helpers do not linger in the data pane.

## Follow the native field's altitude and type, not the legacy spelling

A legacy aggregate calc (`usr:L4 Avg:qk` = `SUM([L4]) / 4`) often maps onto a row-level
target measure (`IF weeks_ago <= 3 THEN [units] / 4 END`), and a legacy row-level LOD onto
a target aggregate. Do not add a clone to keep the prefix. Derive each instance from the
target field: `none:` + suffix by type (`nk`/`ok`/`qk`) for dimensions, `usr:` for
aggregates, `sum:` (or the legacy row aggregate) for row-level measures, and generate the
`<column-instance>` to match. Decide altitude from the formula (an aggregate function
outside `{ }`, or a reference to an aggregate field) and assert it against the catalog.
When two legacy fields now share one target field, de-duplicate Measure Names members,
sort buckets and highlight lists.

Legacy fan-out guards (`{ INCLUDE key... : AVG(x) }` around every measure of a joined
extract) have no native counterpart and need none: map the guarded field to the plain
target measure.

## Reuse the target's own sheets and controls

If the target already has the sheet a legacy dashboard hosts (a header with the reporting
week and forecast version), point the ported zone at it instead of porting a twin: map the
legacy sheet name to the target's in the rename step and do not copy the worksheet.
Retire sheets and parameter controls whose whole job the target makes moot (a forecast
version picker when the target has one forecast): remove the zones by id from the main and
device layouts, the window viewpoints and cards, then any layout container left empty.

## Saved member lists become "all values"

A legacy quick filter saved with hundreds of ticked members is an inclusive list: on the
new model it silently hides every member added since, and every member the legacy data
never had. For plain dimension quick filters, replace the list with the app's all-values
shape (`<groupfilter function='level-members' ... ui-enumeration='all'>`); keep genuine
single selections (a default project, a status) and translate their literals.

## Adding a related table to the target's model

Copy the shape the target already uses for a sibling table related on the same key:

- live `<relation type='collection'>`: one `<relation type='table'>`; extract collection:
  one relation named by the new object id (`<table>_<32 hex>`);
- both `<cols>` maps, one `<map>` per column, kept in the app's key order. A column whose
  name already exists gets the ` (table)` suffix in its local name;
- both `<metadata-records>` lists, copied from a sibling record of the same type. The
  extract copy also carries `ordinal` (continuing across tables), `family`, `approx-count`
  and, for strings, the collation element;
- `<object-graph>`: an `<object>` with live and extract properties, and a
  `<relationship>` with the two end points;
- a `[__tableau_internal_object_id__].[<object id>]` column, and captioned `<column>`
  elements if the target captions its physical fields.

Add the table to the packaged extract as well, or the workbook opens without data for
it: with the Hyper API, create `"Extract"."<object id>"` with the siblings' column types,
nullability and collation and insert the rows. Then prove it in Desktop: the log must
show worksheet queries joining the new table and returning rows
([validation.md](validation.md)). A refresh replaces the hand-loaded rows, so the live
connection's account needs read access to the new table before publishing.

What the relationship does to queries (observed in generated SQL):

- a measure of the fact table with dimensions or filters from the related table: the
  fact rows are restricted with `EXISTS (...)` on the key. No fan-out, whatever the
  related table's grain;
- a row-level calc that reads both tables: fact INNER JOIN related, one fact row per
  matching related row. It is exact only while the related rows that pass the filters
  are unique per key for the tested value; say so in the notes and count the exceptions;
- a context filter on the related table breaks the second case (failure mode 27).

## Collapse the blend — and expect rows the blend never showed

The secondary only contributed where the primary had rows at the active link fields
(the view's linked dimensions plus `join-lod-include-overrides`). A native table built
as a FULL OUTER JOIN of actuals and forecast has forecast-only rows: future days of the
current week, products with a forecast and no sales. Consequences seen:

- by-day tables grew columns for days not yet reported → filter those sheets to rows
  with actuals (a per-sheet override of the week filter);
- a scorecard can gain a row with forecast but no actuals — usually more correct;
  mention it;
- the blend's forecast was implicitly limited to the primary's product scope; the
  native one is limited by the target's filters instead. Verify both sides' scope.

## Rebuild every dependency block

Delete **all** legacy `<datasource-dependencies>` in a ported sheet or dashboard,
including the Parameters copies (their `default-value-field` still names legacy
calcs), and regenerate from the native definitions:

- `<column>` copies of every field reached through formulas and table-calc ordering
  fields; parameter copies for every parameter reached;
- sets are not declared; their level field, its instance and their order-expression
  fields are;
- reuse rewritten legacy `<column-instance>` elements (they carry table-calc addressing
  and `visual-totals`); generate only plain `none:` dimension instances;
- children sorted by `@name`, Parameters block first, right after `<datasources>`.

## Join the target's shared filters

Workbook-wide filters live in `<shared-views>`; a sheet participates through `<slices>`
entries (listed first, in the target's order) plus dependency declarations. Survey them
first (`twb_survey.py` prints them). A ported sheet must not also keep a local filter on
the same field: remove the legacy local filter (e.g. Brand) and let the shared one apply.
Its dashboard filter zone then drives the shared filter. Tell the user that its scope is
now workbook-wide.

## Things that collide when two workbooks meet

| object | rule |
|---|---|
| sheet / dashboard / calc / parameter names | check against the target first; fail on collision |
| `filter-group` ids | renumber ported ones past the target's maximum, keeping legacy groupings |
| Measure Names aliases | datasource-global: add only keys absent from the target. Alias TEXT must also be unique (Tableau drops a duplicate): keep an explicit label table, use trailing spaces for repeated headers, fail on duplicates |
| package members (images) | add new ones; a same-named member must be byte-identical |
| manifest flags | add the flags the ported XML uses (e.g. `CascadingFilters` for `ui-domain="cascading"`) |

Window `simple-id` uuids must be preserved: dashboard navigation buttons address
windows by uuid (`tabdoc:goto-sheet window-id="{...}"`), not by name, so renaming sheets
does not break them but regenerating ids does.

## Removing a retired view

Drop the dashboard, its sheets and windows; then remove zones on the remaining
dashboards that point at it — navigation buttons targeting its window uuid, footnotes
explaining its measures — matching each zone's **own** `<button>` / `<formatted-text>`.
`zone.iter('button')` also matches every container holding such a button and removes
whole layout columns. Remove the same zone ids from device layouts and any layout
container left with no child zone. Mark the retired legacy fields as dropped so their
Measure Names members, sort buckets, style rules and legend cards are removed and
anything else fails loudly. Compare zone counts per dashboard before and after.

## Physical columns the target extract does not have yet

Let the application write a new warehouse column: deploy the warehouse change, refresh
the target's extract in Desktop, save, re-run the transform against it. Desktop writes
the two column maps and the live and extract `metadata-record`s, but **no `<column>`**
unless something overrides the field: detect readiness from metadata records, and copy a
sibling's `<column>` if the target captions its physical fields. Until then emit the
dependent calcs as typed placeholders (`FLOAT(NULL)`, formula kept as a comment) so the
workbook opens cleanly.

## Labels and names

- Relabel unwanted Null members (placeholder products with no attribute) with a
  display calc (`IFNULL([field], 'Uncategorized')`) swapped onto row and column
  shelves, sorts, `<subtotals>` (the Total row names the shelf field) and style rules
  only. Add the calc and its `none:` instance to each sheet's dependency block in name
  order, and apply it to every sheet that shows the field, not only the one in the
  screenshot: the same Null row can sit on dozens of sheets. Keep filters and slices
  on the source field so shared filter groups and dashboard quick filters keep matching; leave the warehouse alone unless asked.
- Dynamic parameters (`default-value-field` → a FIXED, single-valued calc) are a native
  way to keep date labels in dashboard text (`CW Ending: <[Parameters].[CW Ending]>`).
- Rename to the target's style with a literal map applied by `twblib.rename_sheets`
  after the port, and require every ported sheet to have an entry.

## Verify

Structural: `twb_validate.py` plus a port-specific check that every instance a sheet
uses is declared in its own dependency block, instance suffixes match field types, every
native formula resolves and no legacy ids remain. When legacy and native disagree on a total, re-run the native definition over the
legacy extract's own key set (its list of products). If that matches, the definitions are
equivalent and the gap is membership: quantify which keys left or joined and why, instead
of adjusting formulas. Semantics: emulate the legacy blend
(join at the active link fields) over copies of the legacy extracts and compare per
retailer/period with native SQL; explain every difference as scope, freshness, source
change or correction. Runtime: a clean Desktop open with zero query errors still showed
blank scorecards (failure mode 23); replay the logged SQL for at least one sheet per new
calc family and compare with the native SQL ([validation.md](validation.md)).
