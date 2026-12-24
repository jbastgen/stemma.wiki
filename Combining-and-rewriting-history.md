**On this page:** [Merge](#merge) · [Rebase](#rebase) · [Interactive rebase](#interactive-rebase) · [Cherry-pick and revert](#cherry-pick-and-revert) · [Reset](#reset) · [Undo and the reflog](#undo-and-the-reflog) · [What did a rebase change?](#what-did-a-rebase-change) · [Remove something from the whole history](#remove-something-from-the-whole-history) · [Bisect: find the commit that broke something](#bisect-find-the-commit-that-broke-something) · [Patches](#patches)

| You want to | Use |
|-------------|-----|
| bring a finished branch into another one | [Merge](#merge) |
| put your commits on top of the newest state | [Rebase](#rebase) |
| tidy up your commits before you share them | [Interactive rebase](#interactive-rebase) |
| take over a single commit | [Cherry-pick](#cherry-pick-and-revert) |
| undo a commit that others have already | [Revert](#cherry-pick-and-revert) |
| move a branch back | [Reset](#reset) |
| get something back | [Undo and the reflog](#undo-and-the-reflog) |

**One rule:** rebase, squash, amend and reset replace commits by new ones. Do that with commits only you have. For commits that others work with, use merge and revert.

## Merge

Switch to the branch that should receive the changes, press **Merge** and choose the other branch. Stemma makes a fast-forward if it can, else a merge commit; the message can be edited.

![Before a merge, a fast-forward and a merge commit](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/merge.svg)

![Merge a branch](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/41-repository-merge.png)

A merge that stops on conflicts stays *in progress*: a banner offers **Resolve…**, **Continue** (commit) and **Abort** ([section 10](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts)).

> **Learn more:** [Basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) (Pro Git) · [git merge](https://git-scm.com/docs/git-merge)

## Rebase

A rebase replays your commits on top of another branch. The history becomes a straight line, but the commits are new ones:

![The commits of a branch before and after a rebase](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/rebase.svg)

Right-click a branch and choose **Rebase … onto …**. You need a clean working tree. On a conflict, a banner offers **Resolve…**, **Continue**, **Skip commit** and **Abort**.

> **Learn more:** [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) (Pro Git), also about when not to · [git rebase](https://git-scm.com/docs/git-rebase)

## Interactive rebase

Right-click the oldest commit you want to change and choose the interactive rebase of the last commits. Choose for each commit what happens to it, move commits with the arrows, and press
**Start rebase**.

![Interactive rebase](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/48-interactive-rebase.png)

![What pick, reword, squash, fixup and drop do](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/interactive-rebase.svg)

**Only squash?** *Squash the last N commits into one…* in the menu of a commit combines them with a message made from theirs.

> **Learn more:** [Rewriting history](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) (Pro Git)

## Cherry-pick and revert

Both work on single commits and leave the others alone:

![Cherry-pick copies a commit, revert adds one that undoes another](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/cherry-pick-revert.svg)

**Cherry-pick.** Select one or several commits and choose **Cherry-pick onto …**. They are copied on top of the current branch, oldest first, with author, date and message kept.

![The options of a cherry-pick](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-cherry-pick.png)

- You can add the line `(cherry picked from commit …)`, **copy the labels**, or apply a single commit to the working tree only.
- A merge commit asks which parent's side to use.
- If a commit does not apply cleanly the series stops. Resolve the conflicts and choose **Continue cherry-pick**, **Skip commit** or **Abort**.

**Revert.** **Revert commit…** (or *Revert N commits…* for a selection) makes a new commit that undoes each selected one, newest first, with the message `Revert "…"`. A conflict is handled
like in a cherry-pick.

> **Learn more:** [git cherry-pick](https://git-scm.com/docs/git-cherry-pick) · [git revert](https://git-scm.com/docs/git-revert)

## Reset

*Reset … to here…* in the menu of a commit moves the branch to it. The dialog says how many commits and files are concerned, and explains the three kinds in plain words:

![The question before a reset](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-reset.png)

![The three kinds of reset compared](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/reset.svg)

**Throw away all changes** shows how many commits and files are lost and asks once more.

Every reset first makes a backup (*Settings → Git → Confirmations → Keep a backup before a reset or a discard*), and the toast has an **Undo** that brings everything back from it: the
branch where it was, and the files of a hard reset.

> **Learn more:** [Reset demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified) (Pro Git) · [git reset](https://git-scm.com/docs/git-reset)

## Undo and the reflog

**Undo.** *Repository → Undo last action…* takes back the last commit, amend, merge, pull, rebase, reset, cherry-pick or revert of the current branch: the branch goes back to where it was
before, after a question. Your local changes stay; if one of them would be overwritten, nothing is done (Git's `reset --keep`). It is offered only while the branch is still where that action
left it.

**Reflog.** *Repository → History → Show reflog…* lists every move of HEAD, newest first, with the action in words, the old and new commit and the time:

![The reflog](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/62-reflog.png)

A double-click shows the commit in the history. The context menu has *New branch here…* and *Reset … to here…*, which bring back a commit that no branch shows any more.

> **Learn more:** [git reflog](https://git-scm.com/docs/git-reflog) · [Revision selection](https://git-scm.com/book/en/v2/Git-Tools-Revision-Selection) (Pro Git)

## What did a rebase change?

(With the system Git.) When a branch was rebased, amended or force-pushed, Stemma compares the two versions commit by commit. You find it

- in the reflog: *Compare this version with the current one…*;
- in the menu of a commit, branch or tag: **Compare → Compare as two versions with HEAD…**;
- in the menu of a remote branch: **What did its last update change?…**;
- as **Compare** next to a backup.

The window marks every commit as *same*, *changed*, *only before* or *only after*, and a selected one is shown before and after, side by side.

- **Commits since** says where the two versions start (the upstream or the main branch is preselected, or their common ancestor).
- **Match loosely** pairs commits that changed a lot, for example one whose conflict you solved.

> **Learn more:** [git range-diff](https://git-scm.com/docs/git-range-diff)

## Remove something from the whole history

(With the system Git.) *Repository → History → Remove from history…* takes files or folders, a password or key, or an author's old name and e-mail address out of **every commit**. It uses
`git filter-repo`, the tool Git recommends, which is not part of Git: install it yourself (`brew install git-filter-repo` or `pip install git-filter-repo`); Stemma never installs it.

1. Choose what to do and press **Preview**: the commits and files concerned are listed.
2. Press **Create the rewritten copy**. Stemma copies the repository into a new folder next to it and rewrites the copy. **Your repository stays as it is.** Labels and notes follow the new
   commits.
3. Look at the copy (**Open the copy**). If you want the server to have the new history, press **Push to …** twice. The window names what is overwritten; a branch that has newer commits on
   the server is left alone.

A password or key that was ever pushed **must still be changed**: other clones, forks and pull requests on the server keep the old commits.

The copy does not have stashes, uncommitted changes, hooks or branches that exist only on a server, and signatures of commits and tags are lost.

> **Learn more:** [git filter-repo](https://github.com/newren/git-filter-repo) ·
> [Removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) (GitHub)

## Bisect: find the commit that broke something

(With the system Git.) Every test halves the commits in question, so even a thousand commits need only about ten tests:

![Three steps of a bisect](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/bisect.svg)

1. Right-click a commit where it still worked and choose **Bisect: … is good, find what broke …**. Stemma checks out a commit halfway.
2. Test it and press **Good** or **Bad** in the banner above the history (**Skip** when it cannot be tested).
3. After a few steps Stemma names the first bad commit. **Stop and show it** goes back to your branch and selects that commit.

![A bisect in progress, with the banner above the history](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/67-bisect.png)

**Stop** ends the search at any time.

> **Learn more:** [Debugging with Git](https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git) (Pro Git) · [git bisect](https://git-scm.com/docs/git-bisect)

## Patches

A patch is a commit as a text file, to send by e-mail for example.

- **Write.** *Save as patch…* in the menu of a commit (or of several selected commits) writes them as one patch file in the format of `git format-patch`, oldest first.
- **Apply.** *Repository → History → Apply patch…* applies a patch file to the working tree. With the system Git it can also apply it **as commits**, with their authors and messages
  (`git am`). A patch that does not fit changes nothing.

> **Learn more:** [git format-patch](https://git-scm.com/docs/git-format-patch) · [git am](https://git-scm.com/docs/git-am)

---

[← Working with remotes](https://github.com/jbastgen/stemma/wiki/Working-with-remotes) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Resolving conflicts →](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts)
