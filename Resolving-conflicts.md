A merge, rebase, cherry-pick or revert that cannot be done on its own leaves the files with conflicts marked **U**. Open the merge tool with **Resolve…** in the banner
or from the menu of the file.

- Stemma's own **three-way merge tool** shows *base*, *ours*, *theirs* and the result. Choose a side for each conflicting block, or edit the result, then mark the file
  as resolved and stage it. Move the window by its title bar and drag its edges or corners to change the size; Stemma remembers the size.
- You can use your own tool instead, in *Settings → Merge tool* (`$BASE`, `$LOCAL`, `$REMOTE`, `$MERGED`). If the tool ends cleanly and no conflict markers are left, the
  file is marked as resolved.
- **Resolve with AI** (optional) proposes a result; nothing is applied until you accept it.

When every file is resolved, press **Continue** in the banner (or **Commit** for a merge). **Abort** goes back to where you were.

**Solve a conflict once** (with the system Git). Switch on *Repository settings → Conflicts → Remember how I resolve conflicts*. Git then records your
solution and fills it in when the same conflict appears again, for example in a repeated rebase. Such a file says **Resolved from memory** and stays
unstaged: look at it and press **Accept**. Its menu has *Show the conflict again* and *Forget the remembered resolution*; the settings page has
*Forget all resolutions*.

---

[← Combining and rewriting history](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Stash →](https://github.com/jbastgen/stemma/wiki/Stash)
