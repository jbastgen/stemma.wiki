**On this page:** [Why there are conflicts](#why-there-are-conflicts) · [The merge tool](#the-merge-tool) · [Your own merge tool](#your-own-merge-tool) · [Solve a conflict once](#solve-a-conflict-once)

## Why there are conflicts

Git compares both sides with their common start. What only one side changed is taken by itself. What both changed differently is a conflict, and you decide:

![Base, ours and theirs, and the result](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/three-way-merge.svg)

A merge, rebase, cherry-pick or revert that cannot be done on its own leaves the files with conflicts marked **U**, and a banner says how many there are:

![A merge that stopped with a conflict](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/68-conflict.png)

## The merge tool

Open it with **Resolve…** beside the file, in the banner or in the menu of the file.

![The merge tool with one conflict](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/69-merge-tool.png)

1. **Choose a side** for each conflicting block: yours, theirs, both or the original. What was merged automatically is marked.
2. **Or edit the result** in the lower part.
3. **Mark as resolved** when no conflict is left. The file is staged.

When every file is resolved, press **Continue** in the banner (or **Commit** for a merge). **Abort** goes back to where you were.

- Move the window by its title bar and drag its edges or corners to change the size; Stemma remembers the size.
- **Resolve with AI** (optional) proposes a result; nothing is applied until you accept it.

> **Learn more:** [Advanced merging](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging) (Pro Git)

## Your own merge tool

Choose it in *Settings → Merge tool*. The command can use `$BASE`, `$LOCAL`, `$REMOTE` and `$MERGED`. If the tool ends cleanly and no conflict markers are left, the file is marked as
resolved.

![The settings of the merge tool](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/19-settings-merge-tool.png)

## Solve a conflict once

(With the system Git.) Switch on *Repository settings → Conflicts → Remember how I resolve conflicts*. Git then records your solution and fills it in when the same conflict appears again, for
example in a repeated rebase.

Such a file says **Resolved from memory** and stays unstaged: look at it and press **Accept**. Its menu has *Show the conflict again* and *Forget the remembered resolution*; the settings page
has *Forget all resolutions*.

> **Learn more:** [Rerere](https://git-scm.com/book/en/v2/Git-Tools-Rerere) (Pro Git)

---

[← Combining and rewriting history](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Stash →](https://github.com/jbastgen/stemma/wiki/Stash)
