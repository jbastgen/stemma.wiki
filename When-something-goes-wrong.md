**On this page:** [An entry of a menu is grey](#an-entry-of-a-menu-is-grey) · [Stemma is slow or uses a lot of memory](#stemma-is-slow-or-uses-a-lot-of-memory) · [Report a problem](#report-a-problem)

| What you see | What to do |
|--------------|------------|
| A button is disabled or says *Commit or stash your changes first* | Some actions (rebase, switching branches with conflicting changes) need a clean working tree. Commit, or [stash](https://github.com/jbastgen/stemma/wiki/Stash) |
| A push is rejected | Pull first, or use a force push with lease if you rewrote published commits ([section 8](https://github.com/jbastgen/stemma/wiki/Working-with-remotes#a-rejected-push)) |
| *Authentication failed* | Check the account in *Settings → Accounts* and, for GitHub, that the token has the right to write to the repository |
| The view is out of date | Press **Ctrl+R**, or switch on *Refresh when files change* |
| Something does not work with the built-in Git | Try the system Git in *Settings → Git*; some functions, such as stashing selected files, need it |
| You lost work after a reset or discard | Look for the **Undo** in the toast, or in *Repository settings → Backups*; commits are also in the [reflog](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history#undo-and-the-reflog) |

## An entry of a menu is grey

Something it needs is missing. In a context menu, rest the mouse on the entry to read what.

| Entry | Needs |
|-------|-------|
| worktrees, bisect, comparing two versions, Git LFS, removing from the history, the folders of a partial copy | the system Git (*Settings → Git*) |
| *Git LFS files…* | also the program `git-lfs` |
| *Remove from history…* | also `git filter-repo` |

After you have installed a program, use the window of Stemma again: the entry comes back within a minute.

> **Learn more:** [Download Git](https://git-scm.com/downloads/)

## Stemma is slow or uses a lot of memory

Stemma may use up to **half of the memory** of the computer for its data (Java's own default is a quarter), with the collector that pauses least (`-XX:MaxRAMPercentage=50 -XX:+UseG1GC`), and gives
free memory back to the system after a minute without activity. This is plenty for several big repositories at once.

The Overview statistics of a long history are the biggest item. A tab that was not shown for 5 minutes lets go of them (a calculation that is still running is finished first), and they are calculated
again, from the copy on disk, when the tab is shown.

**Change the memory**, for example on a computer shared with other programs. There is no setting in the dialog for it:

- **With the start scripts**, set `STEMMA_OPTS`, e.g. `STEMMA_OPTS="-Xmx3g"` (a limit of 3 GB).
- **The native application** keeps its options in a text file next to its program, section `[JavaOptions]`. Add a line `java-options=-Xmx3g` (a later line wins).

| System | File with the options |
|--------|-----------------------|
| macOS | `Stemma.app/Contents/app/Stemma.cfg` |
| Windows | `Stemma\app\Stemma.cfg` |
| Linux | `Stemma/lib/app/Stemma.cfg` |

Another garbage collector needs `-XX:-UseG1GC` before it (for example `-XX:-UseG1GC -XX:+UseZGC`), otherwise Java stops with "Multiple garbage collectors selected".

## Report a problem

Use *About → System → Copy to clipboard* and the log, and open an issue on [GitHub](https://github.com/jbastgen/stemma/issues). The system page contains no repository names, only the folders of the
configuration and the logs.

---

[← Keyboard shortcuts](https://github.com/jbastgen/stemma/wiki/Keyboard-shortcuts) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide)
