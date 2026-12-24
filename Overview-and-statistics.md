**On this page:** [The statistics](#the-statistics) · [Export](#export) · [Large repositories](#large-repositories)

**Overview**, the toolbar button next to *Git Flow*, shows the name, the headline of the README, the location, the logo, the counts (commits, branches, tags, stashes, changed files), and the
branch and the remotes.

![The overview](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/37-overview.png)

## The statistics

Below are the statistics, for **All time**, **Last year** or **Last 90 days**:

- the **committers** with the number of commits (and their pictures, if you switched them on);
- **lines of code** in total, per file and per developer, and the number of files;
- the **languages and file types** as a table and a donut chart; pointing at a part or at a row highlights both;
- the **most modified files and folders**, and the **files that change together**.

![The languages of a repository](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-languages.png)

The statistics cover the whole history of the checked-out commit. The **Commits** count at the top covers all branches and tags, so it can be higher. Files in `.stemma` are not counted.

## Export

**Export committers…** and **Export files…** write the tables as CSV, **Save as picture…** the statistics as shown as a PNG picture. The columns of every table can be arranged
[as in the history](https://github.com/jbastgen/stemma/wiki/Reading-the-history#arrange-the-columns).

## Large repositories

The whole page is there from the start. The commits are read in the background, and the tables and charts fill in while that goes on (about every half second), with a counter and a **Cancel**
button above them. When you cancel, the figures so far stay, marked as not complete, with **Calculate again**.

Stemma keeps the statistics of each repository between runs (in the `cache` folder of its configuration), so the next time only the new commits are read; after a rebase the history is read
again.

---

[← Files, file history and blame](https://github.com/jbastgen/stemma/wiki/Files-file-history-and-blame) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Labels, users and author pictures →](https://github.com/jbastgen/stemma/wiki/Labels-users-and-author-pictures)
