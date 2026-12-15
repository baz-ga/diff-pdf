# Plan: missing toolbar buttons in `diff-pdf --view` on macOS

Status: analysis only. Nothing has been changed, built or run.

## Findings

1. **The build tree is stale.**
   - The `Makefile` was configured against wxWidgets 3.2 (`WX_CFLAGS` → `include/wx-3.2`).
   - The `./diff-pdf` binary (dated May 2025) links `libwx_osx_cocoau_core-3.2.0.3.0.dylib`.
   - `/opt/homebrew/opt/wxwidgets` is now 3.3.1 and no longer has that library. `wxwidgets@3.2` is installed separately.
   - Verified: `./diff-pdf` and `/usr/local/bin/diff-pdf` both fail to start (`dyld: Library not loaded … 3.2.0.3.0.dylib`).
   - Plain `diff-pdf` on the PATH runs **Homebrew's `diff-pdf` 0.5.2_2**, linked against `wxwidgets@3.2`.
   - So the missing buttons you see come from the **unmodified upstream code with wx 3.2**. The local edits in `diff-pdf.cpp` have never been tested.
2. **The upstream toolbar code is fine as far as I can tell from reading the wx 3.3.1 source.**
   - Source files read: `src/osx/cocoa/toolbar.mm` and `src/osx/carbon/frame.cpp`.
   - `Realize()` inserts the items into the native `NSToolbar`.
   - `SetToolBar()` then installs that toolbar in the window via `MacInstallNativeToolbar(true)`.
   - Calling `Realize()` before `SetToolBar()` is therefore not a problem.
3. **The local edits in `diff-pdf.cpp` are likely to make things worse.**
   - `GetToolBar()` is added to `mainSizer`. On macOS the wxToolBar window is hidden and resized to 0 once the native toolbar is installed. A frame-managed toolbar should never go in a sizer, on any platform.
   - Leftovers copied from the wx toolbar sample are unused: `USE_UNMANAGED_TOOLBAR`, `USE_CONTROLS_IN_TOOLBAR`, `enum Positions`.
   - The placeholder bitmap is unused.
   - `SetRows(2)` is called after `Realize()`, and `SetMinSize(50)` is called.
   - Debug output was added (`std::cerr`, `wxLogMessage`).
   - The window title was changed to `diff-pdf`.
   - `diff-pdf.mm` is not needed, because `diff-pdf.cpp` contains no Objective-C.
4. **Icons**
   - `wxART_GO_BACK` and `wxART_GO_FORWARD` go through `wxMacArtProvider`.
   - `GO_UP` and `GO_DOWN` fall back to the built-in XPMs.
   - Zoom uses the bundled `gtk-zoom-*.xpm`.
   - The four offset tools have an empty label (`""`), but the toolbar style uses `wxTB_HORZ_TEXT`, which shows icons with labels.

## Open questions (please answer before I go on)

- What exactly is missing?
  - (a) the whole toolbar strip,
  - (b) an empty toolbar strip, or
  - (c) labels shown but no icons?
  - A screenshot would help.
- How do you launch it? Please check with `which -a diff-pdf`.
- Which wxWidgets should the build target, 3.3.1 or `wxwidgets@3.2`?

## Proposed steps (each needs your approval)

1. **Git:** back up the current local changes, for example `git stash` (keeping `diff-pdf.mm` and `.vscode/`). This brings back the upstream `diff-pdf.cpp`.
2. **Build:** run `./bootstrap && ./configure [--with-wx-config=/opt/homebrew/opt/wxwidgets@3.2/bin/wx-config] && make`.
3. **Run:** `./diff-pdf --view a.pdf b.pdf` and check whether the toolbar appears with the unmodified upstream code.
4. **Minimal fix**, only if step 3 still shows the problem. It goes in `diff-pdf.cpp` only, depending on the symptom:
   - (a)/(b): create the toolbar with `CreateToolBar(wxTB_HORIZONTAL | wxTB_FLAT | wxTB_HORZ_TEXT)` instead of `new wxToolBar` + `SetToolBar`, and keep it out of the sizer.
   - (c): under `__WXOSX__`, use the bundled XPM bitmaps (or `wxBitmapBundle`) for all tools. Also give the offset tools real labels ("Left", "Right", "Up", "Down").
5. **Clean-up:** drop the debug output and the unused sample leftovers, and restore the title (unless the title change is intended).

## Workaround in the meantime

The keyboard does everything the toolbar does:

| Keys | Action |
| --- | --- |
| PgUp / PgDown | previous / next page |
| `+` / `-` | zoom in / out |
| Cmd + arrows | offset the pages |
| Cmd+< / Cmd+> | show the left / right document |
| Cmd+D | back to the diff view |
