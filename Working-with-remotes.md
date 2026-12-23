**Fetch** downloads what is new on a remote. The small arrow on the button opens a menu: **Fetch all remotes**, a single remote, and *Fetch settings…*.
The button then repeats what you chose last (its tool tip names it), and the message says what came in per remote: *Fetched origin · 3 new commits,
1 new branch*, or *Everything is up to date*. *Settings → Git → Fetch* also has **Fetch tags** (all tags of the remote, or none) and the switch for the
repeated choice; the first fetch with **prune** on asks once whether that is wanted.
*Settings → Git → Fetch* can **prune** deleted remote branches and can fetch **automatically** every 15 or 30 minutes or every 1, 2 or 4 hours for the open repositories (off by default; it
never asks for a password).

While **Fetch**, **Pull** or **Push** run, a window shows the step, a progress bar and the list of what was done (branches and tags that moved, what the server said). It closes by itself after a success and stays after a failure; *Hide* closes it earlier.

**Pull** fetches and integrates the upstream branch; **Push** sends your commits. On the first push of a branch Stemma sets the upstream. The numbers in the
library and the arrows in the history (`↑1 ↓2`) show how many commits you are ahead and behind.

**A rejected push.** If the remote has commits you do not have, Stemma explains it and suggests to pull first. If you have rewritten commits that are already
published (after an amend, a rebase or a squash), it offers **Force push (with lease)**. The *lease* means that the remote branch is overwritten only if it
is still where you last fetched it, so nothing somebody else pushed meanwhile can be lost. The question lists the commits that will be lost. A plain force
push is hidden unless you switch it on in *Settings → Git → Push*, and then needs the branch name typed.

