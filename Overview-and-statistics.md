**Overview**, the toolbar button next to *Git Flow*, shows the name, the headline of the README, the location, the logo, the counts (commits, branches, tags, stashes, changed files), and the branch
and the remotes. Below are the **statistics**, for **All time**, **Last year** or **Last 90 days**:

![The overview](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/37-overview.png)

- the **committers** with the number of commits (and their pictures, if you switched them on);
- **lines of code** in total, per file and per developer, the number of files, and the **languages and file types** as a table and a donut chart (pointing at a part or at a row highlights both); files in `.stemma` are not counted;
- the **most modified files and folders**, and the **files that change together**.

**Export committers…** and **Export files…** write the tables as CSV, **Save as picture…** the statistics as shown as a PNG picture.

The statistics cover the whole history of the checked-out commit. The **Commits** count at the top covers all branches and tags, so it can be
higher.

The whole page is there from the start; the commits are read in the background and the tables and charts of the statistics fill in while that goes on (about every half second), with a counter and a **Cancel** button above them. When you cancel, the figures so far stay, marked as not complete, with **Calculate again**. Stemma keeps the statistics of each repository between runs (in the
`cache` folder of its configuration), so the next time only the new commits are read; after a rebase the history is read again.

The columns of every table here can be arranged: right-click a column title to show or hide columns, drag a title to move its column
([as in the history](https://github.com/jbastgen/stemma/wiki/Reading-the-history)).

---

[← Files, file history and blame](https://github.com/jbastgen/stemma/wiki/Files-file-history-and-blame) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Labels, users and author pictures →](https://github.com/jbastgen/stemma/wiki/Labels-users-and-author-pictures)
