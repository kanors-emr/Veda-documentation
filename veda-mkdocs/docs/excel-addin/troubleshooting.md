# Troubleshooting

Use this page for common problems.

## Deployment and application do not have matching security zones

This message can appear when you install the add-in by running `Veda.ExcelAddIn.vsto` or `setup.exe` (see the attached image below).

![Microsoft Office Customization Installer: deployment and application do not have matching security zones](../images/excel-addin/excel-addin_security-zones.png)

1. Right-click the downloaded `VedaExcelAddIn_<version>.zip`.
2. Choose **Properties**.
3. On the **General** tab, tick **Unblock**, then click **OK**.
4. Extract the zip again and run `Veda.ExcelAddIn.vsto` or `setup.exe`.

## No VEDA tab / add-in not loaded

| Check | Action |
|-------|--------|
| Add-in installed? | Install from `VedaExcelAddIn_<version>.zip` on the VEDA 2.0 release ([Installation](installation.md)). Confirm it appears under Excel **File → Options → Add-ins** (COM / disabled items). |
| Disabled by Excel? | Enable it from the Disabled Items list if present, then restart Excel. |
| Excel restarted after install? | Fully quit Excel (all windows) and reopen. |

## Ribbon shows `Model: (none)` or “open a model”

| Check | Action |
|-------|--------|
| Is VEDA running with a model open? | Start VEDA 2.0 and open a model, then retry. |
| File under an imported model? | Open a workbook inside that model’s directories for Cell Info and folder-based linking. |
| File on Desktop / unsaved? | Tag work uses the **open** VEDA model. See [Files outside the model](files-outside-the-model.md). |

For workbooks **under an imported model**, the add-in uses the folder match, not the VEDA window’s selected model. See [How models are linked](how-models-are-linked.md).

## Connection fails / features cannot reach VEDA

| Check | Action |
|-------|--------|
| Is VEDA 2.0 running? | Start VEDA and leave it open. |
| Restart both? | Close Excel and VEDA, start VEDA first, then Excel. |
| Still failing? | Collect the day’s log, `%LocalAppData%\VEDA\addin-yyyy-MM-dd.log` ([Logs](logs.md)). |

## File not recognized / empty tag list

| Check | Action |
|-------|--------|
| Correct folder? | Scenario files must sit in the folders VEDA expects for that type (same rules as VEDA 2.0). |
| Correct filename? | Name must match the pattern for that scenario type. |
| Footer / message | Add Tag may show “File not recognized — no tags available.” |

A file **outside** the model folder (Desktop, unsaved) is not this case: it either lists tags for the scenario-like name, or all tags. See [Files outside the model](files-outside-the-model.md).

See [Workbook recognition](workbook-recognition.md).

## “File is not synced” (Cell Info blocked)

| Check | Action |
|-------|--------|
| Was the scenario synchronized? | In VEDA 2.0, sync the model (or that scenario) so the file appears in the synced catalog. |
| New local file? | You can still use Add Tag (by type) and Evaluate Row; Cell Info waits until sync. |

## Tag In Tag error

The active cell lies in more than one overlapping tag table region.

| Check | Action |
|-------|--------|
| Overlapping `~` tables? | Move tables apart or clear overlapping blocks so only one tag region contains the cell. |
| Nested tags? | Do not nest one tag table inside another. The add-in reports **Tag In Tag** when the active cell belongs to more than one tag table ([Add Tag](add-tag.md)). |

## “No tag table contains the active cell”

| Check | Action |
|-------|--------|
| Are you in a tag table? | Click a cell in the data or header area of a `~` tag table. |
| Is there a `~` tag on the sheet? | Insert a tag with [Add Tag](add-tag.md) or open a sheet that already has tags. |
| Header row missing? | The row under `~` must hold headers within the tag’s table region. |

## Stale tags or empty catalog after reconnect

| Check | Action |
|-------|--------|
| VEDA was restarted? | Open Add Tag again so the catalog reloads from the live session. |
| Wrong model folder? | Confirm the ribbon model name matches the workbook’s model. |

Switching the active workbook refreshes classification and the Add Tag footer for that file.

## Unknown attribute when typing in a cell

In Evaluate Row mode, only catalog attribute names are accepted in empty attribute cells. Unknown text is cleared and the status line shows an error. Pick the attribute from the pane list, or type the exact catalog name.
