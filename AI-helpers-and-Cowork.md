All AI features are **off by default**. Nothing is sent anywhere until you switch them on, and only when you press the button of a feature.

**Set up.** *Settings → AI*: switch the master switch on, choose the **provider** (Anthropic, an OpenAI-compatible service, the GitHub Copilot command line tool, a custom web
service, or a **local tool** that you start from the command line and that reads the prompt from its standard input), the model and the key (the key goes into the
encrypted secret store). Choose which features to use. *Local only* mode accepts only tools and servers on your computer. The page says for each feature what
is sent; files that match the **privacy patterns** and binary files are never sent, secrets are masked, and a **log** shows every request.

![The AI settings](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/15-settings-ai.png)

**What you can do**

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

**Cowork.** When the AI is set up, a tab **Cowork** appears in the side panel. Talk to the AI about your repository: write a question, or click a **ready-made
prompt** (summarize the recent work, release notes, a pull request description, a stand-up, risky commits, the next version number, how to undo your last commit,
…). A click copies the prompt into the input field, where you can change it before **Send** (Ctrl+Enter). **Stop** cancels. A prompt can ask for data of the repository by
name: `{commits}`, `{changes}`, `{tags}`, `{committers}`, `{branch}`, `{repo}`; never the contents of files. `{commits}` stands for the last 40 commits; write `{commits:255}`
for the last 255 (as many as the history shows, at most 1,000). Each answer says what it was sent with. Save your own
prompts with **Save as prompt…**, mark favourites with a star, and **copy** an answer as formatted text or **export it as PDF**. Sending a question closes the panel of
favourites. **Clear Chat** empties the conversation, so that the next question starts afresh.

**Git commands from the AI.** The AI may propose Git commands; each one is shown as a card with the command and, when a command can throw away changes, change history
or push, a warning. Nothing runs until you press the button on the card, and there is no further dialog: read the command and its warnings first. **Run** shows the
output in the card. When the AI needs the result to go on, the button is **Run and send the output to the AI**: it also sends the output, with your question and the
answer so far, as a new request (secrets are masked and changes of files that are never sent are left out). **Cancel** discards the command. The output is folded;
click **Output** to read it.
Commands run with your system Git in the repository, without a shell: pipes, redirections,
options such as `-c` or `-C`, commands that start other programs or an editor, and changes to the Git configuration are refused. A time limit of 60 seconds applies.
Switch this off with *Settings → AI → the AI may propose Git commands* (`ai.gitCommandsEnabled`, can be set by a company file).

---

[← Labels, users and author pictures](https://github.com/jbastgen/stemma/wiki/Labels-users-and-author-pictures) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Settings →](https://github.com/jbastgen/stemma/wiki/Settings)
