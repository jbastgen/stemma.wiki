**Files.** The tab **Files** in the side panel shows the tree of the repository as it is in the selected commit (or at HEAD).

![The file tree with a Java file](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/34-files-java-file.png)

Click a file to see it. Source files are shown with **syntax colours** (*Settings → Appearance → Source files*), a Markdown file rendered and a picture as a picture.
Right-click for *Show history of this file* and *Blame*.

**File history.** *Show history of this file* (also for a folder) limits the history to the commits that changed it and **follows renames**. A bar above the list says
so and has a button to take the filter away again. The texts of the rows (subject, author, date, id), of the bar and of the details can be selected with the mouse (drag, or double-click a word) and copied with Ctrl/⌘ + C; a click on a row still selects the row, a drag on any row selects text instead (a text that is too long for its column ends with “…”, and the copy has all of it). A redraw of the list, for example when new commits arrive, takes the selection away.

![The history of one file](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/38-file-history.png)

**Blame.** The **Blame** switch above a file shows who changed which block of lines: the short commit id, the author and the date, and a colour bar (the newer, the warmer).

![Blame](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/39-blame.png)

A click on the gutter selects that commit in the history. The menu of a line offers **Blame the parent** (the version before that commit) and **Back**. Options:
**Ignore white space** and the revisions of `.git-blame-ignore-revs`. Files over 1 MB or 20,000 lines are not blamed.

**Moved and copied lines.** A line that was moved shows the commit that moved it. The choice above the lines shows the commit that really wrote it instead:

- **As changed**: the commit that put the line where it is (the default).
- **Moved lines**: also finds lines that were moved or copied within the file.
- **Moved and copied lines**: also finds lines from other files that were changed in the same commit.
- **Copied from any file (slow)**: also finds lines from files that did not change, for example when a new file began as a copy of another one. In a large
  repository this can take minutes; **Cancel** goes back to *As changed*.

The tool tip at the left of a line says where the line was then: the line number and, if it came from another file, that file. **Blame the version before …** goes on
in that file. Git does not follow very short lines (fewer than about 20 letters and digits within a file, 40 from another file), because they look alike everywhere.
The choice holds for all files until Stemma ends. It needs the system Git (*Settings → Git*); with the built-in Git it is grey.

---

[← Git Flow](https://github.com/jbastgen/stemma/wiki/Git-Flow) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Overview and statistics →](https://github.com/jbastgen/stemma/wiki/Overview-and-statistics)
