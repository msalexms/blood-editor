# Changelog

## 0.1.1

Fixed: operations that copied the whole text for every byte they read now read it in place, so they grow linearly with the text instead of quadratically. This affected case-insensitive search (`find_in`, `find`, `count_matches`, `replace_next`, `replace_all`) and also scans over lines, words and brackets, such as `line_column`, `goto_line`, `toggle_comment`, `indent` and `matching_bracket`. Results are unchanged.

## 0.1.0

First version: buffer, selection, movement, undo and redo, find and replace, line operations and bracket matching, ported from the editor of ams-term.
