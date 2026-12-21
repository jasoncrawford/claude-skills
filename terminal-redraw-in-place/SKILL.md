---
name: terminal-redraw-in-place
description: Use when writing or fixing terminal UI code that redraws a block of lines in place — arrow-key pickers, menus, progress lists, status bars — especially when moving the cursor up with ANSI escapes to rewrite earlier output, or when a TUI shows duplicated, overlapping, or stale lines after redraws
---

# Terminal Redraw In Place

## Overview

Redrawing in place means: move the cursor back to the top of a block you drew earlier, then write it again. The classic bug is moving up by the number of **logical lines** you wrote when the terminal is counting **physical rows**. Any line wider than the terminal wraps onto extra rows, so the cursor lands too low and every redraw leaves a stale copy behind.

**Core rule:** track everything (block height, cursor position) in physical rows, measured against the current terminal width.

## Measuring a line

```ts
const cols = process.stdout.columns || Infinity;        // not a TTY (tests, pipes): no wrapping
const width = visibleWidth(line);                       // strip ANSI escapes first
const rows = Math.max(1, Math.ceil(width / cols));      // empty line still takes one row
```

- **Strip escape sequences** before measuring: `/\x1b\[[0-9;]*[A-Za-z]/g` covers SGR and cursor codes.
- **Count display columns, not UTF-16 units.** `str.length` miscounts surrogate pairs. `[...str].length` counts code points, which is right for most Western text; for CJK and emoji (two columns each) use a library like `string-width`.
- **Deferred wrap:** a line exactly `cols` wide takes **one** row, not two. After printing into the last column, xterm-compatible terminals leave the cursor there in a "pending wrap" state and only wrap when the next printable character arrives; `\r`, `\n`, and cursor moves cancel it. `ceil(width / cols)` already gets this right.
- **Wide characters wrap early:** a two-column character that would start in the last column moves to the next row instead, leaving that column blank. So once wide characters are possible, `ceil(width / cols)` can under-count. Lay the line out grapheme by grapheme instead (`Intl.Segmenter`, plus `string-width` for each grapheme, after stripping ANSI codes), tracking row and column. The same walk tells you where an inline text cursor ends up. A test terminal emulator has to model wide characters too, or it can't catch any of this.
- **Editable text buffers step by grapheme:** in a line editor, the cursor index, ←/→, backspace and delete must move over whole graphemes (`Intl.Segmenter` boundaries), and inserting must advance the cursor by the inserted string's `.length`, not by 1. Otherwise a typed emoji leaves the cursor inside a surrogate pair, and the next redraw or delete garbles it. When looking for the buffer position at a given screen column (up/down between wrapped rows), consider only grapheme boundaries.

## Pattern: one object owns the block

Put the block in one small object that remembers the height of each line and where the cursor is (in rows below the top of the block). Callers just hand it the full list of lines each time.

```ts
draw(lines) {
  let out = this.drawn ? up(this.cursorRow) + "\r\x1b[J" : "";  // back to top, erase to end of screen
  for (const l of lines) out += l + "\x1b[K\r\n";
  write(out);                                   // one write call: no flicker
  this.heights = lines.map(measureRows);
  this.cursorRow = sum(this.heights);           // cursor now sits below the last line
}
```

- **Erase to end of screen (`\x1b[J`)** before redrawing, so a redraw with fewer rows than last time leaves nothing behind. This is only safe if nothing below the block needs to survive; clear or suspend any status bar beneath it first.
- **Positioning an inline text cursor** (e.g. an "Other:" entry row): the target row is the sum of the heights of the lines above it, plus `floor(col / cols)`; the column is `col % cols`. Track that as the new cursor row so the next redraw moves up the right distance. Never emit `\x1b[0C`: many terminals treat 0 as 1.
- **Typing into a wrapped line:** writing characters straight to the terminal (and backspacing with `\b \b`) loses track once the text crosses a row boundary. Redrawing the whole block on each keystroke is cheap for small menus and always correct.
- **Leave the cursor below the block** when you finish, including when the user submits from an inline text row. Otherwise whatever prints next overwrites the rows below.
- Take the column of an inline text cursor from the rendered line itself (its visible width), rather than hard-coding prefix lengths.

## Testing: assert on the screen, not on escape codes

Checking for strings like `"\x1b[3A"` only confirms the code does what you assumed. Instead, pipe the stdout you captured into a minimal virtual terminal and assert on the screen it ends up with:

- Grid of rows that grows downward without scrolling; a fixed `cols`.
- Printable characters wrap at `cols` using deferred-wrap rules; `\r`, `\n`, `\b`.
- CSI `A`/`B`/`C`/`D` (clamped), `K` (erase to end of line), `J` (erase to end of screen), ignore `m`.

About 80 lines. Then the test reads like the bug report: set `process.stdout.columns` to something narrow (e.g. 40), render options that wrap, press arrows a few times, and check that each option appears **exactly once** and there's exactly one selection marker. Restore `columns` in `afterEach`.

## Known limits to handle or document

- **Resize:** heights measured at the old width are wrong after the window is resized. Redraw on `process.stdout.on("resize")`. Terminals differ: most rewrap wrapped lines to the new width (iTerm2, Terminal.app, VS Code, kitty), while classic xterm cuts them off. So neither the old-width nor the new-width row count is reliably right. What works: remember the width you last drew at; on resize, compute the cursor's row offset from the top of the block at **both** widths, move up by the **larger** one, erase to end of screen, and redraw. The cost is that it may also erase a few rows of output printed just above the block; it never leaves stale copies. Every component that redraws in place (pickers, prompts, status bars) needs its own listener, added while it is on screen and removed in **every** teardown path (submit, cancel, abort). Otherwise a finished component keeps redrawing on resize. To test this, give the virtual terminal a `resize(cols, "reflow" | "truncate")` that models both kinds of terminal: track a per-row "wrapped" flag so reflow can rejoin logical lines, and keep two-column characters together. Assert on the screen for narrower and wider resizes in both modes.
- **Blocks taller than the screen:** the cursor can't move up past the top row, so an in-place redraw can't reach lines that scrolled off.
