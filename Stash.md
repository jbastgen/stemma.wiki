A stash puts your uncommitted changes aside, for example to switch branches.

## Put changes aside

**Stash** (toolbar, commit form or *Repository → Stash*) opens a dialog:

![The stash dialog](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-stash.png)

- a **Message**, so you know later what is in it;
- **Include untracked files** (on by default);
- with the **system Git**: **Keep the staged changes in the index** and **Only the selected files** (the files ticked in the commit panel). The built-in Git cannot do these two and says so.

## Bring them back

Stashes are listed in the side panel with their **age**. A click opens one with its files and changes:

![A stash with its files and changes](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/66-stash.png)

| Button | What it does |
|--------|--------------|
| **Apply** | brings the changes back and keeps the stash |
| **Apply and remove (pop)** | brings the changes back and removes the stash |
| **Create branch…** | starts a branch with the changes |
| **Drop…** | removes the stash |

They are in the context menu too. If applying conflicts, the stash stays in place.

> **Learn more:** [Stashing and cleaning](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning) (Pro Git) · [git stash](https://git-scm.com/docs/git-stash)

---

[← Resolving conflicts](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Git Flow →](https://github.com/jbastgen/stemma/wiki/Git-Flow)
