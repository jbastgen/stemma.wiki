**On this page:** [The graph](#the-graph) · [The details of a commit](#the-details-of-a-commit) · [The menu of a commit](#the-menu-of-a-commit) · [Arrange the columns](#arrange-the-columns) · [Find commits](#find-commits) · [Search in files](#search-in-files) · [Git notes](#git-notes) · [Changes from outside](#changes-from-outside)

Open a repository. The first view is **History**. Select a commit to see its changed files and its details below:

![History with a selected commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/23-history-commit-selected.png)

## The graph

Every commit is a dot; lines connect it with its parents. The newest commit is at the top.

![How to read the graph, row by row](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/graph-parts.svg)

In Stemma it looks like this:

![The graph with branches, tags and labels](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-graph.png)

- **The first row** is the **working tree**: the changes you have not committed yet.
- **Names.** Branches and tags are chips next to the message; the branch you are on is filled.
- **Merged branches.** A merged branch that was deleted is recognised by the message of its merge.
- **Colours.** Every kind of branch has its colour, and a branch keeps its shade. Change the colours, or remove the rules, in *Settings → Appearance → Graph colours*.

| Branch | Colour |
|--------|--------|
| `main`, `master` | red |
| `develop` | black (grey in the dark theme) |
| `feature/…` | shades of blue and green |
| `release/…` | purple |
| `hotfix/…` | yellow |

> **Learn more:** [Branches in a nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) (Pro Git)

## The details of a commit

![The changed files and the details of a commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-commit-details.png)

On the left are the changed files with the lines they added and removed; click one to see its [diff](https://github.com/jbastgen/stemma/wiki/Looking-at-changes). On the right are the full message, the labels,
the author (with a picture if you switched them on), the id and the parents.

**Several commits.** Select them with **Ctrl-click** (single) and **Shift-click** (range). Stemma then shows all their messages and the **combined changes**.

## The menu of a commit

Right-click a commit for what can be done with it. The menu starts with its short id and subject:

![The context menu of a commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-menu-commit.png)

There is more when it fits: *squash the last commits* and *amend* for the newest ones, *generate a changelog* and the AI entries when the AI is on. The actions are explained in
[section 9](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history).

## Arrange the columns

- **Right-click the column titles** to choose which columns are shown.
- **Drag a title** to another place to move its column. The graph always stays at the left.
- *Reset columns* in the menu goes back to the default.

Your arrangement is remembered, also after a restart, and applies to every repository. The tables on the *Overview* work the same way. The date has the time of the commit
(*Today 13:48*, *Yesterday 09:05*, *Nov 14 17:30*, *Nov 14, 2025 08:00*); a mark in the note column shows the commits with a [Git note](#git-notes).

**How big was a commit?** Two more columns are **off at first**, *Changed files* and *Lines changed*:

![The history with the columns for changed files and changed lines](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-columns.png)

- **Changed files**: how many files the commit added (green), modified (grey) and deleted (red). The tooltip says it in words.
- **Lines changed**: the lines it added (green) and removed (red).
- A merge is compared with its first parent, as in its details; a renamed file counts as one deleted and one added; a binary file has no lines.
- The numbers are read only while their column is displayed and only for the commits on screen, so they appear a moment after you scroll. In a narrow window these columns are
  left out together with the short id, and nothing is counted.

## Find commits

Type into the filter field of the toolbar. Here only the commits with the label *feature* are left:

![The history filtered by a label](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-filter.png)

| You type | You find |
|----------|----------|
| `rounding` | commits with this text in the message, the author, the id or the note |
| `label:bugfix` | commits with this [label](https://github.com/jbastgen/stemma/wiki/Labels-users-and-author-pictures#labels) |
| `changes:parseConfig` | commits whose changes added or removed this text (upper and lower case count) |

> **Learn more:** `changes:` is Git's *pickaxe*, the option `-S` of [git log](https://git-scm.com/docs/git-log) ·
> [Viewing the commit history](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) (Pro Git)

## Search in files

*Repository → Search in files…* (**Ctrl+Shift+F**) finds a text in the files of the selected commit (or of the newest one), as you type. A double-click opens the file in the
*Files* view.

![Searching for a word in the files of a commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/63-search-in-files.png)

## Git notes

A note is a text attached to a commit without changing the commit: a review remark, a ticket number, a test result. A mark in the history shows the commits that have one; a
click on the mark opens the note.

![The notes panel with the note of a commit](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/54-notes-panel.png)

**The notes panel** is the narrow strip at the right of the window: click it and the panel slides in, click the arrow or the cross and it slides out again. Drag its left edge
to make it wider.

![The notes panel close up](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-notes.png)

- **Read.** The panel shows the note of the selected commit. A note that looks like **Markdown** is shown formatted; *Edit* switches to the text.
- **Write.** Change the text and press **Save** (or **Ctrl+S**): the note is committed to the notes of the repository. Saving an empty text removes the note. An unsaved text
  stays with its commit while the repository is open.
- **Namespace** chooses between several kinds of notes (`refs/notes/commits` is the usual one). Type a new name to start another one.
- *Add note…* and *Show note* are also in the menu of a commit.

**Share notes.** Git does not transfer notes by itself. Stemma fetches and merges them with *Fetch* and *Pull* and sends them with *Push*, including notes written earlier with
other tools.

- With **Push the note** ticked, saving also sends the notes to the remote of the branch.
- When two people changed the same note, both texts are kept. A new clone gets the notes with its first fetch.
- Amending, squashing and rebasing take the notes along; cherry-picking and reverting do not.

**Switch notes off** under *Settings → General → Git notes*, or for one repository under *Repository settings → Notes*; the sharing has its own switch in the settings. A note
larger than 1 MiB, or one that is not text, can only be read.

> **Learn more:** [git notes](https://git-scm.com/docs/git-notes)

## Changes from outside

The history follows changes made outside Stemma (a commit in a terminal, a checkout, a pull). With *Settings → General → Refresh when files change* on, you do not have to
press anything.

---

[← The library](https://github.com/jbastgen/stemma/wiki/The-library) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Looking at changes →](https://github.com/jbastgen/stemma/wiki/Looking-at-changes)
