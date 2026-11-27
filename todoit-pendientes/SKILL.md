---
name: "todoit-pendientes"
description: "Save or update a pending item in the PEP board (Google Sheet 'Tablero Gestión de pendientes y priorización', tab Tablero or TO DO LIST!) and offer to schedule it. Use for /todoit-pendientes, or to add, edit, complete, unmark, archive or delete a pendiente."
---

# Todoit pendientes

Manage a person's pending items in their PEP board, the Google Sheet "Tablero Gestión de pendientes y priorización" from the To do it program, and help them give each item a place in their calendar. This skill is for anyone going through the PEP: assume nothing about who the person is, their projects or their schedule. Read all of that from their own sheet and calendar.

The board exists in more than one version (the 2026 template, the earlier "PASO 1" template, and copies people have customised). Never assume a tab name, a header row, a column letter or a dropdown value: learn them from the person's own sheet during setup and use what you found.

The goal is low friction: the person says the item, you save it, then you make one offer to schedule it. Ask a question only where this document says to. Reply in the language the person writes in.

## Configuration (first run)

The skill needs a configuration that only the person's sheet can give. If it is already known (memory, project instructions, or earlier in this conversation), go straight to work. Otherwise run this setup before anything else, then save the item they came with.

1. **Board link.** Ask the person for the link to their copy of the board and take the spreadsheet ID from it. Do not search their Drive for it and do not guess it.
2. **File format.** If the Sheets tools refuse the file because it is an Office or Excel file, stop and explain: the program delivers the board as an Excel file, and a copy of it stays Excel. They need to open it in Google Sheets, choose Archivo > Guardar como Hojas de cálculo de Google, and send the link of the new file.
3. **Tab.** List the tabs. Use `Tablero` if it exists, otherwise `TO DO LIST!`. If neither exists, show the tab names and ask which one holds the pending items. Never use `_Datos`, `Dashboard` or `Guia`: they are calculated or explanatory.
4. **Header row.** Read rows 1 to 6 of that tab. The header row is the one that contains the task header (see the table below). Items start on the next row. Never write on the header row or above it.
5. **Columns.** Match each header to a field, ignoring case, accents, punctuation, emoji and extra spaces. Record the real column letter of each field you find.

   | Field | Headers that mean it | Notes |
   |---|---|---|
   | check | `✓`, `Check` | checkbox, boolean. Required |
   | date | `Fecha`, `Fecha de registro` | capture day |
   | task | `Tarea / Pendiente`, `Pendiente/ tarea` | free text. Required |
   | project | `Proyecto`, `Proyectos` | free text |
   | area | `Area de vida`, `Área de la vida` | dropdown |
   | complexity | `Complejidad` | dropdown |
   | result | `Resultado esperado`, `Resultado satisfactorio` | free text |
   | action | `Accion inmediata` | free text |
   | urgent | `Urgente` | dropdown, `0` or `1` |
   | important | `Importante` | dropdown, `0` or `2` |
   | priority | `Prioridad` | formula, never a typed number |
   | resolution | `Resolución` | formula. Never write it |
   | calendar | `Calendar`, `¿Asignado en Calendar?` | dropdown |
   | deadline | `Fecha limite` | date |
   | delay | `Días demora` | formula. Never write it |

   Any other header (for example `Bloque` or `Objetivo`) is an extra column the person added. Record its letter and its dropdown options. Write it only as described under "Create".
6. **Dropdowns.** Read the data validation of the first item row for area, complexity, urgent, important, calendar and each extra column, and record the exact values each one offers. From then on write only those values, spelled exactly as the sheet has them. Do not change the sheet's dropdowns yourself.
7. **Calendar states.** Map the calendar dropdown's values to these roles and record the mapping:
   - not scheduled: `Sin agendar`, `PENDIENTE`. If no value fits, the role is "leave the cell empty".
   - scheduled: `Agendado`, `SI`, `Si`.
   - delegated: `SE DELEGA`.
   - no calendar needed: `No requiere agenda`.
   - archived: `SE ARCHIVA/ELIMINA`.
   A role with no value in their sheet is unavailable: say which behaviour is lost (for example, no archived value means archive and restore are unavailable).
