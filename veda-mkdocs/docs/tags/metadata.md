# Metadata tags

A model holds thousands of numbers. A year later, somebody asks: *where
does this efficiency come from, and who entered it?* Metadata is the
answer, written next to the number itself: the source, the author, the
date, a web link, a remark.

Metadata is **information about a value**. It never changes a value, and
it has no effect on the model run.

You write metadata in the Excel files of the model, in one of two ways:

- a **metadata tag**, for many values at once: a cell that begins with
  `~MD-`;
- a **cell note**, for one single value: an Excel note that contains
  `~md:`.

When you synchronize the model, Veda attaches the text to the values. You
can then read it inside Veda, beside the numbers.

!!! tip "New to Veda?"

    This page assumes that you know what a tag such as `~FI_T` is and how
    its table is laid out. If not, read
    [How a table is read](reading-tables.md) first.

## Your first metadata in four steps

**Step 1 – Say which fields you want to record.** In `SysSettings`, on
any sheet, add this table:

| ~MD_Dimensions |
| --- |
| **dimension** |
| source |
| author |
| date |
| version |
| url |

Each row is one **field** of your metadata (Veda calls it a *dimension* in
the tag name). You choose the names. You do this once for the whole model.

**Step 2 – Write one tag.** Open a workbook, for example a `VT_*` file.
In an empty cell that does not touch any table, write:

```
~MD-V_S: source: Energy survey 2024; author: Anna; First estimate, to be checked
```

This says: *all values on this sheet come from Energy survey 2024, were
entered by Anna, and are a first estimate*.

**Step 3 – Save the files and synchronize the model** in Veda.

**Step 4 – Look at the result.** Open [Browse](../browse.md), select data
that comes from that sheet, click a value, and then click **Metadata** on
the toolbar. The panel shows:

| Field | Details |
| --- | --- |
| author | Anna |
| comment | First estimate, to be checked |
| source | Energy survey 2024 |

The last part of the text had no field name, so it became the
**comment**. The comment is always available; you do not declare it.

That is the whole idea. The rest of this page explains how to aim a tag at
the right values, and what happens when several tags cover the same value.

## How to read a tag

```
~MD-V_S: source: Energy survey 2024; author: Anna; First estimate, to be checked
    │ │  └──────────────────────────────────┬──────────────────────────────────┘
    │ │                             the metadata text
    │ └─ where it applies: S = this worksheet
    └─── what it describes: V = values
```

**The letter after `~MD-` says what you describe:**

| Letter | Describes | Example of what you would write |
| --- | --- | --- |
| `V` | **Values**: the numbers in the tables | *This efficiency comes from a 2024 survey* |
| `T` | **Technologies**: the processes declared in `~FI_Process` | *This plant type includes carbon capture* |
| `C` | **Commodities**: the commodities declared in `~FI_Comm` | *Includes blended biofuel* |

**The letters after `_` say where it applies.** This is called the
*scope*:

| Scope | Covers | Where to put the tag |
| --- | --- | --- |
| `_W` | The whole **workbook** (all sheets) | Anywhere in the file |
| `_S` | One **worksheet** | Anywhere on that sheet |
| `_TC` | A whole **table** | In the same **column** as the table's tag cell |
| `_C` | One **column** of the sheet | In that column |
| `_TR` | A whole **table** | In the same **row** as the table's tag cell |
| `_R` | One **row** of the sheet | In that row |

Put the two together: `~MD-V_R` is metadata for the **values** in one
**row**; `~MD-T_S` is metadata for the **technologies** declared on one
**sheet**.

Capital and small letters make no difference: `~MD-V_R` and `~md-v_r` are
the same tag.

## Where to put the tag

For `_W` and `_S`, any free cell will do. For the other scopes the
**position of the tag is what selects the values**:

![Seven small pictures of a worksheet. Each shows where one kind of metadata is placed and which values it covers.](../images/metadata/md-tag-scopes.svg)

