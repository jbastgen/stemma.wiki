Select the first row of the history (**Uncommitted changes**). Below it are the changed files on the left and the **commit form** on the right.

![The working tree and the commit form](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/24-history-working-tree.png)

1. **Choose what goes in.** Tick the files you want to commit, or **Select all**. A letter shows what happened to a file: **M** modified, **A** added,
   **D** deleted, **U** has conflicts. A file with conflicts is staged one at a time, because staging it marks it as resolved ([section 10](https://github.com/jbastgen/stemma/wiki/Resolving-conflicts)).
2. **Part of a file.** Open the diff of the file; it has two sections, *Unstaged changes* and *Staged changes*. Press **Stage hunk** or **Unstage hunk** on the
   line starting with `@@`, or click or drag in the gutter to select single lines and press **Stage lines**, **Unstage lines** or **Discard lines**.
   This works in both layouts (in **Split**, removed lines are picked on the left and added ones on the right) and with the keyboard: **J** / **K** (or the
   arrow keys once a line is chosen) move from changed line to changed line, **Shift** picks the lines on the way, **Space** picks or unpicks one, **Enter**
   stages (or unstages) the picked lines and **Esc** forgets them. Each file keeps its picked lines while you look at other files. In the diff of a
   commit, picked lines can be copied with **Copy lines**.

   ![Hunks of the working tree](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/29-diff-working-tree-hunks.png)
3. **Write the message.** The **Summary** is required and should be one short line; the **Description** is optional. If you set a message template in *Settings →
   Messages* ([section 17](https://github.com/jbastgen/stemma/wiki/Settings)), an empty form is filled with it. Two buttons are at the end of the summary: the **clock** opens a menu with your last ten different
   messages in this repository (long ones are shortened there), and a click puts one into the form with its description; the **sparkle** suggests a message
   with the AI (it is only there when the AI is on, and turns into a spinner while the AI works). What you had typed comes back with undo.
4. **Labels** (if switched on in *Settings → Labels*) are the chips below: click the ones that describe the change. Stemma proposes labels from the branch name and the
   files.
5. Press **Commit** (**Commit all 3** when nothing is ticked, which commits everything).

**Push right after committing.** Above the commit button there is a box **Push to <remote>** for every remote of the repository. Tick the ones
the commit should go to; the button then says *… and push*, and Stemma remembers the choice for this repository. The commit is made first, then
pushed. If one remote fails, the others still get the commit and the failure is shown. A branch that was not published yet then follows `origin`
(or the first ticked remote). There are no boxes on a detached HEAD or while a rebase, cherry-pick or revert is in progress.

**Sign-off and signature.** Two boxes in the commit form. They are only there with the system Git and when signing is set up: a key is named, its file exists, and
for GPG the program is found (or when a signature is asked for by default, so that you can switch it off):

- **Add Signed-off-by** adds the line `Signed-off-by: name <e-mail>` to the message, which some projects ask for. To add it to every commit, also with the built-in Git, use *Settings → Git → Commits*.
- **Sign this commit** adds a cryptographic signature. It needs the system Git and a key named in the Git configuration (*Repository settings → Git configuration*, or your
  global one): for an SSH key `gpg.format = ssh` and `user.signingkey = ~/.ssh/id_ed25519.pub`, for GPG `user.signingkey` with the id of the key. The passphrase of an
  SSH key comes from the account with that key file (*Settings → Accounts*); GPG asks in its own window (it needs a `pinentry` that can open one).
  The box is ticked by itself when `commit.gpgsign` is `true`; unticking it leaves this one commit unsigned.

The details of a signed commit have a line **signed**: *Valid signature* with the signer, *not known as trusted*, *expired*, *revoked*, **Bad signature** (the commit was changed after signing)
or *not checked* (point at it for the reason and the key). For SSH signatures Git needs a list of the keys you trust, `gpg.ssh.allowedSignersFile`, with lines such as
`ada@example.org ssh-ed25519 AAAA…`. What the boxes start with, and whether signatures are shown, is in *Settings → Git → Commits*.

**Amend the last commit.** Tick **Amend the last commit** (or use the entry in the context menu) to change its message and add the staged changes. If the
commit is already published, Stemma warns you first, because the next push will need a force push ([section 8](https://github.com/jbastgen/stemma/wiki/Working-with-remotes)).

**Discard changes.** The **Discard** button (or the menu of a file) throws away the changes of the selected files, or of all of them. Stemma asks and says what
will be lost; untracked files are deleted (or moved to the trash, as you set it). Before a discard that cannot be undone, a **backup** of the working tree is
written; the toast has an **Undo** button, and *Repository settings → Backups* lists them.

**Ignore.** The menu of a file has *Ignore …* entries (this file, all files with the extension, the folder) that add a rule to `.gitignore`. For a file that is
already tracked, *Stop tracking and ignore…* removes it from the index first.

**Hooks.** When the repository has Git hooks (in `.git/hooks` or `core.hooksPath`), the commit form has **Skip the hooks (pre-commit, …)** for one
commit (`git commit --no-verify`). What the hooks printed during a commit is kept: the message after the commit has **Show the hook output**, and a
hook that refuses the commit shows its output in the error.

---

[← Looking at changes](https://github.com/jbastgen/stemma/wiki/Looking-at-changes) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Branches and tags →](https://github.com/jbastgen/stemma/wiki/Branches-and-tags)
