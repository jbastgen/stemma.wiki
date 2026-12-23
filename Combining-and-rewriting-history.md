**Merge.** Switch to the branch that should receive the changes, press **Merge** and choose the other branch. Stemma makes a fast-forward if it can, else a merge
commit; the message can be edited. A merge that stops on conflicts stays *in progress*: a banner offers **Resolve…**, **Continue** (commit) and **Abort**.

![Merge a branch](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/41-repository-merge.png)

**Rebase.** Right-click a branch and choose **Rebase … onto …** to replay your commits on top of another branch. You need a clean working tree. On a conflict, a banner offers
**Resolve…**, **Continue**, **Skip commit** and **Abort**.

**Interactive rebase.** Right-click the oldest commit you want to change and choose the interactive rebase of the last commits. Choose for each commit
**Pick**, **Reword**, **Squash**, **Fixup** or **Drop**, move commits with the arrows, and press **Start rebase**.

![Interactive rebase](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/48-interactive-rebase.png)

**Squash.** *Squash the last N commits into one…* in the menu of a commit combines them with a message made from theirs.

**Cherry-pick.** Select one or several commits and choose **Cherry-pick onto *branch*…**. They are copied on top of the current branch, oldest first, with author, date and
message kept. Options: add the line `(cherry picked from commit …)`, **copy the labels**, or apply a single commit to the working tree only. A merge commit asks
which parent's side to use. If a commit does not apply cleanly the series stops; resolve the conflicts and choose **Continue cherry-pick**, **Skip commit** or **Abort**.

**Revert.** **Revert commit…** (or *Revert N commits…* for a selection) makes a new commit that undoes each selected one, newest first, with the message `Revert "…"`. A
conflict is handled like in a cherry-pick.

**Reset.** *Reset *branch* to here…* in the menu of a commit moves the branch to it. The dialog explains the three kinds in plain words:

| Choice | What happens |
|--------|--------------|
| Keep all changes | the commits after it become staged changes |
| Keep changes, unstage them | the default: the changes stay in your files, not staged |
| Throw away all changes | also your files go back; Stemma shows how many commits and files are lost, asks once more and first makes a backup |

Every reset first makes a backup (*Settings → Git → Confirmations → Keep a backup before a reset or a discard*), and the toast has an **Undo**
that brings everything back from it: the branch where it was, and the files of a hard reset.

**Undo and the reflog.** *Repository → Undo last action…* takes back the last commit, amend, merge, pull, rebase, reset, cherry-pick or revert of the
current branch: the branch goes back to where it was before, after a question. Your local changes stay; if one of them would be overwritten, nothing is done
(Git's `reset --keep`). It is offered only while the branch is still where that action left it. *Repository → History → Show reflog…* lists every move of HEAD, newest
first, with the action in words, the old and new commit and the time; a double click shows the commit in the history, and the context menu has *New branch
here…* and *Reset … to here…*, which bring back a commit that no branch shows any more.

**What did a rebase change?** (with the system Git) When a branch was rebased, amended or force-pushed, Stemma compares the two versions commit by
commit: in the reflog, *Compare this version with the current one…*; in the menu of a commit, branch or tag, **Compare → Compare as two versions
with HEAD…**; in the menu of a remote branch, **What did its last update change?…**; and **Compare** next to a backup. The window marks every commit as
*same*, *changed*, *only before* or *only after*, and a selected one is shown before and after, side by side. **Commits since** says where the two
versions start (the upstream or the main branch is preselected, or their common ancestor). **Match loosely** pairs commits that changed a lot, for
example one whose conflict you solved.

**Remove something from the whole history** (with the system Git). *Repository → History → Remove from history…* takes files or folders, a password or key, or
an author's old name and e-mail address out of **every commit**. It uses `git filter-repo`, the tool Git recommends, which is not part of Git: install
it yourself (`brew install git-filter-repo` or `pip install git-filter-repo`); Stemma never installs it.

1. Choose what to do and press **Preview**: the commits and files concerned are listed.
2. Press **Create the rewritten copy**. Stemma copies the repository into a new folder next to it and rewrites the copy. **Your repository stays as it
   is.** Labels and notes follow the new commits.
3. Look at the copy (**Open the copy**). If you want the server to have the new history, press **Push to …** twice. The window names what is
   overwritten; a branch that has newer commits on the server is left alone.

A password or key that was ever pushed **must still be changed**: other clones, forks and pull requests on the server keep the old commits. The copy
does not have stashes, uncommitted changes, hooks or branches that exist only on a server, and signatures of commits and tags are lost.

**Bisect** (with the system Git): to find the commit that broke something, right-click a commit where it still worked and choose **Bisect: …
is good, find what broke …**. Stemma checks out a commit halfway; test it and press **Good** or **Bad** in the banner above the history (**Skip**
when it cannot be tested). After a few steps it names the first bad commit; **Stop and show it** goes back to your branch and selects that commit.
**Stop** ends the search at any time.

**Patches.** *Save as patch…* in the menu of a commit (or of several selected commits) writes them as one patch file in the format of
`git format-patch`, oldest first. *Repository → History → Apply patch…* applies a patch file to the working tree; with the system Git it can also apply it
**as commits**, with their authors and messages (`git am`). A patch that does not fit changes nothing.

---

[← Working with remotes](https://github.com/jbastgen/stemma/wiki/Working-with-remotes) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Resolving conflicts →](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts)