`_TR` and `_TC` do the same job: both cover **one whole table**. Normally
use `_TR`; use `_TC` when a second table has its tag cell in the same row,
because `_TR` would then cover both tables.

Three rules to remember:

1. **Leave an empty row or column between the metadata tag and every
   table.** If the tag touches a table, Veda sees one tag inside another
   and stops the sync with an error.
   The same is true for two metadata tags: they must not touch each other,
   not even diagonally. For example, do not put two `~MD-V_R` tags directly
   below one another; move the second one two columns to the right.
2. **`_R` and `_C` follow the Excel row or column across the whole
   sheet.** If two tables stand side by side, an `_R` tag covers the
   values of both.
3. **`_TR` and `_TC` line up with the tag cell**, not with the header or
   the data. If two tables have their tag cells in the same row, one
   `_TR` tag covers both.

### Example: one row

This example and the next ones use the sheet `Con_ELC` of
`VT_REG1_ELC_V12.xlsx` in the DemoS_012 model. Some rows and columns are
left out here.

The gas plant has its own data source. Put `~MD-V_R` in the same row,
with at least one empty column between the tag and the table:

| | B | I | J | L | … | AD |
| --- | --- | --- | --- | --- | --- | --- |
| **9** | **TechName** | **EFF** | **AFA** | **FIXOM** | | |
| **12** | ELCTECOA00 | 0.384 | 0.85 | 40 | | |
| **13** | ELCTEGAS00 | 0.4929 | 0.85 | 35 | | **~MD-V_R: source:<br>Plant operator data** |
| **15** | ELCNENUC00 | 0.33 | 0.9 | 38 | | |

All values in row 13 (0.4929, 0.85, 35, …) get the source *Plant operator
data*. The other rows get nothing.

### Example: one value

Only one number needs a remark. Use an Excel note on the cell itself:

1. Right-click cell `I13`, with the value 0.4929, and choose **New Note**.
2. Write in the note:

    ```
    ~md: source: Cell survey 2026; checked by hand
    ```

