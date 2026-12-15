# Plan: missing toolbar in `diff-pdf --view` on macOS

Status: cause identified, fix implemented in `diff-pdf.cpp`, verification pending.

## Symptom

On macOS the viewer window shows no toolbar at all: neither the buttons nor
the toolbar strip appear.

- It reproduces with Homebrew's `diff-pdf` 0.5.2 (wxWidgets 3.2).
- It also reproduces with a local build of upstream master (0.6, `26181db`)
  against wxWidgets 3.4.0.

## Tests performed

| Test | Result |
| --- | --- |
| Native toolbar switched off (`wx_mac_toolbar_no_native=1`) | Toolbar is drawn, but overlaps the page list and viewer; layout broken |
| Binary wrapped in a minimal `.app` bundle | No change |
| Short window title (relative file names) | No change |

Conclusions:

- Icons and tools are fine.
- The native macOS toolbar (`NSToolbar`) never shows any items.
- Bundling and title length are not the cause.

## Cause

`DiffFrame`'s constructor in `diff-pdf.cpp` builds the toolbar detached from
the frame and attaches it afterwards:

```cpp
wxToolBar *toolbar = new wxToolBar(this, wxID_ANY, ..., wxTB_HORIZONTAL | wxTB_FLAT | wxTB_HORZ_TEXT);
toolbar->AddTool(...);   // x11
toolbar->Realize();      // NSToolbar not yet attached to the window
SetToolBar(toolbar);     // attaches it now: too late
```

1. **Native toolbar is empty.**
   - Known, still-open wxWidgets issue
     [#13888](https://github.com/wxWidgets/wxWidgets/issues/13888):
     "SetToolBar doesn't work if ToolBar already has tools (osx cocoa)".
   - On Cocoa, `Realize()` populates the `NSToolbar`. When that toolbar is
     not yet installed in the window, the toolbar stays blank.
   - In 2012 V. Slavík (diff-pdf's author) committed a workaround for the
     same problem in wxWidgets' XRC handler: call `Realize()` after attaching.
2. **Non-native fallback is broken.**
   - On wxOSX, `wxFrame::SetToolBar()` only installs or uninstalls the native
     toolbar.
   - Only `wxFrame::CreateToolBar()` calls `PositionToolBar()`.
   - With `new wxToolBar` + `SetToolBar()`, the non-native toolbar is
     therefore never positioned or sized. It keeps a default size and the
     sizer-managed gutter and viewer overlap it.

## Proposed fix (`diff-pdf.cpp` only)

Use the standard wxWidgets pattern:

1. Create the toolbar through the frame.
2. Add the tools.
3. Realize it.

```cpp
wxToolBar *toolbar =
    CreateToolBar(wxTB_HORIZONTAL | wxTB_FLAT | wxTB_HORZ_TEXT);

toolbar->AddTool(...);   // unchanged
...
toolbar->Realize();
// SetToolBar(toolbar) removed: CreateToolBar() already attached it
```

- `CreateToolBar()` = `new wxToolBar(this, ...)` + `SetToolBar()` (installs
  the native toolbar) + `PositionToolBar()`, all before any tool is added.
  This fixes both problems above.
- It is the documented approach, used by the wxWidgets toolbar sample, so
  it is safe on GTK and MSW as well.
- The rest of the constructor stays as it is. The toolbar must **not** be
  added to the sizer: the frame manages it.

## Open points

- Commit `kuxq` on this branch adds
  `toolbar->SetToolBitmapSize(wxSize(16, 16))`. It is unrelated to the bug,
  and macOS recommends 32×32 toolbar icons. Keep it or drop it?
- The four offset tools have empty labels (`""`). With `wxTB_HORZ_TEXT` the
  native toolbar shows icon and label. Optional follow-up: real labels such
  as "Left", "Right", "Up", "Down".

## Verification (needs approval)

1. Run `make`, then `./diff-pdf --view a.pdf b.pdf`. Expected: the native
   toolbar shows all 11 tools, and clicking each one works.
2. Run with `wx_mac_toolbar_no_native=1`. Expected: the toolbar sits above
   the gutter and viewer, with no overlap.
3. Ideally also check on Linux (GTK) and Windows, for example in CI.

## Workaround until fixed

The keyboard covers all toolbar actions:

| Keys | Action |
| --- | --- |
| PgUp / PgDown | previous / next page |
| Cmd + `=` / Cmd + `-` | zoom in / out |
| Cmd + arrows | offset the pages |
| Cmd + `,` / Cmd + `.` | show the left / right document |
| Cmd + D | back to the diff view |
