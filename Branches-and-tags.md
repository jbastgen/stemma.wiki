**Create a branch.** **Branch** (toolbar, or *Repository → New branch…*) asks for a name and the starting point and switches to the new branch.

![Create a branch](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/40-repository-branch.png)

**A branch without history.** Under *History* the same dialog can start a branch whose first commit has no parent, for example for published web
pages: **keep the files** (they are staged, ready for that first commit) or **no files** (tracked files are removed from the folder; this needs a
working tree without changes). Until you commit, a line above the history says that the branch has no commit yet. Switch the choice off under
*Settings → Git → History tools*.

**Work with branches.** The side panel lists the local branches (folders such as `feature/` group the names). Right-click a branch; the menu starts with the name of the branch, so its entries do not repeat it:

- **Switch to this branch** (a double-click does the same). Changes that are not committed come along when they do not conflict.
- **Merge … into …** ([section 9](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history)).
- **Rebase … onto …**.
- **Rename branch…** (also on the remote, if you want).
- **Delete branch…** (a branch that has not been merged is named in the question).
- A remote-tracking branch can be **checked out** as a local branch.

**Tags.** **Tag** creates a tag on the selected commit: lightweight, or annotated with a message. In the side panel a tag's menu can **push** it to a remote, **delete**
it (also on the remote) and **reset** the branch to it. **Push all tags** is in the menu of the **Push** button. *Check which tags are on origin* asks the remote once
and marks the tags that exist only on your computer with *local only*.

**Signed tags** (with the system Git). When signing is set up as for commits (see *Sign-off and signature* above), **Create tag**, *Finish release…* and *Finish hotfix…* have
the box **Sign this tag**. It is ticked by itself when `tag.gpgsign` is `true` in the Git configuration; unticking it leaves this one tag unsigned. A signed tag always
has a message: without one it gets its own name. The details of a commit then have a line **tag** with the result of the check, in the same words as for a signed
commit; **Bad signature** means that the tag was changed after signing. The built-in Git shows that a tag is signed, but can neither sign nor check it.

---

[← Making a commit](https://github.com/jbastgen/stemma/wiki/Making-a-commit) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Working with remotes →](https://github.com/jbastgen/stemma/wiki/Working-with-remotes)