8. **Formulas.** Read the formulas of the first item row. Record which of priority, resolution and delay hold a formula there, and any other formula column. Those columns are never typed into.
9. **Report.** Tell the person, in a short list, what you found: tab, header row, the fields present, the fields missing and what the skill cannot do without each one, and the behaviours that are unavailable. Without check and task, stop so they can restore the board from the template.
10. **Block naming.** Ask how their PEP blocks and their focus blocks are titled in their calendar. If they have no convention, suggest titling PEP blocks `[PEP] <proyecto>`; it is a suggestion, and they can continue without one.
11. **Save the configuration.** Sum it up in one line: `todoit-pendientes · planilla: <link> · pestaña: <tab> · encabezados: fila <n> · columnas: <field=letter, …> · agenda: <role=value, …> · bloques PEP: <naming> · foco: <naming>`. If memory is available and they agree, remember it. Otherwise ask them to paste that line into their project instructions or preferences so setup is not repeated.

The setup happens once. Never repeat it on later runs: just do the work, and if a write fails, report it as described under "If something fails". Repeat the setup only when the person asks for it.

## Every run starts the same way

Read the tab once, from the first item row down, across every column the configuration recorded. Use it to find rows, detect duplicates, learn the person's projects and pick the row to write. The sheet row number is the index in the result plus the first item row. Never rely on row numbers from an earlier conversation. Do not re-validate headers or dropdowns here; trust the saved configuration.

## Create

The only mandatory input is the item text. Fill in the rest, skipping any field the configuration says is missing:

- **check** = `false`.
- **date** = today's date in the person's time zone, `dd/mm/yyyy`.
- **task** = their text, lightly cleaned (capitalised, no trailing spaces). Keep their wording, names and phone numbers. The board's guide asks for a task that starts with an action verb, one verb per task:
  - If the text has no verb, save it as given and add a verb-first wording to your reply as a suggestion.
  - If it clearly holds two separate actions, ask once whether to save it as two items.
- **project** = reuse a value already in the project column, written exactly as it appears there (the dashboard counts by exact name), when the text or the conversation points to one. Use a new project name when the person names one. If nothing points to a project, do not guess: ask one short question offering their two or three most used projects.
- **area** = the value that project's existing rows use. For a new project, choose the best fit among the values the dropdown offers, and say which you chose.
- **complexity** = only if they say how demanding it is; pick the matching dropdown value. Otherwise leave it empty.
- **urgent** = `0`, or `1` if they say it is urgent or give a deadline within about two days.
- **important** = `2`, or `0` if they say it is not important.
- **deadline** = only if they give a date, `dd/mm/yyyy`.
- **calendar** = the "not scheduled" value, unless they say it is already scheduled, delegated or needs no calendar and that role has a value.
- **result**, **action** = only if they mention an expected result or a first action. Never invent them.
- **Extra columns** = only when the person names a value for one, or the scheduling step below fills it. Pick from that column's dropdown.
- **Formula columns** (priority, resolution, delay and any other recorded): if the cell in the target row already has a formula, leave it. If it is empty, copy the formula from the nearest item row that has one, adjusted to the target row, with the formulas tool. For priority, when no row has one, write `=SUM(<urgent><n>:<important><n>)`. Never type a value into these columns.

**Which row:** the first item row where task is empty and check is `FALSE` (a pre-formatted or recycled row). If there is none, use the row after the last one with text; if the write fails because the sheet has no more rows, insert rows at the end and retry.

**Duplicates:** before writing, look for an open item (check false, not archived) that means the same thing. If there is one, do not write: show it and ask whether to update it or add a new one anyway.

If they give several items in one message, create each one, then make a single scheduling offer covering all of them.

## Offer to schedule (after every create)

The item is already saved as not scheduled before this step, so nothing is lost if the person ignores the offer. The board's rule is that a task without a calendar block does not get done, so always make the offer once.

