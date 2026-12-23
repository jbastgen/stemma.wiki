The first tab lists every repository you have added.

![The library as cards](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/02-library-cards-light.png)

**Add a repository**

- *Repository → Open…* (**Ctrl+O**) chooses a folder: a Git repository is opened, any other folder is searched for repositories (see below).
- *Repository → Clone…* (**Ctrl+Shift+C**) copies a repository from a web or SSH address into a folder you choose. For a large repository the
  dialog has three options: **Only the last commits** (a number, for a *shallow* clone without the older history), **Download the contents of old
  files only when they are needed** (a *partial* clone: all commits, but old file contents arrive when you look at them) and **Only these
  folders** (a *sparse checkout*: the named folders and the files at the top level, separated by spaces or commas). The last two need the
  system Git (Settings → Git); with JGit the dialog shows only the first. What such a copy contains can be changed later: *Repository → Tools → Partial copy…* fetches more
  commits or the whole history of a shallow clone (of the branches that were cloned), and with the system Git sets the folders, one per line (empty: all of them).
  Changed files in a folder that is left out stay where they are, and a mistyped folder is refused.
- *Repository → Clone list…* (also **Clone list…** in the library) clones several repositories at once. Paste their addresses, one per line,
  and choose the folder they go into; each repository gets a folder of its own there. Before you start, the window shows for every line where
  it goes, or why it is left out (not a repository address, listed twice, or the folder exists and is not empty). Empty lines and lines that
  start with `#` are skipped, and a leading `git clone` or list marker is ignored. The repositories are cloned one after the other with the
  full history; a failure does not stop the others, and **Cancel** stops after the current one. They are added to the library without opening tabs.
- **Open a folder with many repositories.** When the folder you choose with *Open…* is not a repository itself, Stemma searches all its subfolders
  for repositories. A small window counts what it finds and has **Cancel**. Then a list shows every repository by its path below the folder, with a
  check box each; **All** and **None** tick or untick them all, and a repository that is in the library already is marked *already in the library*
  and not ticked. **Open N repositories** adds the ticked ones to the library and opens a tab for each. The search does not go into a repository it
  found, and skips `.git` and `node_modules` folders, folders it cannot read and symbolic links. When it finds nothing, the folder is handled as before.
- *Repository → New…* (**Ctrl+Shift+N**) creates a repository. The dialog asks for the **name**, the **location**, the **default branch** (`main`) and whether to
  **use Git Flow** at once, and shows the full path of the new folder. The buttons **Open**, **Create** and **Clone** at the top right of the library do the same.
- **Drag a folder** from the file manager onto the library. A folder that is a repository is opened. Any other folder is searched for repositories
  like in *Open…* above; you can drop several folders at once and get one list. The home folder and the root of a disk are not searched. When no
  repository is found, a folder that is not a repository yet is offered for initialisation. With several dropped folders, a plain folder that finds
  nothing is skipped when the other folders do find repositories.

![Create a repository](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/10-create-repository.png)

**Use the library.** Click a card or a launcher row to open the repository in a tab; in the list layout a click shows the preview and a double-click opens it. The search
field filters by name and path. The repository you **used last is at the top**: opening one, or going back to its tab, moves it there. The layout can be changed
in *Settings → Appearance → Library*:

| Layout | What it is |
|--------|------------|
| Cards | a tile per repository with the branch, ahead/behind, changed files and last change |
| List | a list on the left and a preview of the selected repository |
| Launcher | the ways to add a repository on the left, and one compact row per repository on the right, to open them quickly |

![The library as a list with a preview](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/05-library-list-light.png)

Removing a repository from the library does not touch the folder on your disk.

---

[← The window](https://github.com/jbastgen/stemma/wiki/The-window) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Reading the history →](https://github.com/jbastgen/stemma/wiki/Reading-the-history)