**Sign in.** For HTTPS you need a user name and a token or password, for SSH a key. Add them as **accounts** in *Settings → Accounts* ([section 17](https://github.com/jbastgen/stemma/wiki/Settings)). The
credentials are kept in an encrypted file with a master password. Your own credential helpers and the SSH agent keep working. If a push or pull fails
because of the sign-in, the message says so.

**Open on the web.** *Repository → Remotes → Open remote in browser* and the entries *Open on GitHub* (GitLab, Bitbucket, …) for a commit, a branch or a file open the
page of the repository. Right-click a remote in the side panel for **Copy address**, **Open on …** and **Pull requests on …**; the menu of a branch (local or of a
remote) has **New pull request on …**, which opens the page of the service that starts one.

**Pull requests.** A repository with a remote on GitHub (also GitHub Enterprise), GitLab, Bitbucket Cloud, Azure DevOps, Gitea or Forgejo
(Codeberg) has a tab **PRs** (GitLab: **MRs**) at the bottom of the side panel; *Repository → Remotes → Pull requests…* and *List pull requests…* in the menu of a remote lead there too. The list shows the **Open**,
**Merged** or **Closed** requests of a remote, and the search bar above it narrows it by number, title, author or branch (every word must be
found; *Load more* reads further requests). Choose one to read it:

![A pull request with its conversation and checks](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/51-pull-request.png)

- **Conversation** shows the description and the comments, **Commits** its commits, **Changes** the changed files with their differences and the
  comments on the lines. The commits are fetched into `refs/stemma/…`, so no branch is made. *Check out as pr/12* makes one and switches to it.
- **Checks:** the line under the title sums up the checks of the newest commit (builds, tests), for example *Checks: 1 of 5 failed*. Press it for
  the list, and a check for its page. When checks have failed, *Merge* says so before the second press. *Reload* asks again.
- **Review:** the **+** beside a line writes a comment on it. It is kept, *Not sent yet*, until you press **Comment**, **Approve** or **Request
  changes** below; the text there is the summary of the review. *Reply* answers a comment at once. When the request has got new commits since you
  wrote a comment, you send it (it stays on the line you saw) or discard it before you approve. Comments not sent yet are lost when you close the
  repository.

  ![The changes of a pull request](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/52-pull-request-changes.png)
- **Merge** as a merge commit, squashed or rebased (what the project allows), **Close request** and **Reopen** ask for a second press. Stemma merges
  only the commit you saw: when somebody pushed meanwhile, you are told to reload. **Ready for review** ends a draft, which cannot be merged before.

**New pull request** offers the branch you have checked out: choose the target, and title and description are filled in from the commits (with AI
set up, *Suggest with AI* proposes them from the commit messages). The branch is pushed first if you leave that ticked, and the request can be
opened as a draft.

Nothing is sent until you press a button, and the line above the buttons says where it goes. Reading a public repository needs no sign-in; to write,
and for a private repository, add an account with a token for the host (*Settings → Accounts*). On GitHub a fine-grained token needs *Pull requests:
read and write* (and *Contents: write* to merge; *Checks* and *Commit statuses: read* to see the checks), on GitLab the scope `api`, on Gitea and
Forgejo *repository* and *issue: read and write* (and *user: read*), on Azure DevOps *Code: read, write* (and *Build: read*). On Bitbucket use an API
token with your Atlassian e-mail address as the user name, or an access token of the repository with the user name `x-token-auth`. Servers of your own can be added in *Settings → Integration →
Remotes* (Bitbucket Data Center is not supported). Some things depend on the service: Bitbucket cannot reopen a declined request and does not say
whether there are conflicts; requests from a fork cannot be compared or checked out there; on Azure DevOps a request from a fork is created in the
browser; GitLab shows the conversation only to signed-in people. The tab is shown or hidden with *Settings → General → Use pull requests*, and for one repository in *Repository settings → Pull requests*.

**Housekeeping.** *Repository → Tools → Housekeeping…* opens a window with four things:

- **History**: how much room it takes, and **Optimise** (`git gc`), which packs it into few files. Commits that the reflog still knows stay, so *Undo* goes on working.
- **Check** (`git fsck`, system Git) looks at every object and says in words what is missing or damaged. *Objects that nothing refers to* are harmless leftovers, such
  as the commits of a deleted branch. When something is missing, keep the folder, clone the repository again and take over what exists only in the old one.
- **Bundle**: **Export…** writes all branches and tags with their history to one file. **Import…** takes the branches of such a file over in a folder of their own
  (`laptop/main`), and the tags you do not have yet; nothing of yours is overwritten. A bundle can also be cloned: enter its path as the address.
- **Ignored files**: **Show** lists what the ignore rules leave out, with sizes. Nothing is ticked at first, as the list may hold files with passwords (`.env`). The ticked
  ones are removed for good, or go to the trash with *Settings → Git → Move deleted untracked files to the trash*. Repositories inside an ignored folder are never touched.
  The question before that is switched off in *Settings → Git → Confirmations*.

**Submodules.** A repository with submodules has a **Submodules** section in the side panel: each submodule with its commit, or *not cloned*,
*other commit* (another commit than the recorded one is checked out) or *conflict*. Its menu clones it or updates it to the recorded commit,
updates all of them, opens it as a repository of its own or in the file manager, and copies its address. *Repository → Submodules and worktrees → Update submodules* does
`git submodule update --init --recursive` with a progress window.

- **Add submodule…** (*Repository → Submodules and worktrees*, or the menu of a submodule) asks for the address and a folder (left empty, it gets the name of the repository), clones it and
  stages the folder and `.gitmodules`: commit them to keep the submodule. An address such as `../library.git` is relative to the one of this repository.
- **Remove submodule…** takes the folder and its entry in `.gitmodules` out and stages that. Commits made in the submodule stay in `.git/modules`.
- **Empty the folder…** (`git submodule deinit`) removes the files only; *Clone submodule* brings them back.

Removing and emptying refuse when the submodule has changed or new files, unless you tick that they may go. The built-in Git cannot add a submodule where an
earlier one was removed, nor remove one whose repository lies in its own folder (made by an old Git): it says so, and the system Git can.

**Worktrees** (with the system Git, *Settings → Git*). A worktree is a second working folder of the same repository with another branch
checked out. *Repository → Submodules and worktrees → Add worktree…* (or *Check out in a new worktree…* in the menu of a branch) asks for the branch, new or existing, and the
folder, next to the repository by default; the message offers to open it. A repository with worktrees has a **Worktrees** section in the side
panel: a double click opens one as a repository of its own, the menu shows it in the file manager or removes it (the branch stays).

**Git LFS** (with the system Git and the `git-lfs` program). *Repository → Tools → Git LFS files…* lists the files Git LFS tracks, whether their content
is downloaded or only the pointer is there, and who holds a lock on them. A right click locks a file on the server, unlocks your own lock, or
forces someone else's open (when the server allows it). Without `git-lfs` the entry says what is needed.

---

[← Branches and tags](https://github.com/jbastgen/stemma/wiki/Branches-and-tags) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Combining and rewriting history →](https://github.com/jbastgen/stemma/wiki/Combining-and-rewriting-history)
