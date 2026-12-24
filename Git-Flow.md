**On this page:** [Set up Git Flow](#set-up-git-flow) · [Start and finish](#start-and-finish) · [Defaults and the hint](#defaults-and-the-hint)

Git Flow is a branching model with a production branch (`main`), a development branch (`develop`), and short-lived branches for **features**, **releases** and **hotfixes**:

![The branches of Git Flow](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/git-flow.svg)

- **main** holds only what was released. Every release has a tag there.
- **develop** collects what goes into the next release.
- **feature/…** begins at `develop` and goes back there when the feature is done.
- **release/…** begins at `develop`, gets the last corrections, and goes to `main` and `develop`.
- **hotfix/…** begins at `main` for something urgent, and goes to `main` and `develop`.

Git Flow suits software with versions, such as an application people install. For a website that is published many times a day, a single `main` with short feature branches is often
simpler.

> **Learn more:** [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/), the article by Vincent Driessen that started it, with a note on when to choose
> something else · [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (Atlassian)

## Set up Git Flow

The **Git Flow** button opens a menu. In a repository without Git Flow it has one entry, **Set up Git Flow…**, which starts the wizard:

![The Git Flow wizard](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/47-git-flow-wizard.png)

It asks for the production and the development branch (the latter is created if it does not exist), the prefixes (`feature/`, `release/`, `hotfix/`, `support/`) and the version tag prefix
(`v`), and shows what will be written before you press the button. If a set-up is missing or half done, the wizard offers to complete it. Later, **Change Git Flow set-up…** at the bottom of the menu
opens the wizard again.

Stemma reads and writes the same configuration as the `git flow` command, so you can use both.

## Start and finish

![The Git Flow menu](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-menu-git-flow.png)

| Action | What Stemma does |
|--------|------------------|
| Start feature | creates `feature/<name>` from `develop` and switches to it |
| Finish feature | merges it into `develop` (`--no-ff`) and deletes it; optionally squashes the commits |
| Start release | creates `release/<version>` from `develop` |
| Finish release | merges into `main`, tags it (`v<version>`), merges back into `develop`, deletes the branch |
| Start / finish hotfix | the same from and to `main`, and a release branch if one is open |
| Start support branch | creates `support/<version>` from a release you choose (a tag on `main`), to keep an older version alive; it is not merged back and has no finish |

If a conflict stops a finish, resolve it and finish again: Stemma resumes where it stopped.

## Defaults and the hint

*Settings → Git → Git Flow* has

- the names a new set-up starts with (development branch, the prefixes of features, releases, hotfixes and support branches, the version-tag prefix);
- whether the *Create repository* dialog sets Git Flow up by default;
- whether Stemma offers the set-up for a repository that has a development branch and `feature/`, `release/` or `hotfix/` branches but no Git Flow configuration. Such a repository shows a hint
  at the top of the side panel with **Set up…** and **Not for this repository** (remembered in the repository).

---

[← Stash](https://github.com/jbastgen/stemma/wiki/Stash) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Files, file history and blame →](https://github.com/jbastgen/stemma/wiki/Files-file-history-and-blame)
