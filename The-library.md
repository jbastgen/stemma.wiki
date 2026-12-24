**On this page:** [Use the library](#use-the-library) · [Open a repository](#open-a-repository) · [Create a repository](#create-a-repository) · [Clone a repository](#clone-a-repository) · [Clone several repositories at once](#clone-several-repositories-at-once) · [Open a folder with many repositories](#open-a-folder-with-many-repositories)

The first tab lists every repository you have added.

![The library as cards](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/02-library-cards-light.png)

A card shows the branch, how many commits you are ahead and behind, the changed files and the last change:

![Two cards of the library](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-library-card.png)

## Use the library

- **Open.** Click a card or a launcher row to open the repository in a tab. In the list layout a click shows the preview and a double-click opens it.
- **Find.** The search field filters by name and path.
- **Order.** The repository you **used last is at the top**: opening one, or going back to its tab, moves it there.
- **Remove.** Removing a repository from the library does not touch the folder on your disk.

The layout can be changed in *Settings → Appearance → Library*:

| Layout | What it is |
|--------|------------|
| Cards | a tile per repository with the branch, ahead/behind, changed files and last change |
| List | a list on the left and a preview of the selected repository |
| Launcher | the ways to add a repository on the left, and one compact row per repository on the right, to open them quickly |

![The library as a list with a preview](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/05-library-list-light.png)

![The library as a launcher, in the dark theme](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/04-library-launcher-dark.png)

## Open a repository

*Repository → Open…* (**Ctrl+O**) chooses a folder. A Git repository is opened, any other folder is [searched for repositories](#open-a-folder-with-many-repositories). You
can also **drag a folder** from the file manager onto the library.

## Create a repository

*Repository → New…* (**Ctrl+Shift+N**) asks for the **name**, the **location**, the **default branch** (`main`) and whether to **use Git Flow** at once, and shows the full
path of the new folder.

![Create a repository](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/10-create-repository.png)

The buttons **Open**, **Create** and **Clone** at the top right of the library do the same as the menu.

## Clone a repository

*Repository → Clone…* (**Ctrl+Shift+C**) copies a repository from a web or SSH address into a folder you choose.

![The clone dialog with the options for large repositories](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-clone.png)

For a large repository the dialog has three options:

| Option | What you get | Git calls it |
|--------|--------------|--------------|
| **Only the last commits** | that many commits, without the older history | shallow clone |
| **Download the contents of old files only when they are needed** | all commits; old file contents arrive when you look at them | partial clone |
| **Only these folders** | the named folders and the files at the top level, separated by spaces or commas | sparse checkout |

The last two need the system Git (*Settings → Git*); with the built-in Git the dialog shows only the first.

**Change it later.** *Repository → Tools → Partial copy…* fetches more commits or the whole history of a shallow clone (of the branches that were cloned). With the system
Git it also sets the folders, one per line (empty: all of them). Changed files in a folder that is left out stay where they are, and a mistyped folder is refused.

> **Learn more:** [git clone](https://git-scm.com/docs/git-clone) · [partial clone](https://git-scm.com/docs/partial-clone) ·
> [sparse checkout](https://git-scm.com/docs/git-sparse-checkout)

## Clone several repositories at once

*Repository → Clone list…* (also **Clone list…** in the library) takes a list of addresses, one per line, and the folder they go into. Each repository gets a folder of its
own there.

![A list of addresses, and what will be done with each](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-clone-list.png)

- Before you start, the window shows for every line where it goes, or why it is left out: not a repository address, listed twice, or the folder exists and is not empty.
- Empty lines and lines that start with `#` are skipped, and a leading `git clone` or list marker is ignored.
- The repositories are cloned one after the other with the full history. A failure does not stop the others, and **Cancel** stops after the current one.
- They are added to the library without opening tabs.

## Open a folder with many repositories

When the folder you choose with *Open…* is not a repository itself, Stemma searches all its subfolders. A small window counts what it finds and has **Cancel**. Then a list
shows every repository by its path below the folder:

1. Tick the ones you want; **All** and **None** tick or untick them all. A repository that is in the library already is marked *already in the library* and not ticked.
2. **Open N repositories** adds the ticked ones to the library and opens a tab for each.

The search does not go into a repository it found, and skips `.git` and `node_modules` folders, folders it cannot read and symbolic links.

**Dropped folders** are searched in the same way. You can drop several at once and get one list. The home folder and the root of a disk are not searched. When no repository
is found, a folder that is not a repository yet is offered for initialisation; with several dropped folders, a plain folder that finds nothing is skipped when the others do
find repositories.

---

[← The window](https://github.com/jbastgen/stemma/wiki/The-window) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Reading the history →](https://github.com/jbastgen/stemma/wiki/Reading-the-history)
