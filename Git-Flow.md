Git Flow is a branching model with a production branch (`main`), a development branch (`develop`), and short-lived branches for **features**, **releases** and **hotfixes**.
Stemma reads and writes the same configuration as the `git flow` command, so you can use both.

**Set up.** The **Git Flow** button opens a menu. In a repository without Git Flow it has one entry, **Set up Git Flow…**, which starts the wizard; afterwards the entry
**Change Git Flow set-up…** (at the bottom of the menu) opens it again:

![The Git Flow wizard](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/47-git-flow-wizard.png)

It asks for the production and the development branch (the latter is created if it does not exist), the prefixes (`feature/`, `release/`, `hotfix/`, `support/`) and
the version tag prefix (`v`), and shows what will be written before you press the button. If a set-up is missing or half done, the wizard offers to complete it.

**Use it.** The menu has the entries **Start feature…**, **Finish feature…**, **Start release…**, **Finish release…**, **Start hotfix…**, **Finish hotfix…** and
**Start support branch…**.

| Action | What Stemma does |
|--------|------------------|
| Start feature | creates `feature/<name>` from `develop` and switches to it |
| Finish feature | merges it into `develop` (`--no-ff`) and deletes it; optionally squashes the commits |
| Start release | creates `release/<version>` from `develop` |
| Finish release | merges into `main`, tags it (`v<version>`), merges back into `develop`, deletes the branch |
| Start / finish hotfix | the same from and to `main`, and a release branch if one is open |
| Start support branch | creates `support/<version>` from a release you choose (a tag on `main`), to keep an older version alive; it is not merged back and has no finish |

If a conflict stops a finish, resolve it and finish again: Stemma resumes where it stopped.

**Defaults and the hint.** *Settings → Git → Git Flow* has the names a new set-up starts with (development branch, the prefixes of features,
releases, hotfixes and support branches, the version-tag prefix), whether the *Create repository* dialog sets Git Flow up by default, and whether
Stemma offers the set-up for a repository that has a development branch and `feature/`, `release/` or `hotfix/` branches but no Git Flow
configuration: such a repository shows a hint at the top of the side panel with **Set up…** and **Not for this repository** (remembered in the
repository).

---

[← Stash](https://github.com/jbastgen/stemma/wiki/Stash) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Files, file history and blame →](https://github.com/jbastgen/stemma/wiki/Files-file-history-and-blame)
