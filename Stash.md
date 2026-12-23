A stash puts your uncommitted changes aside, for example to switch branches. **Stash** (toolbar, commit form or *Repository → Stash*) opens a dialog:

- a **Message**, so you know later what is in it;
- **Include untracked files** (on by default);
- with the **system Git**: **Keep the staged changes in the index** and **Only the selected files** (the files ticked in the commit panel). The built-in Git cannot do these two
  and says so.

Stashes are listed in the side panel with their **age**. A click opens one with its files and changes. The buttons **Apply** (keep the stash), **Apply and remove (pop)**,
**Create branch…** and **Drop…** are there and in the context menu. If applying conflicts, the stash stays in place.

---

[← Resolving conflicts](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Git Flow →](https://github.com/jbastgen/stemma/wiki/Git-Flow)
