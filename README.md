<p align="center"><img src=".github/header.svg" alt="blood-editor: The headless core of a code editor for Blood" width="100%"></p>

# blood-editor

[![CI](https://github.com/msalexms/blood-editor/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-editor/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-editor?color=d3202f)](https://github.com/msalexms/blood-editor/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-editor.svg)](https://bloodpkg.org/pkg/msalexms/blood-editor/)

**A headless code editor core for Blood: the text buffer and everything that edits it.**

It has no UI and no file I/O: you feed it keystrokes and draw what it holds. It gives a terminal or graphical editor the parts that are easy to get subtly wrong, such as UTF-8 boundaries, CRLF files and how typing groups into undo steps.

## Features

- One cursor with a selection, movement by character, word, line and document
- Auto-indent, indent and outdent, comment toggling
- Duplicate, delete and move lines
- Undo and redo, grouping typed words and runs of Backspace or Delete
- Plain-text find and replace, with or without case
- Bracket matching for `()`, `[]` and `{}`
- CRLF files are edited with `\n` positions and written back as CRLF

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "editor", source: .Git { url: "https://github.com/msalexms/blood-editor", tag: "v0.1.3" } }
]
```

Then run `blood pkg lock`. Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.2`](https://github.com/msalexms/blood-editor/tree/v0.1.2); with Blood 0.0.19, [`v0.1.1`](https://github.com/msalexms/blood-editor/tree/v0.1.1). Blood is pre-alpha, so expect this library to change with it.

## Quick start

```blood
let e = editor.Editor.new("fn main() {}\r\n", editor.Config.default())
e.set_cursor(11)
e.newline()                       // opens the block and indents
e.insert("greet()")
let _ = e.find("greet", false, true)
let _ = e.toggle_comment("//")
let _ = e.undo()
let out = e.to_text()             // CRLF again
```

## Guide

### Positions and text

- The buffer holds `\n` line breaks only. `text()` returns that form and `to_text()` returns the form of the source (CRLF if the source had any CRLF).
- Every position is a byte offset into `text()`. Positions passed to the editor are clamped and rounded down to a UTF-8 character boundary, so a character is never split.
- Columns count characters (Unicode scalar values), starting at 1 in `line_column`.

### Undo

Typed characters undo one word at a time; runs of Backspace or Delete undo together; moving the cursor starts a new step; pastes and line operations are one step each. The newest `UNDO_LIMIT` (100) steps are kept.

### Settings

`Config` has `tab_width` (1 to 16), `use_spaces` and `auto_indent`. `Config.default()` is 4, spaces and auto-indent on.

## API

| `Editor` method | What it does |
| --- | --- |
| `new(source, config)` | A buffer with the cursor at the start |
| `text`, `to_text`, `is_crlf`, `is_dirty`, `mark_saved`, `prepare_save` | Contents and saving (`prepare_save` can trim trailing blanks and add a final line break) |
| `cursor`, `anchor`, `selection`, `selected_text`, `select`, `set_cursor`, `select_all` | Selection |
| `insert`, `newline`, `backspace`, `delete_forward`, `delete_word_left`, `delete_word_right` | Editing |
| `move_left`, `move_right`, `move_word_left`, `move_word_right`, `move_up`, `move_down`, `move_line_start`, `move_line_end`, `move_doc_start`, `move_doc_end` | Movement; `extend: true` selects |
| `goto_line`, `line_column`, `line_count` | Lines |
| `indent`, `outdent`, `toggle_comment(prefix)`, `duplicate_lines`, `delete_lines`, `move_lines_up`, `move_lines_down` | Operations on the selected lines |
| `undo`, `redo`, `can_undo`, `can_redo` | History |
| `find`, `replace_next`, `replace_all`, `count_matches` | Plain-text search |
| `matching_bracket` | The bracket next to the cursor and its partner |

`editor.find_in(text, query, from, match_case, forward, wrap)` searches any string.

## Platforms

Windows and Linux. The library is pure Blood and asks for no capabilities.

## Limits

- One cursor and one selection.
- Characters are Unicode scalar values, not grapheme clusters: an emoji sequence or a letter followed by a combining accent takes several keystrokes to cross or delete.
- Case-insensitive search folds ASCII letters only. There are no regular expressions.
- Bracket matching does not skip strings or comments.
- A file with mixed line breaks is written back as CRLF throughout.
- Meant for files of ordinary size: each edit copies the text, and search is a plain scan.

## Development

```sh
blood test
```

## Related

- [blood-edit](https://github.com/msalexms/blood-edit): a terminal text editor built on this library
- [blood-highlight](https://github.com/msalexms/blood-highlight): syntax highlighting, line by line
- [blood-filesearch](https://github.com/msalexms/blood-filesearch): search in files too big to load into a buffer

## Licence

MIT, see [LICENSE](LICENSE).
