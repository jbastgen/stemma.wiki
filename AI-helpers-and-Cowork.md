**On this page:** [Set up the AI](#set-up-the-ai) · [What is sent](#what-is-sent) · [What you can do with it](#what-you-can-do-with-it) · [Cowork](#cowork) · [Git commands from the AI](#git-commands-from-the-ai)

All AI features are **off by default**. Nothing is sent anywhere until you switch them on, and only when you press the button of a feature.

## Set up the AI

1. Open *Settings → AI* and switch the master switch on.
2. Choose the **provider**: Anthropic, an OpenAI-compatible service, the GitHub Copilot command line tool, a custom web service, or a **local tool** that you start from the command line and
   that reads the prompt from its standard input.
3. Enter the model and the key. The key goes into the encrypted secret store.
4. Choose which features to use.

![The AI settings](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/15-settings-ai.png)

## What is sent

- The page says for each feature what is sent.
- Files that match the **privacy patterns** and binary files are never sent.
- Secrets are masked, and a **log** shows every request.
- *Local only* mode accepts only tools and servers on your computer.

## What you can do with it

| Feature | Where |
|---------|-------|
| Describe the selected commit(s): headline, type, summary, files | the details of a commit, **Describe with AI** |
| Suggest the commit message from the changes | **Suggest message**, the button with the sparkle at the end of the summary field of the commit form (only there when the AI is on) |
| Suggest merge, squash and tag messages | **Suggest message** under the message fields of the merge dialog and of the Git Flow finish dialogs (squash message, tag message of a release or hotfix) |
| Estimate the labels of commits, suggest and preselect labels | context menu of commits; commit form |
| Generate the changelog of a release or of selected commits, update `CHANGELOG.md` | context menu of a tag or of commits; *Update the changelog with AI…* in the Git Flow finish dialog |
| Translate commit messages | context menu |
| Resolve a conflict | in the merge tool (**Resolve with AI**), or for a whole merge: **Resolve conflicts with AI** in the merge dialog; the files it resolved are written but not staged, and a summary offers to stage them |

While a request runs, the button that started it is locked and a spinner is shown; the answer can be copied.

![A generated changelog](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/changelog-dialog.png)

> **Learn more:** [Keep a changelog](https://keepachangelog.com/), what a good changelog has

## Cowork

When the AI is set up, a tab **Cowork** appears in the side panel. There you talk to the AI about your repository.

![Cowork: a question about the repository and its answer](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/cowork.png)

1. Write a question, or click a **ready-made prompt**: summarize the recent work, release notes, a pull request description, a stand-up, risky commits, the next version number, how to undo
   your last commit, and more. A click copies the prompt into the input field, where you can change it.
2. Press **Send** (Ctrl+Enter). **Stop** cancels.
3. **Copy** the answer as formatted text, or **export it as PDF**.

Each answer says what it was sent with. **Clear Chat** empties the conversation, so that the next question starts afresh.

**Your own prompts.** Save one with **Save as prompt…** and mark favourites with a star. Sending a question closes the panel of favourites.

**Data of the repository.** A prompt can ask for it by name; the contents of files are never sent:

| Placeholder | Stands for |
|-------------|------------|
| `{commits}` | the last 40 commits. `{commits:255}` gives the last 255 (as many as the history shows, at most 1,000) |
| `{changes}` | what has changed |
| `{tags}` | the tags |
| `{committers}` | the people who committed |
| `{branch}`, `{repo}` | the branch and the repository |

## Git commands from the AI

The AI may propose Git commands. Each one is shown as a card with the command and, when a command can throw away changes, change history or push, a warning.

**Nothing runs until you press the button on the card**, and there is no further dialog: read the command and its warnings first.

- **Run** shows the output in the card. The output is folded; click **Output** to read it.
- **Run and send the output to the AI** is the button when the AI needs the result to go on. It also sends the output, with your question and the answer so far, as a new request (secrets are
  masked and changes of files that are never sent are left out).
- **Cancel** discards the command.

**Limits.** Commands run with your system Git in the repository, without a shell, for at most 60 seconds. Pipes, redirections, options such as `-c` or `-C`, commands that start other
programs or an editor, and changes to the Git configuration are refused.

Switch this off with *Settings → AI → the AI may propose Git commands* (`ai.gitCommandsEnabled`, can be set by a company file).

---

[← Labels, users and author pictures](https://github.com/jbastgen/stemma/wiki/Labels-users-and-author-pictures) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Settings →](https://github.com/jbastgen/stemma/wiki/Settings)
