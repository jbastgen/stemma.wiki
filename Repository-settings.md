The **Settings** button of the toolbar (or *Repository → Repository settings…*) is for one repository.

![Repository settings](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/42-repository-reposettings.png)

| Page | What you can do |
|------|-----------------|
| **Remotes** | add, edit, rename and remove remotes |
| **Ignore rules** | edit `.gitignore` and `.git/info/exclude` |
| **Attributes** | edit `.gitattributes`, `.git/info/attributes` or your own attributes file for all repositories ([below](#attributes)) |
| **Git configuration** | change the Git configuration of this repository or of all your repositories ([below](#git-configuration)) |
| **Conflicts** | remember how conflicts are resolved, or forget it all ([section 10](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts#solve-a-conflict-once)) |
| **Author & access** | the name, e-mail address and account used for this repository |
| **Logo** | see the logo Stemma found, **Choose file…**, or **Search automatically** |
| **Shared files** | whether Stemma keeps a copy of the label index (`.stemma/labels.index`) and of the user mapping (`.stemma/users.tsv`, `.stemma/.mailmap`) in this repository, and whether it manages the `.mailmap` in the root |
| **Pull requests** | whether the side panel of this repository has the tab of the pull and merge requests |
| **Notes** | whether the history marks commits with Git notes and offers the notes panel for this repository ([section 4](https://github.com/jbastgen/stemma/wiki/Reading-the-history#git-notes)) |
| **Backups** | the backups made before a reset and a discard: restore or delete them (they are removed after 30 days) |

For *Shared files*, *Pull requests* and *Notes*, **Default** follows the settings of Stemma, **Yes** or **No** decides for this repository.

![Another author and account for one repository](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/44-repository-settings-author-access.png)

![The backups of a repository](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/46-repository-settings-backups.png)

## Attributes

Attributes tell Git how to treat files: their line endings, how to compare and merge them, which ones Git LFS keeps.

![The rules of the attributes files](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/56-repository-settings-attributes.png)

**Choose which file you edit:**

| Choice | File |
|--------|------|
| **Shared** | `.gitattributes`, commit it like any file |
| **This computer** | `.git/info/attributes` |
| **All my repositories** | the file `core.attributesFile` names |

**Each rule is a row** with the pattern and, to pick from, the kind of content (automatic, text, binary), the line endings (LF, CRLF) and *Extras*: do not show a diff, merge by keeping both
sides, leave out of archives, store with Git LFS. A rule with other attributes is shown as it is, with *Edit as text*; **Text** shows the whole file. Comments and lines you do not touch stay
exactly as they were.

- **Try a file** shows which attributes Git gives a path.
- **Apply line endings to committed files** stages the files whose line endings change, for you to check and commit.

> **Learn more:** [gitattributes](https://git-scm.com/docs/gitattributes)

## Git configuration

Choose **This repository** or **All my repositories**.

- **Common** has name, e-mail, line endings, pull, push, fetch, merge and rebase settings, your ignore file and aliases; each says which value is in effect and where it comes from.
- **All entries** is a table of every key, value, scope and file, with a search; click a row to change or remove it. A key with several values takes one value per line. Values from included
  files are shown but not changed.

**Safety.** Keys that make Git run a program need a second press (*Set anyway*). Before the global file is changed, a copy is put into the `backups` folder of Stemma's configuration. Nothing is
written until you press **Save**.

The pages *Attributes* and *Git configuration* can be switched off under *Settings → Git → Editors*. The history tools (branches without history, remembered resolutions, comparing two versions,
removing from the whole history) have their switches under *Settings → Git → History tools*.

> **Learn more:** [git config](https://git-scm.com/docs/git-config) with the list of all keys

---

[← Settings](https://github.com/jbastgen/stemma/wiki/Settings) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Teams and companies →](https://github.com/jbastgen/stemma/wiki/Teams-and-companies)
