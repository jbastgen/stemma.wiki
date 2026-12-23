Open a repository. The first view is **History**.

![History with a selected commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/23-history-commit-selected.png)

- **The graph.** Every commit is a dot; lines connect it with its parents. Branch names and tags are chips next to the message (the branch you are on is
  filled). Every kind of branch has its colour: **main** and **master** red, **develop** black (grey in the dark
  theme), **feature/** branches shades of blue and green, **release/** purple and **hotfix/** yellow; a branch keeps its shade. A merged branch that was
  deleted is recognised by the message of its merge. Change the colours, or remove the rules, in *Settings → Appearance → Graph colours*.
- **The first row** is the **working tree**: the changes you have not committed yet.
- **Arranging the columns.** **Right-click the column titles** to choose which columns are shown, and **drag a title** to another place to move its
  column. The graph always stays at the left. *Reset columns* in that menu goes back to the default. Your arrangement is remembered, also after a
  restart, and applies to every repository. The tables on the *Overview* work the same way.
- **How big was a commit?** Two more columns are **off at first**; switch them on with a right-click on the column titles. **Changed files** shows how
  many files the commit added in green, modified in grey and deleted in red (*+2 / 5 / −1*; the tooltip says it in words), **Lines changed** the lines it added in green and removed in
  red (*+172 / −29*). A merge is compared with its first parent, as in its details; a renamed file counts as one deleted and one added; a binary file has no lines. The numbers
  are read only while their column is displayed and only for the commits on screen, so they appear a moment after you scroll. In a narrow window these columns
  are left out together with the short id, and nothing is counted.
- **The note column** marks the commits that have a Git note (see *Git notes* below).
- **The columns** show the author, the **date with the time** of the commit (*Today 13:48*, *Yesterday 09:05*, *Nov 14 17:30*, *Nov 14, 2025 08:00*) and the short id.
- **Select a commit** to see its changed files and its details below: the full message, the author (with picture if you switched them on), the id, the
  parents and the labels. Click a file to see its diff ([section 5](https://github.com/jbastgen/stemma/wiki/Looking-at-changes)).
- **Select several commits** with **Ctrl-click** (single) and **Shift-click** (range). Stemma then shows all their messages and the **combined changes**.
- **Filter.** Type into the filter field of the toolbar to find commits by text, author or id; `label:bugfix` finds a label ([section 15](https://github.com/jbastgen/stemma/wiki/Labels-users-and-author-pictures)).
  `changes:parseConfig` finds the commits whose changes added or removed that text (Git's pickaxe, `git log -S`; the case counts).
- **Search in files.** *Repository → Search in files…* (Shift+Ctrl/Cmd+F) finds a text in the files of the selected commit (or HEAD), as you type;
  a double click opens the file in the *Files* view.
- **Side panel.** A click on a branch selects its latest commit in the history, a double-click **checks the branch out**; the context menu of a branch, a tag or a
  remote starts with its name and offers what fits: switch, merge, rebase, rename, delete, push, reset, open on the web.
- **Right-click a commit** (its menu starts with the short id and the subject of the commit) for what can be done with it: cherry-pick, revert, reset the branch to it, squash the last commits, amend the last one, open on the
  web, generate a changelog, and the AI entries.

**Git notes.** A note is a text attached to a commit without changing the commit: a review remark, a ticket number, a test result. A column
of the history marks the commits that have one; a click on the mark opens the note. The **notes panel** is the narrow strip at the right of the
window: click it and the panel slides in from the right, click the arrow or the cross and it slides out again. Drag its left edge to make it
wider.

![The notes panel with the note of a commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/54-notes-panel.png)

- The panel shows the note of the selected commit. A note that looks like **Markdown** is shown formatted; *Edit* switches to the text.
- Write or change the text and press **Save** (or **Ctrl+S** / **⌘S**): the note is committed to the notes of the repository. Saving an empty
  text removes the note. With **Push the note** ticked, saving also sends the notes to the remote of the branch.
- **Namespace** chooses between several kinds of notes (`refs/notes/commits` is the usual one). Type a new name to start another one.
- An unsaved text stays with its commit while the repository is open.
- *Add note…* and *Show note* are in the menu of a commit, and the filter field finds commits by the text of their notes too.
- **Sharing.** Git does not transfer notes by itself. Stemma fetches and merges them with *Fetch* and *Pull* and sends them with *Push*, including
  notes written earlier with other tools; when two people changed the same note, both texts are kept. A new clone gets them with its first fetch.
  Amending, squashing and rebasing take the notes along; cherry-picking and reverting do not.
- Switch notes off under *Settings → General → Git notes*, or for one repository under *Repository settings → Notes*; the sharing has its own
  switch in the settings. A note larger than 1 MiB, or one that is not text, can only be read.

The history follows changes made outside Stemma (a commit in a terminal, a checkout, a pull). With *Settings → General → Refresh when files change* on, you
do not have to press anything.

---

[← The library](https://github.com/jbastgen/stemma/wiki/The-library) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Looking at changes →](https://github.com/jbastgen/stemma/wiki/Looking-at-changes)
