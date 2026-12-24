**On this page:** [Tabs and menus](#tabs-and-menus) · [The toolbar](#the-toolbar) · [The side panel](#the-side-panel) · [Dialogs](#dialogs)

A repository in Stemma has six parts:

![The parts of the window, numbered](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/61-window-parts.png)

| | Part | What it is for |
|---|------|----------------|
| 1 | **Toolbar** | the actions you need every day, and the filter |
| 2 | **Side panel** | branches, remotes, tags, stashes, submodules and worktrees |
| 3 | **Views** | **History**, **Files**, and **PRs** and **Cowork** when they are available |
| 4 | **History** | the graph with the commits |
| 5 | **Changed files** | of the selected commit, or what you have not committed yet |
| 6 | **Details** | of the selected commit; for the first row, the **commit form** |

The panels can be resized by dragging their edges; Stemma remembers the sizes and the size of the window.

## Tabs and menus

- **Tabs.** At the top are the *Library* and one tab for every open repository. The **+** adds a repository, the two buttons on the right open *About* and
  *Settings*. With many repositories you can show them as a [list at the left](https://github.com/jbastgen/stemma/wiki/Settings#open-repositories-as-a-list) instead.
- **Menu bar.** Under the tabs (on macOS in the system menu bar): *Stemma* (About, Settings, Quit), *Repository* (New, Clone, Open and the actions of the open
  repository), *View* (themes and Reload) and *Help* (FAQ, the website, updates). What is not needed every day is in the submenus *Remotes*, *History*, *Submodules and
  worktrees* and *Tools* of *Repository*.
- **Icons.** Every entry has the icon its action has in the context menus. The icons are in colour or grey (*Settings → Appearance → Icons in the menus*).

## The toolbar

![The first half of the toolbar: the repository, commit, pull, push, fetch, branch, merge, stash, discard and tag](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-toolbar-1.png)

![The second half of the toolbar: Git Flow, overview, settings, file manager, terminal and the filter](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-toolbar-2.png)

At the left are the name of the repository and the branch you are on. A number on **Commit** counts your changed files, one on **Push** the commits that are not on the
remote yet. **Finder** (its name depends on your system) shows the folder in the file manager, **Terminal** opens one there. In a narrow window the buttons that matter
least move into a menu.

## The side panel

![The side panel with branches, remotes, tags, stashes and worktrees](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-side-panel.png)

- **A click** on a branch selects its latest commit in the history, **a double-click** switches to the branch.
- **A right click** on a branch, a tag or a remote opens a menu that starts with its name and offers what fits: switch, merge, rebase, rename, delete, push, reset, open on
  the web.
- **`↑1`** beside a branch means that one commit is not pushed yet ([ahead and behind](https://github.com/jbastgen/stemma/wiki/Working-with-remotes#ahead-and-behind)).
- At the bottom are the views. **PRs** (or **MRs**) is there with a remote on a service with pull requests (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, Forgejo),
  **Cowork** when the AI is set up.

## Dialogs

All dialogs work alike: the title and a cross at the top, the buttons in the lower right corner. Drag a dialog by its header to see what is under it, and drag its edges or
corners to make it bigger. *Esc* and the cross close it.

---

[← Getting started](https://github.com/jbastgen/stemma/wiki/Getting-started) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [The library →](https://github.com/jbastgen/stemma/wiki/The-library)
