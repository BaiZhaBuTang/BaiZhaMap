# BaiZha Map (白札Map)

> Language / 语言：[简体中文](README.md) / **English**

A level-map editor that runs the moment you open the page. Use it to lay out room connectivity, doors and unlock conditions, room interiors, and then export the result as images or project files.

No installation, no account, no network required. Everything stays in your own browser.

![BaiZha Map overview with a demo map, rooms, doors, devices and the inspector](images/01-overview.png)

*All screenshots show the app's Chinese interface.*

---

## Contents

- [What it does](#what-it-does)
- [Interface at a glance](#interface-at-a-glance)
- [Your first map](#your-first-map)
- [Tools and shortcuts](#tools-and-shortcuts)
- [Rooms, areas and the inspector](#rooms-areas-and-the-inspector)
- [Doors, conditions and devices](#doors-conditions-and-devices)
- [Room grey-box](#room-grey-box)
- [Text labels](#text-labels)
- [Colours and the wheel](#colours-and-the-wheel)
- [View, search and minimap](#view-search-and-minimap)
- [Locking, undo and reset](#locking-undo-and-reset)
- [Saves, review and import](#saves-review-and-import)
- [Export and share](#export-and-share)
- [Built-in help](#built-in-help)
- [Phones and tablets](#phones-and-tablets)
- [Good to know](#good-to-know)

---

## What it does

- Paint rooms onto a grid, hold `Shift` to start a new room, hold `Alt` to erase
- Rename and recolour rooms, group them into areas, add text labels
- Place doors between rooms and set unlock conditions using six device kinds: key, button, lever, switch, ability, item
- Step inside a room to draw platforms, water, ladders and hazards with nine materials and 1× to 16× subdivision
- Drag a box to select a batch of subcells and apply or clear a material in one click
- Pick any colour on a wheel, with any number of custom colours coexisting in one map
- Lock important objects, undo freely, save and review earlier versions
- Export PNG, SVG, JSON, or generate a read-only share link
- Works on desktop and mobile, with two-finger zoom on touch screens

---

## Interface at a glance

![Overview](images/01-overview.png)

**Top bar**: undo, redo, reset, saves, map list, new, import, export, share, search, help, and a save indicator on the right.

**Left panel**: map / room mode switch, tools, materials, subdivision, layer toggles, area list, room list, initial room colour, simple mode.

**Canvas**: an infinite grid. Wheel or pinch to zoom, drag to pan. A draggable minimap sits in the top-right; the bottom status bar shows coordinates, zoom, the active tool, and hints.

**Right panel**: the inspector on top, listing every field with a search box above it; unlock conditions and devices below.

**Mobile**: both side panels become drawers opened with "☰ Tools" and "Inspector ☰" in the top bar.

---

## Your first map

![The "Maps…" menu with new, load demo, import, new-from-save and the map list](images/11-first-map.png)

1. Open the page and choose **Load demo map** from the top "Maps…" menu to see a finished example, or click **New** for a blank map

   > The built-in demo is **污染源勘探图（示例）** (Pollution Source Survey): 15 rooms, 5 areas, 23 doors and 17 devices. Doors and devices are placed on exact 8× sub-cells inside each room grey-box, with plenty of labels. Feel free to edit it.
2. Pick **▩ Paint** and drag on the grid to paint a room's cells
3. Hold `Shift` while dragging to start another room; hold `Alt` to erase mistakes
4. Use **╫ Door** on a shared wall between two rooms
5. Use **◈ Device** to place a key, or a button, lever, and so on
6. Click **＋** beside "Unlock conditions" in the right panel, then link devices to it from the door or condition inspector
7. Select a room and click **Enter room grey-box** to draw its interior
8. Click **Map** in the left panel to return, then use **Export ▾** for PNG or JSON

Tip: letter shortcuts step aside whenever an input has focus, so typing is never interrupted.

---

## Tools and shortcuts

Map mode has 8 tools and room mode has 6. The toolbar order is: Select, Paint, Rect, Erase, Text, Pan, Door, Device (room mode stops at Pan).

![The eight map-mode tools with desktop number badges, followed by the area list](images/12-tools.png)

**Number keys**: press `1` for the first tool, `2` for the second, up to `8` in map mode or `6` in room mode. Each tool button shows its number in the top-right corner. Letter keys still map to tool names, so they are unaffected by the toolbar order.

Number badges are **desktop only**: phones and tablets have no physical keyboard, so the tool buttons do not show them — just tap a tool.

| Key | Map mode | Room mode |
| --- | --- | --- |
| `1` | Select | Select |
| `2` | Paint | Paint |
| `3` | Rect | Rect |
| `4` | Erase | Erase |
| `5` | Text | Text |
| `6` | Pan | Pan |
| `7` | Door | Not available |
| `8` | Device | Not available |

| Letter | Map mode | Room mode |
| --- | --- | --- |
| `V` | Select | Select |
| `B` | Paint | Paint |
| `R` | Rect | Rect |
| `E` | Erase | Erase |
| `T` | Text | Text |
| `H` | Pan | Pan |
| `D` | Door | Not available |
| `K` | Device | Not available |

| Action | Result |
| --- | --- |
| `Shift` + drag | Start a new room |
| `Alt` + drag | Erase |
| `Shift` + drag a text box | Constrain to horizontal or vertical movement |
| Drag a box in room mode | Batch-select subcells |
| `Ctrl` or `Shift` + drag a box | Add more subcells to the selection |
| `Ctrl+D` | Lock or unlock the selection, including batches |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo |
| `Delete` / `Esc` | Delete selection / clear selection or close a popup |
| `F` | Fit view |
| `Ctrl+S` / `Ctrl+E` | Export JSON / export PNG |

The full table lives in **Help → Shortcuts** inside the app and is searchable by key or description.

---

## Rooms, areas and the inspector

Click a room in the left list or directly on the canvas to select it.

![Inspector field search: typing "colour" leaves only the matching fields](images/13-inspector-search.png)

- **Name**: edit it, the list and canvas update together
- **Colour**: click the swatch to open the wheel, changes preview live
- **Area**: assign it with a dropdown
- **Enter room grey-box**: switch to that room's interior
- **Lock / delete**: see "Locking, undo and reset" below
- The footer shows how many cells the room has and how many doors connect to it

**Areas** group rooms together. Selecting an area draws one dashed box around the combined bounds of all its rooms. The inspector lists its rooms, lets you jump to one, add another room from a dropdown, or remove one with ✕.

![Area inspector with its combined dashed outline, room list and "Add room" dropdown](images/14-area-inspector.png)

**Initial background colour for new rooms** in the left panel applies to every room you create afterwards; "Restore auto colours" returns to cycling the presets. Existing rooms can still be recoloured individually.

---

## Doors, conditions and devices

![Door inspector with condition, direction, mode and device search](images/05-devices.png)

Devices are not just keys. Six kinds are available, each with its own glyph on the canvas:

| Device | Glyph | Device | Glyph |
| --- | --- | --- | --- |
| Key | ✦ | Switch | ⏻ |
| Button | ◉ | Ability | ★ |
| Lever | ⟊ | Item | ◆ |

A **door** can be one-way, and can point to an unlock condition. Conditions support "all" or "any" matching and an optional group label. When adding a device to a door or condition, type a name or kind into the search box to filter, then pick from the dropdown; added items appear as tags with an ✕ to remove them.

All three are cross-linked: a device inspector lists the doors it opens, a door inspector lists its devices, and a condition inspector lists its links. Clicking a name moves the view to that door or device; clicking a condition or device in the right panel jumps too.

![A door inspector's precise position section: subdivision, wall subcell and snapping](images/19-door-position.png)

Doors and devices can also be positioned precisely on a subcell in the grey-box, as described below.

---

## Room grey-box

![Room grey-box with materials, subdivision, batch selection and door positions](images/02-greybox.png)

Select a room and click **Enter room grey-box**, or switch to **Room** in the left panel.

**Subdivision** offers `1× / 2× / 4× / 8× / 16×`, meaning how many rows and columns each map cell is split into. Switching subdivision **never changes what you have already drawn**: every subcell remembers the granularity it was created at, so a 16× detail stays small when you switch to 1×.

**Nine materials**: solid ▉, platform ═, hazard ▲, water ≈, ladder ╫, exit ⇥, item ◆, enemy ●, and custom ✎. The first eight have fixed colours; custom uses the wheel, and **each painted custom subcell stores its own colour**, so one room can contain any number of custom colours. "Recent" below the wheel keeps five swatches; before any custom use they all show the default grey-blue, and clicking one switches back to it.

**Batch selection**: drag a box with the Select tool to pick a region of subcells. The right panel shows how many are selected and their material counts, then applies one material or clears the whole region in a single click. Hold `Ctrl` or `Shift` while dragging another box to add to the selection, or press `Esc` to cancel. Only the outer contour is drawn in cyan, with no per-cell outlines; the hovered subcell gets a lighter frame in the same colour.

**Precise door and device positions**: the grey-box draws door wall edges and device symbols. Select one with the Select tool to expand its positioning fields, then drag it to another subcell where it snaps automatically; you can also set subdivision, wall subcell index, or click "snap to wall centre". The map view follows the change. In the grey-box a door is drawn at the size of its positioning subdivision (an 8× door occupies one eighth of a cell), while in the map view it stays large enough to click without zooming in — its position still follows the exact subcell. The wall line stays continuous with the door drawn on top of it, so moving a door never leaves a gap in the room border.

Back in map mode, enable **grey-box preview** in the layer panel to see interiors without switching views.

---

## Text labels

![Text inspector with content, colour, size, outline, opacity and more typography](images/04-text-inspector.png)

With the **T Text** tool, click empty space to create a box and click an existing box to edit and select it; drag the box to move it. Content supports multiple lines, and reopening a box puts the cursor at the end so typing appends instead of replacing.

The inspector controls:

- Text colour and outline colour, each with its own wheel
- Font size and bold
- Outline size, where `0` means no outline
- Opacity
- Lock / unlock and delete

Defaults: white, 12px (same as room labels), not bold, outline size 0, 100% opaque, unlocked.

**More typography** at the bottom adds font family, alignment, line height, wrap width, background plate, plate opacity, and "screen-fixed font size". Text belongs to the scene and scales with the view by default; check that option to keep a constant size on screen.

**Number fields**: click ▴ / ▾ for one step, **hold and drag up or down for continuous adjustment**, hold still for accelerating repeat, use the wheel over the field, or use the arrow keys. Min/max bounds are respected.

Hold `Shift` while dragging a text box to lock movement to horizontal or vertical only, decided by your dominant drag direction; release `Shift` to return to free movement.

Map text belongs to the whole map; room text appears only inside that room's grey-box view.

---

## Colours and the wheel

![Colour wheel with hue ring, saturation and brightness square, and a hex field](images/03-color-wheel.png)

Rooms, areas, conditions, devices, text colour and outline colour all use the same wheel.

- Drag the **outer ring** for hue
- Drag the **inner square** horizontally for saturation and vertically for brightness
- Type `#RRGGBB` into the field; the small square on the left previews it live
- The canvas updates while you drag; "OK" keeps the change, "Cancel" restores the previous colour
- Drag the window by its title bar
- One colour change is one undo step

The wheel controls **colour only, never opacity**, which is why presets and custom colours look like the same material. The custom-material wheel sets the colour for the next strokes you paint; already-painted subcells keep their own colour.

---

## View, search and minimap

![Global search results and the minimap in the top-right](images/09-search.png)

![Layer panel with ten visibility toggles, all-on / all-off and simple mode](images/15-layers.png)

- Zoom range **10% to 1600%**. The bottom status bar has `− / percentage / + / fit`; clicking the percentage opens an input for an exact value, and the step size adapts to the current zoom
- The wheel zooms around the cursor; Space, middle button, or right button drag pans; `F` fits everything
- On phones and tablets, **pinch or spread with two fingers** to zoom around their midpoint, while one finger still draws or pans
- The top search box finds rooms, areas, doors, conditions, devices and text by name; clicking a result moves the view and selects it
- The **minimap** shows the whole map and the current viewport. Click to jump, drag its title to move the window, and on desktop drag its bottom-right corner to resize it
- The **layer panel** toggles room names, room borders, condition links, grid, text, area boxes, doors, devices, grey-box preview and the minimap, with all-on / all-off shortcuts
- A hidden layer is neither drawn nor pickable on the canvas or in a room grey-box; selecting from a list/search or creating with its tool turns that layer back on automatically
- **Simple mode** hides layers, the minimap, saves and advanced inspector fields

---

## Locking, undo and reset

Rooms, areas and text can be locked. Name, colour, position and delete become disabled, and a locked room's grey-box turns read-only; the inspector shows a "locked" badge. `Ctrl+D` toggles it, and batch selections work too.

The top bar's "↶" and "↷" undo and redo. The neighbouring "↻ Reset" clears the current map and returns to a 1:1 view in one click, **and is undoable**, so an accidental press is harmless.

![Undo history in the lower half of the saves panel; click any step to jump back](images/16-history.png)

---

## Saves, review and import

![Saves panel with manual saves above automatic snapshots, plus undo history](images/06-saves.png)

The top "⧖ Saves" button puts saving and history in one place:

- **Manual saves**: type a name and click Save. Only **the current map** is stored. Each entry can be renamed or deleted and always stays above the automatic section
- **Automatic snapshots**: created while you edit, listed in their own section
- **Undo history**: the lower half lists every step; click one to jump back to that state

Clicking any save **creates a new map with "（回看）" in its name** so you can review the old content. The map you are drawing and every other map stay untouched, you can switch back at any time from the map list, and the whole action is undoable. **Maps… → ⧖ New map from save** opens the same panel.

**Import** reads a previously exported JSON and **adds** its maps to the list instead of replacing anything, so you can return to your original map immediately.

---

## Export and share

![Export options with format, scale, scope, transparency, text-to-path and thumbnail](images/07-export.png)

The top **Export ▾** menu handles files only:

- Direct items: **Export as PNG**, **Export as JSON**
- **Export options ▸** adds SVG vector, PNG scale 1× to 4×, transparent background, SVG text-to-path, an optional thumbnail placed in a blank band below the artwork so it never covers content, scope (all content / current view only / current room only / one file per area, zipped), and a lean project JSON without interface preferences

SVG uses named layer groups for rooms, walls, doors, conditions, devices and text, so individual layers stay editable in Figma. Text is converted to vector paths by default to avoid font drift on other machines.

**Share ▾** is a separate menu that generates a **read-only share link**. Visitors get a read-only view and can save an editable copy from the top banner. The link contains the full map data, so large maps produce long links; prefer JSON for those.

![The share menu generating a read-only link for visitors](images/17-share.png)

`Ctrl+S` (JSON) and `Ctrl+E` (PNG) also work directly.

---

## Built-in help

![Help window with 11 categories on the left and a searchable shortcut table](images/08-help.png)

Click **Help** in the top bar for 11 categories, with **Shortcuts first**. Clicking one shows only that category: quick start, maps areas rooms, drawing tools, locking, doors conditions devices, room grey-box, text boxes, colours and the wheel, view and mobile, files and export, shortcuts.

The shortcut table is grouped into tools, view, drawing, editing, locking and files, and can be searched by key or description. On desktop the help window is fixed-size and draggable by its title; on mobile it becomes a horizontally scrollable tab strip.

---

## Phones and tablets

![Mobile layout with side drawers and two-finger zoom](images/10-mobile.png)

![The "☰ Tools" drawer on a phone, with no number badges on the tool buttons](images/18-mobile-tools.png)

- Side panels become drawers, opened with "☰ Tools" and "Inspector ☰" in the top bar, and scroll internally
- **Pinch or spread with two fingers** zooms both map and room views. One finger still draws or pans, and the first finger never accidentally paints a cell when the second lands
- The colour wheel centres itself on narrow screens and remains draggable
- Help becomes a horizontally scrollable tab strip
- Status bar zoom buttons and the percentage input are enlarged, and stay usable while a drawer is open
- Drawers, search results and dropdowns all clamp to the screen edge

---

## Good to know

- Everything is stored **locally in your browser**, never uploaded to a server. Clearing browser data, switching browsers, or changing devices loses your work, so use **Export ▾ → Export as JSON** regularly
- Opening the HTML file directly via `file://` restricts browser storage and the app reminds you to export often
- Share links contain the full map data; do not generate them for content you would rather keep private
- SVG text is converted to paths by default; disabling that option may shift glyphs on machines missing the font
- There are no accounts, cloud sync, or multiplayer features. It is built for one person drawing offline
- Automatic reachability analysis and condition simulation are not included yet
