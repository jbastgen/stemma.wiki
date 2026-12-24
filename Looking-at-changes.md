**On this page:** [The bar of the diff](#the-bar-of-the-diff) · [Compare pictures](#compare-pictures) · [Markdown files](#markdown-files) · [Compare two points](#compare-two-points) · [Open a file](#open-a-file)

Click a changed file (below the history) to open its **diff**. **History** (top left) goes back.

![A unified diff](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/25-diff-java-unified.png)

## The bar of the diff

The bar at the top shows the file, the comparison (for example `593c220 → 321e31f`), the number of added and removed lines, and:

- **Unified** or **Split**. Unified shows the old and the new line in one column, Split puts the old text on the left and the new on the right. Each side scrolls on its own
  sideways, and both move together up and down.
- **Context**: the number of unchanged lines around a change: 0, 1, 3 (the default), 5, 10, 25 or all lines. Hunks can be staged with 3 lines of context.
- **Wrap lines** breaks long lines instead of scrolling.
- **Arrows** to the previous and next file.

![The same change side by side](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/26-diff-java-split.png)

New and deleted files show all their lines as added or removed.

**Syntax colours.** Keywords, strings, comments, numbers and types of the common languages are coloured in both layouts and in the merge tool (*Settings → Appearance → Source
files* switches them off). Each hunk is read on its own, so a comment that started before the hunk is not known. Diffs of more than 20,000 lines and lines of more than 2,000
characters stay plain.

## Compare pictures

A PNG, JPEG, GIF or BMP file shows the picture **before and after** with its size in pixels and bytes:

![A picture before and after the change](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/28-diff-picture-before-after.png)

The bar above the pictures chooses how they are compared:

| Way | What it does |
|-----|--------------|
| **Side by side** | shows both next to each other; they zoom and move together |
| **Swipe** | puts the new picture over the old one with a line between them: the old picture is at its left, the new one at its right. Drag the line, or move it with the arrow keys |
| **Overlay** | lays the new picture over the old one; the slider between *Before* and *After* sets how much of it is seen |
| **Difference** | marks the changed pixels in pink, on a faint grey picture of what is the same, and says how many there are. A small change of the colour is paler than a large one |

![The old and the new picture with the swipe line between them](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/58-diff-picture-swipe.png)

![Overlay: both pictures at once](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-picture-overlay.png)

![Difference: what changed, in pink](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-picture-difference.png)

**Zoom.** **Fit** shows the whole picture (a small one is not enlarged), **100 %** its own size, and the plus and minus buttons go in steps up to 3200 %, where every pixel stays
a sharp square. Ctrl with the mouse wheel and a pinch on the touchpad zoom as well. Drag the picture to move it, or use the wheel. With the keyboard, once the picture has the
focus: `+` and `-` zoom, `0` fits, `1` is 100 %, the arrow keys move.

**Good to know**

- Pictures of different size are aligned at the top left. An added or deleted picture has only the zoom.
- Your choice is kept for the next picture until you quit Stemma.
- *Difference* is not available for pictures of more than 25 million pixels.
- Pictures larger than 20 MB, and file formats Stemma cannot draw (for example WebP, TIFF and SVG), show a note or the text diff.

## Markdown files

The diff of a `.md` file has the tabs **Text** and **Preview** at the bottom; the preview is the rendered document. A link opens in your browser only when you click it.

![The diff of a Markdown file](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/32-diff-markdown.png)

## Compare two points

You can compare any two commits, branches or tags. A window opens with the **files that differ** on the left (a click shows the diff of one on the right) and the commits that
**only one side has** (*Only in A*, *Only in B*; a double-click shows the commit in the history).

![Two releases compared](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/55-compare.png)

**Open it.** Right-click a commit, a branch, a remote branch or a tag and open **Compare**:

- *Pick to compare* remembers it as the first side. The same menu of another commit, branch or tag then offers *Compare with …*.
- *Compare with HEAD…* and *Compare with the working tree…* need no first pick.
- With exactly two commits selected, *Compare the two selected commits…* is in the menu.

**Two ways to compare** when both sides have commits of their own:

![Since they diverged, and the two tips](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/compare.svg)

**Since they diverged** compares from where the two went apart; it is the default for branches and tags. **The two tips** compares the files of one with the files of the other.
The window can be moved and resized and keeps its size.

> **Learn more:** these are the three dots and the two dots of [git diff](https://git-scm.com/docs/git-diff)

## Open a file

Right-click a changed file:

![The context menu of a changed file](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-menu-file.png)

*Open with system editor* starts the program your system has registered for the type of the file. For a file of an old commit a read-only copy is opened. *Show in file manager* opens its
folder. *Blame* and *Show history
of this file* are explained in [section 13](https://github.com/jbastgen/stemma/wiki/Files-file-history-and-blame).

---

[← Reading the history](https://github.com/jbastgen/stemma/wiki/Reading-the-history) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Making a commit →](https://github.com/jbastgen/stemma/wiki/Making-a-commit)
