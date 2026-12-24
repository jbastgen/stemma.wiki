**On this page:** [Step by step](#step-by-step) · [Commit a part of a file](#commit-a-part-of-a-file) · [Push right after committing](#push-right-after-committing) · [Sign-off and signature](#sign-off-and-signature) · [Amend the last commit](#amend-the-last-commit) · [Discard changes](#discard-changes) · [Ignore files](#ignore-files) · [Hooks](#hooks)

Select the first row of the history (**Uncommitted changes**). Below it are the changed files on the left and the **commit form** on the right.

![The working tree and the commit form](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/24-history-working-tree.png)

## Step by step

![The commit form, filled in: two files are ticked, and the commit will be pushed](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-commit-form.png)

1. **Choose what goes in.** Tick the files you want to commit, or **Select all**. You can also take [a part of a file](#commit-a-part-of-a-file).
2. **Write the message.** The **Summary** is required and should be one short line; the **Description** is optional.
3. **Labels** (if switched on in *Settings → Labels*) are the chips below: click the ones that describe the change. Stemma proposes labels from the branch name and the files.
4. Press **Commit** (**Commit all 3** when nothing is ticked, which commits everything).

The letter beside a file shows what happened to it:

| Letter | Meaning |
|--------|---------|
| **M** | modified |
| **A** | added |
| **D** | deleted |
| **U** | has conflicts. It is staged one at a time, because staging it marks it as resolved ([section 10](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts)) |

**Help with the message.** If you set a message template in *Settings → Messages* ([Message templates](https://github.com/jbastgen/stemma/wiki/Settings#message-templates)), an empty form is filled with it. Two buttons are at
the end of the summary:

- The **clock** opens a menu with your last ten different messages in this repository (long ones are shortened there). A click puts one into the form with its description.
- The **sparkle** suggests a message with the AI. It is only there when the AI is on, and turns into a spinner while the AI works. What you had typed comes back with undo.

> **Learn more:** [Recording changes to the repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) (Pro Git) ·
> [How to write a commit message](https://cbea.ms/git-commit/) · [Conventional Commits](https://www.conventionalcommits.org/), a common form for messages

## Commit a part of a file

Open the diff of the file. It has two sections, *Unstaged changes* and *Staged changes*.

- **A whole block:** press **Stage hunk** or **Unstage hunk** on the line starting with `@@`.
- **Single lines:** click or drag in the gutter to select them, then press **Stage lines**, **Unstage lines** or **Discard lines**.

![Two lines are selected and can be staged on their own](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/detail-stage-lines.png)

This works in both layouts; in **Split**, removed lines are picked on the left and added ones on the right. Each file keeps its picked lines while you look at other files. In the
diff of a commit, picked lines can be copied with **Copy lines**.

| Key | What it does |
|-----|--------------|
| **J** / **K**, or the arrow keys once a line is chosen | move from changed line to changed line |
| **Shift** with them | picks the lines on the way |
| **Space** | picks or unpicks one line |
| **Enter** | stages (or unstages) the picked lines |
| **Esc** | forgets them |

> **Learn more:** [Interactive staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging) (Pro Git)

## Push right after committing

Above the commit button there is a box **Push to …** for every remote of the repository. Tick the ones the commit should go to; the button then says *… and push*, and Stemma
remembers the choice for this repository.

- The commit is made first, then pushed. If one remote fails, the others still get the commit and the failure is shown.
- A branch that was not published yet then follows `origin` (or the first ticked remote).
- There are no boxes on a detached HEAD or while a rebase, cherry-pick or revert is in progress.

## Sign-off and signature

Two boxes in the commit form:

- **Add Signed-off-by** adds the line `Signed-off-by: name <e-mail>` to the message, which some projects ask for. To add it to every commit, also with the built-in Git, use
  *Settings → Git → Commits*.
- **Sign this commit** adds a cryptographic signature. The box is ticked by itself when `commit.gpgsign` is `true`; unticking it leaves this one commit unsigned.

They are only there with the system Git and when signing is set up: a key is named, its file exists, and for GPG the program is found (or when a signature is asked for by default, so
that you can switch it off).

**Set up signing** in *Repository settings → Git configuration*, or in your global Git configuration:

| Kind of key | Entries |
|-------------|---------|
| SSH | `gpg.format = ssh` and `user.signingkey = ~/.ssh/id_ed25519.pub` |
| GPG | `user.signingkey` with the id of the key |

The passphrase of an SSH key comes from the account with that key file (*Settings → Accounts*). GPG asks in its own window (it needs a `pinentry` that can open one).

**Check signatures.** The details of a signed commit have a line **signed**:

| It says | It means |
|---------|----------|
| *Valid signature* with the signer | everything is in order |
| *not known as trusted*, *expired*, *revoked* | the signature fits, but look at the key |
| **Bad signature** | the commit was changed after signing |
| *not checked* | point at it for the reason and the key |

For SSH signatures Git needs a list of the keys you trust, `gpg.ssh.allowedSignersFile`, with lines such as `ada@example.org ssh-ed25519 AAAA…`. What the boxes start with, and
whether signatures are shown, is in *Settings → Git → Commits*.

> **Learn more:** [Signing your work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work) (Pro Git) ·
> [Verified commits on GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification) ·
> [Developer Certificate of Origin](https://developercertificate.org/), what a sign-off usually stands for

## Amend the last commit

Tick **Amend the last commit** (or use the entry in the context menu) to change its message and add the staged changes. If the commit is already published, Stemma warns you first,
because the next push will need a [force push](https://github.com/jbastgen/stemma/wiki/Working-with-remotes#a-rejected-push).

## Discard changes

The **Discard** button (or the menu of a file) throws away the changes of the selected files, or of all of them. Stemma asks and says what will be lost; untracked files are deleted
(or moved to the trash, as you set it).

Before a discard that cannot be undone, a **backup** of the working tree is written. The toast has an **Undo** button, and *Repository settings → Backups* lists them.

> **Learn more:** [Undoing things](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things) (Pro Git)

## Ignore files

The menu of a file has *Ignore …* entries (this file, all files with the extension, the folder) that add a rule to `.gitignore`. For a file that is already tracked, *Stop tracking and
ignore…* removes it from the index first.

> **Learn more:** [the patterns of .gitignore](https://git-scm.com/docs/gitignore)

## Hooks

When the repository has Git hooks (in `.git/hooks` or `core.hooksPath`), the commit form has **Skip the hooks (pre-commit, …)** for one commit (`git commit --no-verify`). What the
hooks printed during a commit is kept: the message after the commit has **Show the hook output**, and a hook that refuses the commit shows its output in the error.

> **Learn more:** [Git hooks](https://git-scm.com/docs/githooks)

---

[← Looking at changes](https://github.com/jbastgen/stemma/wiki/Looking-at-changes) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Branches and tags →](https://github.com/jbastgen/stemma/wiki/Branches-and-tags)
