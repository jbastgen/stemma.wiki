Click a changed file (below the history) to open its **diff**. A bar at the top shows the file, the comparison (for example `593c220 → 321e31f`), the number of
added and removed lines, **Wrap lines**, the amount of **context**, **Unified** or **Split**, and arrows to the previous and next file. **History** (top left)
goes back.

![A unified diff](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/25-diff-java-unified.png)

![The same change side by side](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/26-diff-java-split.png)

- **Unified** shows the old and the new line in one column, **Split** puts the old text on the left and the new on the right. Each side scrolls on its own
  sideways, and both move together up and down.
- **Context** is the number of unchanged lines around a change: 0, 1, 3 (the default), 5, 10, 25 or all lines. Hunks can be staged with 3 lines of context.
- **Wrap lines** breaks long lines instead of scrolling.
- **New and deleted files** show all their lines as added or removed.
- **Syntax colours.** Keywords, strings, comments, numbers and types of the common languages are coloured in both layouts and in the merge tool, as in the
  *Files* view (*Settings → Appearance → Source files* switches them off). Each hunk is read on its own, so a comment that started before the hunk is
  not known; diffs of more than 20,000 lines and lines of more than 2,000 characters stay plain.

![A picture before and after the change](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/28-diff-picture-before-after.png)

**Pictures.** A PNG, JPEG, GIF or BMP file shows the picture **before and after** with its size in pixels and bytes. Pictures larger than 20 MB, and file
formats Stemma cannot draw (for example WebP, TIFF and SVG), show a note or the text diff.

**Markdown.** The diff of a `.md` file has the tabs **Text** and **Preview** at the bottom; the preview is the rendered document. A link opens in your
browser only when you click it.

**Compare two points.** Right-click a commit, a branch, a remote branch or a tag and open **Compare**: *Pick to compare* remembers it as the first
side; the same menu of another commit, branch or tag then offers *Compare with …*. *Compare with HEAD…* and *Compare with the working tree…* need no
first pick, and with exactly two commits selected *Compare the two selected commits…* is in the menu. A window opens with the **files that differ**
on the left (a click shows the diff of one on the right) and the commits that **only one side has** (*Only in A*, *Only in B*; a double click shows the
commit in the history). **Since they diverged** compares from where the two went apart (what the second side did on its own; the default for branches
and tags), **The two tips** compares the files of one with the files of the other. The window can be moved and resized and keeps its size.

![Two releases compared](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/55-compare.png)

**Open a file.** Right-click a file for *Open with system editor* (the program your system has registered for the type of the file), *Show in file manager*, *Show history of
this file* and *Blame*. For a file of an old commit a read-only copy is opened.

---

[← Reading the history](https://github.com/jbastgen/stemma/wiki/Reading-the-history) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Making a commit →](https://github.com/jbastgen/stemma/wiki/Making-a-commit)