Only this value gets the metadata. Note the difference: a tag has a
letter and a scope (`~MD-V_R:`), a note has only `~md:`. More in
[Cell notes](#cell-notes).

## Which tag should I use?

| I want to say … | Use |
| --- | --- |
| This file was prepared by Anna, version 1.0 | `~MD-V_W` |
| Everything on this sheet comes from the national statistics | `~MD-V_S` |
| All numbers in this one table come from one technology database; other tables on the sheet have other sources | `~MD-V_TR`, in the same row as the `~FI_T` cell |
| All efficiencies in this column come from a survey | `~MD-V_C` |
| All data of this plant comes from its operator | `~MD-V_R` |
| This one number was corrected by hand | Cell note with `~md:` |
| This technology includes carbon capture | `~MD-T_R` |
| This commodity includes blended biofuel | `~MD-C_R` |

**A good way to start:** one `_W` tag in each workbook with author and
version, one `_S` tag on each data sheet with the source, and a row tag or
a note only where something is different.

## How to write the text

The text is the same in every tag and every note: pieces separated by
semicolons.

```
name: value; name: value; free text
```

| You write | You get |
| --- | --- |
| `source: Energy survey 2024` | source = *Energy survey 2024* |
| `Source: Energy survey 2024` | The same. Field names are not case-sensitive. |
| `url: https://example.org/data` | url = the full address. Only the first `:` separates name and value. |
| `checked by hand` | comment = *checked by hand* |
| `first estimate; to be checked` | comment = *first estimate; to be checked* |
| `source: A; source: B` | source = *B*. The last one wins. |
| `author:` | Nothing. A name without a value is ignored. |
| `reviewer: QA team`, with `reviewer` not in `~MD_Dimensions` | The text is not lost. It goes into the comment as *;reviewer:QA team*. |

!!! warning "A colon in a remark"

    Veda reads the words before the first `:` as a field name. The remark
    `Note: see annex` therefore appears in the comment as
    *;note:see annex*. Write `see annex`, or `comment: Note: see annex`.

Long text can continue in the cells directly below the tag, one piece in
each cell. Keep the cells on both sides empty.

| ~MD-V_S: source: Energy survey 2024 |
| --- |
| author: Anna |
| First estimate, to be checked |

## When several tags cover the same value

This is normal, and useful. Write the general information once, at a high
level, and add only the exceptions lower down. For each value, Veda then
combines everything that covers it:

- **Named fields** (source, author, date, …): **the more specific scope
  wins**, for each field separately.
- **Comments**: all are **kept**, one per line.

From general to specific:

| weakest | | | | | | strongest |
| --- | --- | --- | --- | --- | --- | --- |
| `_W` | `_S` | `_TC` | `_C` | `_TR` | `_R` | note |
| workbook | worksheet | table | column | table | row | one value |

### A full example

Now suppose that the same sheet, `Con_ELC`, has one tag of every scope. We
follow one value: the efficiency **0.4929** of the gas plant `ELCTEGAS00`,
in cell `I13`. Each line below is one tag that covers it. The bold entries
are the ones that win. Each tag also has a short comment, which is not
shown in this table:

| Scope | source | author | date | version | url |
| --- | --- | --- | --- | --- | --- |
| `_W` | DemoS_012 base data | Veda team | | **1.0** | |
| `_S` | Con_ELC sheet assumptions | | 16-11-2026 | | |
| `_TC` | | Table reviewer | | | |
| `_C` | Efficiency survey 2024 | | | | |
| `_TR` | Technology database 2024 | | | | **example.org** |
| `_R` | Plant operator data | Row author | **01-10-2026** | | |
| note | **Cell survey 2026** | **Anna** | | | |

Read each column from the bottom up: the first entry you meet is the
result. The cell note gives source and author. It has no date, so the date
of the row tag is used. Nobody below the workbook gives a version, so the
version of the workbook tag is used.

The **Metadata** panel in Veda shows:

![Metadata panel with author, comment, date, source, url and version of the value 0.4929](../images/metadata/metadata-panel-one-value.png)

The comment has one line for each scope, the most general first.

In the second line of the comment you see `;reviewer:QA team`. The `_S` tag
also contains `reviewer: QA team`, but `reviewer` is not declared in
`~MD_Dimensions`. It is therefore not a field of its own, and Veda adds it
to the comment.

**Now the nuclear plant**, `ELCNENUC00`, in row 15 of the same table. The
row tag and the note do not cover its efficiency in cell `I15`. Its source
is therefore *Technology database 2024*, from the `_TR` tag, its author
is *Table reviewer* and its date is *16-11-2026*.

Note that the column tag (*Efficiency survey 2024*) did not win here,
because `_TR` is stronger than `_C`. If you want a column tag to win over
the tag of the table, use `_TC` for the table.

### If you use the same scope twice

- Two `_W` tags of the same kind in one workbook: only the last one is
  used (last sheet, lowest position), and the sync log shows a warning.
- Two `_S` tags on one sheet: for each field, the lower one on the sheet
  wins. The comments of both are kept.

## Cell notes

A cell note is the strongest scope: its fields win over every tag, and its
free text becomes the last line of the comment.

- Text before `~md:` is ignored. This includes the author name that Excel
  puts at the top of a note.
- A note without `~md:` is an ordinary Excel note. Veda does not read it.
- Excel comments work too. If a comment has replies that contain `~md:`,
  the latest reply wins for each field.
- The note must be on a **cell with a value**. A note on a header or an
  empty cell is ignored.
- No setting is needed, and notes work in every workbook that Veda
  synchronizes.

## Technologies and commodities

`~MD-T_*` and `~MD-C_*` describe the item itself, not its numbers. They
work in the same way, with two differences:

- They are lined up with the **declaration**: the row in which the
  technology stands in `~FI_Process`, or the commodity in `~FI_Comm`.
- The scopes are `_W`, `_S`, `_C` and `_R`. There is no `_TR` or `_TC`.

| | T | V | X | Y | … | AD |
| --- | --- | --- | --- | --- | --- | --- |
| **8** | ~FI_Process | | | | | |
| **9** | **Sets** | **TechName** | **Tact** | **Tcap** | | |
| **12** | ELE | ELCTECOA00 | PJ | GW | | |
| **15** | | ELCNENUC00 | PJ | GW | | **~MD-T_R: source:<br>Plant register 2024** |

The technology `ELCNENUC00` now has the source *Plant register 2024*.
For a commodity, do the same with `~MD-C_R` in its row of the `~FI_Comm` table.

`~MD-T_*` is allowed in `VT_*` and `SubRES_*` files, and `~MD-C_*` also in
`SysSettings`. `~MD-V_*` is allowed in nearly all files of the model; the
[tag catalog](reference.md) has the list.

## Where to see the metadata

**Values.** In [Browse](../browse.md) and [Items detail](../items-detail.md),
a **grey triangle** in the corner of a cell shows that metadata is
available. Click the cell, and then **Metadata** on the toolbar.

[![Pivot with grey triangles in the corner of the cells that have metadata, and the Metadata panel on the right](../images/metadata/metadata-panel.png)](../images/metadata/metadata-panel.png)

Click the picture to enlarge it.

If the cell is a total of several values, the panel shows the metadata in
groups. *Applies to* says which values each group belongs to:

![Metadata panel for a total of two values, with one group for ELCTEGAS00 and one for ELCNENUC00](../images/metadata/metadata-panel-total.png)

**Technologies and commodities.** Open the item in
[Items detail](../items-detail.md). The metadata is in the **Details**
section, under the basic information.

## I do not see my metadata

| What you see | Likely cause |
| --- | --- |
| The sync stops and reports a tag inside another tag | The metadata tag touches a table or another metadata tag. Leave an empty row or column between them. |
| Nothing is shown for any value | The file was not saved or not synchronized after the change, or the tag name is misspelled. Veda ignores a tag that it does not know. |
| A `_TR` or `_TC` tag has no effect | It is lined up with the header or the data. It must be in the row or column of the cell with the table's tag, such as `~FI_T`. |
| A field appears in the comment as `;name:value` | The name is not in `~MD_Dimensions`, or it is spelled differently there. Add it, then synchronize the file that contains the tag again. |
| Another source is shown than the one I wrote | A more specific tag covers the value. See [the order](#when-several-tags-cover-the-same-value). |
| A note has no effect | `~md:` is missing, or the note is not on a cell with a value. |

## Reference

### ~MD_Dimensions

- **File:** `SysSettings`.
- **Column:** `dimension` (also accepted: `name`, `dimension_name`). One
  field name in each row.
- Names are not case-sensitive and are shown in small letters.
- `comment` always exists. Do not list it.
- If you remove a name from the table, that field is no longer shown.

### ~MD tags

| | Workbook | Worksheet | Table | Column | Table | Row |
| --- | --- | --- | --- | --- | --- | --- |
| **Values** | `~MD-V_W` | `~MD-V_S` | `~MD-V_TC` | `~MD-V_C` | `~MD-V_TR` | `~MD-V_R` |
| **Technologies** | `~MD-T_W` | `~MD-T_S` | – | `~MD-T_C` | – | `~MD-T_R` |
| **Commodities** | `~MD-C_W` | `~MD-C_S` | – | `~MD-C_C` | – | `~MD-C_R` |

The columns are in order of strength, the weakest on the left. A cell note
(`~md:`) is stronger than all of them and applies to values only.

`~MD-T_C` and `~MD-C_C` must be in the column that holds the names
(`TechName` or `CommName`). `_S` or `_R` is usually the simpler choice.

### Parametric scenarios

Metadata in a [parametric](parametric.md) workbook also applies to the
scenarios that are generated from it.