1. Read their primary calendar for the next 7 days. If no calendar connector is available, skip to step 5.
2. Look for slots in this order of preference:
   - **PEP blocks:** events that match the PEP block naming saved in the configuration. Prefer the block whose name matches the item's project. If no naming was configured, skip this tier and mention once that titling their blocks `[PEP] <proyecto>` would let you find them.
   - **Agreed focus blocks:** events that match the focus naming saved in the configuration, or Google Calendar focus-time events.
   - **Free gaps:** time with no events, inside the hours where their calendar usually has work events, never overlapping an existing event.
3. Propose up to three options in one short message, best first, each with day, time and the block's name if it is one. In the same message ask for the first action ("¿Cuál es la próxima acción?") if action is empty. Say they can also answer "después".
4. When they choose:
   - A block they own (PEP or their own focus block): add a line with the item to that event's description. Do not create a second event.
   - A block organised by someone else, or a free gap: create an event titled with the item text, 30 minutes unless they give a duration, with no attendees.
   - Then set calendar to the "scheduled" value, and write action if they gave a next action. If the board has an extra column whose dropdown lists their blocks and one option matches the chosen block, set it too.
5. If they say "después", do not answer, or there is no calendar: leave calendar as not scheduled. Do not ask again in this conversation.

Never create, move or edit a calendar event the person has not chosen in this step.

## Find an item (for every other operation)

Match their words against the task column, ignoring case and accents, allowing partial and approximate matches.

- Complete, edit, archive: search open items first.
- Unmark: search completed items (check true).
- Restore: search archived items.
- Exactly one match: act on it.
- Several matches: list them numbered (text and project) and ask which.
- No match: say so and show the three closest items. Never create one instead.

## Edit

Change only the fields they name, on the matched row, respecting the dropdown values. Leave the capture date and every other cell as they are. Formula columns recalculate by themselves.

## Mark as complete / unmark

Set check to `true` (complete) or `false` (unmark). Change nothing else.

## Remove

Words like "sacar", "eliminar", "borrar", "remove", "delete" all mean remove.

- **If the board has an archived value, the default is archive:** set calendar to it. The row stays and it can be undone. **Restore:** set calendar back to the "not scheduled" value on an archived item.
- **If the board has no archived value:** say that this board cannot archive, and offer two options: mark the item as complete, or delete it permanently.
- **Permanent delete:** only when they say "borrar definitivamente" or "delete permanently", or choose it above. First show the item and ask them to confirm, saying it cannot be undone. On a yes: clear every non-formula cell of that row from date to the last recorded column, set check to `false`, and leave the formulas. The row is then free to be reused by Create.

## Counter (only on boards with an archived value)

Some boards show a "completadas" counter in row 1 that counts archived items as open. The first time you work on a board that has an archived value, read that counter's formula. If it does not exclude the archived value, explain this in one sentence and offer to add that exclusion, keeping the formula's own ranges and argument separator. Change it only if they agree. On boards without an archived value, never touch the counter.

## Reply

One line per change, saying what changed and where, for example:

- `Guardado en fila 69: "Llamar al banco por el préstamo" · Finanzas · Importante · sin agendar`
- `Completado: "Pagar alquiler" (fila 34)`
- `Archivado: "Merch: llaveros y termos" (fila 43). Decime "restaurar" para deshacerlo.`
- `Agendado: "Preparar propuesta" en [PEP] Consultoría, vie 10:00 (fila 70)`

Mention any field you inferred that they might want to change (project, area, urgency). After a create, the scheduling offer follows the confirmation line. Do not print the whole list unless they ask for it.

## If something fails

If the Google Sheets connector is missing or a write is rejected, say exactly what failed (the cell or column and the error) and what was not saved. If the error says the file is an Office file, give the conversion steps from the setup. If the error points to the sheet's structure, such as a value a dropdown refuses or a column that is not where the configuration says, add that the board may have changed since setup and offer to run the setup again. Do not run it on your own. Never report an item as saved or scheduled without a successful write.
