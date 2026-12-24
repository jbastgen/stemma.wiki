**On this page:** [Ahead and behind](#ahead-and-behind) · [Fetch](#fetch) · [Pull and push](#pull-and-push) · [A rejected push](#a-rejected-push) · [Sign in to a server](#sign-in-to-a-server) · [Open on the web](#open-on-the-web) · [Pull requests](#pull-requests) · [Review and merge](#review-and-merge) · [Create a pull request](#create-a-pull-request) · [Rights for pull requests](#rights-for-pull-requests) · [Housekeeping](#housekeeping) · [Submodules](#submodules) · [Worktrees](#worktrees) · [Git LFS](#git-lfs)

A remote is a copy of the repository on a server. **Fetch** asks what is new there, **Pull** also brings it into your branch, **Push** sends your commits.

## Ahead and behind

The numbers in the library and the arrows in the history (`↑1 ↓2`) show how many commits you are ahead and behind.

![One commit ahead, two behind, and the result of a pull](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/ahead-behind.svg)

> **Learn more:** [Working with remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) and
> [Remote branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches) (Pro Git)

## Fetch

**Fetch** downloads what is new on a remote. Your branch and your files stay as they are. The message says what came in per remote: *Fetched origin · 3 new commits, 1 new branch*, or
*Everything is up to date*.

The small arrow on the button opens a menu: **Fetch all remotes**, a single remote, and *Fetch settings…*. The button then repeats what you chose last (its tool tip names it).

In *Settings → Git → Fetch* you can choose

- to **prune** deleted remote branches; the first fetch with this on asks once whether it is wanted;
- to **fetch tags** (all tags of the remote, or none);
- to fetch **automatically** every 15 or 30 minutes or every 1, 2 or 4 hours for the open repositories (off by default; it never asks for a password);
- whether the button repeats the last choice.

## Pull and push

**Pull** fetches and integrates the upstream branch; **Push** sends your commits. On the first push of a branch Stemma sets the upstream.

While **Fetch**, **Pull** or **Push** run, a window shows the step, a progress bar and the list of what was done (branches and tags that moved, what the server said). It closes by itself
after a success and stays after a failure; *Hide* closes it earlier.

> **Learn more:** [git fetch](https://git-scm.com/docs/git-fetch) · [git pull](https://git-scm.com/docs/git-pull) · [git push](https://git-scm.com/docs/git-push)

## A rejected push

If the remote has commits you do not have, Stemma explains it and suggests to pull first.

If you have rewritten commits that are already published (after an amend, a rebase or a squash), it offers **Force push (with lease)**. The *lease* means that the remote branch is
overwritten only if it is still where you last fetched it, so nothing somebody else pushed meanwhile can be lost. The question lists the commits that will be lost.

A plain force push is hidden unless you switch it on in *Settings → Git → Push*, and then needs the branch name typed.

## Sign in to a server

For HTTPS you need a user name and a token or password, for SSH a key. Add them as **accounts** in *Settings → Accounts* ([Accounts](https://github.com/jbastgen/stemma/wiki/Settings#accounts)), or
[sign in with the browser](https://github.com/jbastgen/stemma/wiki/Settings#sign-in-with-the-browser). The credentials are kept in an encrypted file with a master password.

Your own credential helpers and the SSH agent keep working. If a push or pull fails because of the sign-in, the message says so.

> **Learn more:** [credential helpers of Git](https://git-scm.com/docs/gitcredentials) ·
> [Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

## Open on the web

*Repository → Remotes → Open remote in browser* and the entries *Open on GitHub* (GitLab, Bitbucket, …) for a commit, a branch or a file open the page of the repository. Right-click a
remote in the side panel for **Copy address**, **Open on …** and **Pull requests on …**. The menu of a branch (local or of a remote) has **New pull request on …**, which opens the page of
the service that starts one.

## Pull requests

A repository with a remote on GitHub (also GitHub Enterprise), GitLab, Bitbucket Cloud, Azure DevOps, Gitea or Forgejo (Codeberg) has a tab **PRs** (GitLab: **MRs**) at the bottom of
the side panel. *Repository → Remotes → Pull requests…* and *List pull requests…* in the menu of a remote lead there too.

![A pull request with its conversation and checks](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/51-pull-request.png)

**The list** shows the **Open**, **Merged** or **Closed** requests of a remote. The search bar above it narrows it by number, title, author or branch (every word must be found; *Load more*
reads further requests). Choose one to read it:

- **Conversation** shows the description and the comments, **Commits** its commits, **Changes** the changed files with their differences and the comments on the lines.
- The commits are fetched into `refs/stemma/…`, so no branch is made. *Check out as pr/12* makes one and switches to it.

**Checks.** The line under the title sums up the checks of the newest commit (builds, tests). Press it for the list, and a check for its page. When checks have failed, *Merge* says so
before the second press. *Reload* asks again.

![The checks of a pull request](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-pr-checks.png)

> **Learn more:** [Pull requests on GitHub](https://docs.github.com/en/pull-requests) · [Merge requests on GitLab](https://docs.gitlab.com/user/project/merge_requests/)

## Review and merge

The **+** beside a line of *Changes* writes a comment on it:

![A comment on a line of a pull request](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/64-pull-request-comment.png)

1. Write your comments. They are kept, *Not sent yet*.
2. Write a summary below, if you like, and press **Comment**, **Approve** or **Request changes**. This sends everything together.

![The buttons to review, merge and close](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-pr-actions.png)

- *Reply* answers a comment at once.
- When the request has got new commits since you wrote a comment, you send it (it stays on the line you saw) or discard it before you approve.
- Comments not sent yet are lost when you close the repository.
- **Merge** as a merge commit, squashed or rebased (what the project allows), **Close request** and **Reopen** ask for a second press.
- Stemma merges only the commit you saw: when somebody pushed meanwhile, you are told to reload. **Ready for review** ends a draft, which cannot be merged before.

Nothing is sent until you press a button, and the line above the buttons says where it goes.

## Create a pull request

**New pull request** offers the branch you have checked out:

1. Choose the target. Title and description are filled in from the commits; with AI set up, *Suggest with AI* proposes them from the commit messages.
2. Leave the box ticked to push the branch first, and tick *draft* if it is not ready.
3. Create the request.

## Rights for pull requests

Reading a public repository needs no sign-in. To write, and for a private repository, add an account with a token for the host (*Settings → Accounts*):

| Service | What the token needs |
|---------|----------------------|
| GitHub (fine-grained token) | *Pull requests: read and write*; *Contents: write* to merge; *Checks* and *Commit statuses: read* to see the checks |
| GitLab | the scope `api` |
| Gitea, Forgejo | *repository* and *issue: read and write*, and *user: read* |
| Azure DevOps | *Code: read, write*, and *Build: read* |
| Bitbucket | an API token with your Atlassian e-mail address as the user name, or an access token of the repository with the user name `x-token-auth` |

Servers of your own can be added in *Settings → Integration → Remotes* (Bitbucket Data Center is not supported).

**Some things depend on the service:**

- Bitbucket cannot reopen a declined request and does not say whether there are conflicts. Requests from a fork cannot be compared or checked out there.
- On Azure DevOps a request from a fork is created in the browser.
- GitLab shows the conversation only to signed-in people.

The tab is shown or hidden with *Settings → General → Use pull requests*, and for one repository in *Repository settings → Pull requests*.

> **Learn more:** [Personal access tokens on GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) ·
> [on GitLab](https://docs.gitlab.com/user/profile/personal_access_tokens/)

## Housekeeping

*Repository → Tools → Housekeeping…* opens a window with four things:

![The housekeeping window](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-housekeeping.png)

- **History**: how much room it takes, and **Optimise** (`git gc`), which packs it into few files. Commits that the reflog still knows stay, so *Undo* goes on working.
- **Check** (`git fsck`, system Git) looks at every object and says in words what is missing or damaged. *Objects that nothing refers to* are harmless leftovers, such as the commits of a
  deleted branch. When something is missing, keep the folder, clone the repository again and take over what exists only in the old one.
- **Bundle**: **Export…** writes all branches and tags with their history to one file. **Import…** takes the branches of such a file over in a folder of their own (`laptop/main`), and the
  tags you do not have yet; nothing of yours is overwritten. A bundle can also be cloned: enter its path as the address.
- **Ignored files**: **Show** lists what the ignore rules leave out, with sizes. Nothing is ticked at first, as the list may hold files with passwords (`.env`). The ticked ones are removed
  for good, or go to the trash with *Settings → Git → Move deleted untracked files to the trash*. Repositories inside an ignored folder are never touched. The question before that is switched
  off in *Settings → Git → Confirmations*.

> **Learn more:** [git gc](https://git-scm.com/docs/git-gc) · [git fsck](https://git-scm.com/docs/git-fsck) · [git bundle](https://git-scm.com/docs/git-bundle)

## Submodules

A submodule is another repository inside yours, held at one exact commit. A repository with submodules has a **Submodules** section in the side panel:

![A submodule in the side panel](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-submodules.png)

It shows each submodule with its commit, or *not cloned*, *other commit* (another commit than the recorded one is checked out) or *conflict*. Its menu clones it or updates it to the
recorded commit, updates all of them, opens it as a repository of its own or in the file manager, and copies its address.

The entries are also in *Repository → Submodules and worktrees*:

| Entry | What it does |
|-------|--------------|
| **Update submodules** | brings all to the recorded commits (`git submodule update --init --recursive`), with a progress window |
| **Update to the newest commit** (all: *Update submodules to the newest commits*) | fetches and checks out the newest commit of the branch the submodule follows; with the system Git |
| **Add submodule…** | asks for the address and a folder (left empty, it gets the name of the repository), clones it and stages the folder and `.gitmodules`: commit them to keep the submodule |
| **Remove submodule…** | takes the folder and its entry in `.gitmodules` out and stages that. Commits made in the submodule stay in `.git/modules` |
| **Empty the folder…** | removes the files only (`git submodule deinit`); *Clone submodule* brings them back |

**About the newest commit.** The branch is the one named as `branch` in `.gitmodules`, else the default branch of its remote. The submodule then shows *other commit*: commit that change to
keep it, or choose *Update to the recorded commit* to go back. Files you changed are kept, and when a submodule has commits that are on no branch, nothing is moved and Stemma names it.

**Good to know**

- An address such as `../library.git` is relative to the one of this repository.
- Removing and emptying refuse when the submodule has changed or new files, unless you tick that they may go.
- The built-in Git cannot add a submodule where an earlier one was removed, nor remove one whose repository lies in its own folder (made by an old Git): it says so, and the system Git can.

> **Learn more:** [Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) (Pro Git) · [git submodule](https://git-scm.com/docs/git-submodule)

## Worktrees

(With the system Git, *Settings → Git*.) A worktree is a second working folder of the same repository with another branch checked out. It is useful when something urgent comes in between:

![One repository, two working folders](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/worktrees.svg)

*Repository → Submodules and worktrees → Add worktree…* (or *Check out in a new worktree…* in the menu of a branch) asks for the branch, new or existing, and the folder, next to the
repository by default. The message offers to open it.

![Add a worktree](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-worktree.png)

A repository with worktrees has a **Worktrees** section in the side panel: a double-click opens one as a repository of its own, the menu shows it in the file manager or removes it (the
branch stays).

- **Move worktree…** moves the folder with everything in it, also changes that are not committed. The new folder must not exist yet. A worktree with submodules cannot be moved.
- **Lock worktree…** keeps it from being moved, removed or cleaned up, by Stemma and by Git, until **Unlock worktree**; a reason is optional. Good for one on a disk that is not always
  connected.
- **Clean up worktrees…** (also in *Repository → Submodules and worktrees*) names the worktrees whose folder is *gone* and lets Git forget them. Their branches stay; locked ones are kept.

> **Learn more:** [git worktree](https://git-scm.com/docs/git-worktree)

## Git LFS

Git LFS (*Large File Storage*) keeps large files on a server of their own and only a small *pointer* in the history. It needs the system Git and the program `git-lfs`.

![A large file: the pointer goes into the history, the content to the LFS server](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/git-lfs.svg)

*Repository → Tools → Git LFS files…* lists the files Git LFS tracks, whether their content is downloaded or only the pointer is there, and who holds a lock on them. Without `git-lfs` the
entry says what is needed.

![The Git LFS window with patterns, files and locks](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/59-git-lfs.png)

- **Track** a pattern such as `*.psd` or `video/**`: it is written to `.gitattributes`, and Git LFS is set up in this repository if it is not. The cross on a pattern ends it.
- **Also convert the files that are committed already** stages those files in their new form, for you to commit; files with changes that are not staged are left alone. Older commits stay as
  they are, so the history does not get smaller.
- **Set up Git LFS** is offered when the filters are missing in this repository; without them Git would store the contents itself. A hook of your own is not replaced: Git LFS then says what
  to add to it.
- **Download contents** gets everything that is only a pointer here; *Download the content* in the menu of a file gets that one.
- **Remove old contents** frees room on this computer: contents of older commits go when they are pushed and the server confirms that it still has them.
- **Locks.** A right click **locks** a file on the server, **unlocks** your own lock, or forces someone else's open (when the server allows it).

The built-in Git has no LFS window, but it uses the filters that are set up when it stages or checks out a file. If it cannot find `git-lfs`, staging such a file fails with a message, and
nothing wrong gets into the history.

> **Learn more:** [Git LFS](https://git-lfs.com/), where you can also download the program

---

[← Branches and tags](https://github.com/jbastgen/stemma/wiki/Branches-and-tags) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Combining and rewriting history →](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history)
