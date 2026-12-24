**On this page:** [Labels](#labels) · [Share labels with a team](#share-labels-with-a-team) · [Users](#users) · [Author pictures](#author-pictures)

## Labels

Labels such as *Feature*, *Bugfix*, *Hotfix*, *Documentation*, *Refactoring*, *Test* and *Chore*, and your own, mark what a commit is about. They are shown as coloured chips in the history and in
the details, and you can filter with `label:name`.

![The label settings](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/17-settings-labels.png)

- **Switch them on** and define your own in *Settings → Labels*. Pick the colour of a label with the colour picker, or type its code `#rrggbb`.
- **Set them** in the commit form or in the details of a commit: click the chips that fit. Stemma proposes labels from the branch name (`bugfix/…`) and the files.

## Share labels with a team

The labels are not written into the commits: they are kept in a shareable **index file**, so a team can use the same labels without changing history. With *Keep a copy of the label index in each
repository* (or per repository under *Repository settings → Shared files*) Stemma also keeps `.stemma/labels.index` in the repository. Your colleagues then get the labels with Git, and nobody has
to deal with the file:

- Stemma stages it in the background when it changes, adds it to every commit and hides it from the lists of changed files.
- It tells Git to merge it line by line. The folder `.stemma` is left out of the statistics.
- Stemma never pushes it by itself.

Switch this off with *Settings → General → Manually commit the label index in the repository*: the file then shows up like any other file. See [label-index.md](https://github.com/jbastgen/stemma/wiki/Label-index).

## Users

When one person committed with two e-mail addresses or spellings, the history and the statistics show them as two. Switch on the **user mapping** in *Settings → Users* to show them as one: the page
lists the identities found in the repositories and lets you assign them to a user.

![The user mapping](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/18-settings-users.png)

- A `.mailmap` can be honoured too.
- A copy of the mapping can be kept in each repository (`.stemma/users.tsv`, `.stemma/.mailmap`; only the people who appear in that repository).
- *Stemma should manage the mailmap file* puts the `.mailmap` into the repository root where Git reads it.

See [user-mapping.md](https://github.com/jbastgen/stemma/wiki/User-mapping).

> **Learn more:** [the format of .mailmap](https://git-scm.com/docs/gitmailmap)

## Author pictures

In *Settings → Appearance → Author pictures* you can show profile pictures from **Gravatar** and from **GitHub**. They are off by default, because they contact those services (Gravatar gets a hash of
the address, GitHub the id of a commit; never the address or the name). The picture and the name then link to the profile page.

---

[← Overview and statistics](https://github.com/jbastgen/stemma/wiki/Overview-and-statistics) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [AI helpers and Cowork →](https://github.com/jbastgen/stemma/wiki/AI-helpers-and-Cowork)
