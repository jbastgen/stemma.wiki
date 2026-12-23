*Stemma → Settings…* (**Ctrl+,**) has these pages. **Save** applies them, **Cancel** keeps the old ones.

| Page | What you can set |
|------|------------------|
| **General** | the project folder (where *Clone* and *New* put repositories), reload when the window is used, refresh when files change, log level (Info, Debug, Trace), **pull requests** on or off, **Git notes** (use them, and fetch and push them along), whether you commit the label index yourself, the update check, the *Buy me a coffee* link, the anonymous usage data |
| **Appearance** | the language of the interface, the colour theme (Light, Dark, Automatic), the library layout (Cards, List + preview, Launcher), the open repositories (tabs at the top or a list at the left), the repository layout (details at the bottom or an inspector on the right), the commit graph (curved or angular), the diff (unified or side by side), icons of the toolbar and the side panel, and icons of the menus (each colour or flat grey), author pictures, syntax colours for source files, the accent colour (from the palette, with the colour picker or typed as `#rrggbb`), graph colours, company branding |
| **Git** | which Git (built-in or system), your name and e-mail, commits (sign-off, signature), confirmations (discard, amend, hard reset, ignored files) and backups, push (force push, tags), fetch (prune, tags, automatic), the names of a new Git Flow set-up, the ignore file, the editors and history tools, more `git config` |
| **Accounts** | hosts with user name and token or password, or an SSH key |
| **AI** | the connection and the features ([section 16](https://github.com/jbastgen/stemma/wiki/AI-helpers-and-Cowork)) |
| **Messages** | the templates for commit and merge messages (see below) |
| **Labels** | switch labels on, propose them in the commit form, the list of labels and their colours, the index file, a copy in each repository |
| **Users** | the user mapping, its file, a copy in each repository, the `.mailmap` |
| **Merge tool** | an external tool for conflicts |
| **Integration** | the terminal, the entry *Open with system editor* in the menu of a file (switch), the file manager, links to GitHub, GitLab and others |
| **Network** | proxy, certificates, SSH host keys |

![The Git settings](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/13-settings-git.png)

**Appearance.** *Open repositories* chooses where the open repositories are shown: **Tabs at the top** (the default) or **List at the left**, which suits a wide
screen with many repositories. With the list, the title bar keeps only the logo and the buttons of the window, and a column at the left (left of the side
panel of a repository, and on the library page too) shows the **Library** first, then one row per open repository: its icon, its name, a **dot** when it
has uncommitted changes, and a close button that shows when the mouse is over the row and on the selected row. The tool tip of a row is the path of the
repository. The selected row is highlighted. The **+** row at the bottom (*Open another repository*) goes to the library, like the **+** of the tabs. Drag the
right edge of the column to change its width; Stemma remembers it.

![The appearance settings](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/12-settings-appearance.png)

**Messages.** A template fills an empty commit form, or proposes the message of a merge. Placeholders are replaced when it is filled in, and each one is a button under the
template: `{branch}`, `{type}`, `{name}` and `{ticket}` come from the name of the branch (`feature/ABC-12-search`), `{repo}` and `{date}` speak for themselves. `{cursor}` says where
the cursor waits for you, and `{select(FEATURE, BUGFIX, HOTFIX)}` offers a word to choose. Functions change a text: `uppercase()`, `lowercase()`, `capitalize()`, `trim()` and
`words()`, which makes words of a branch name. An example: `uppercase({type}): words({name})`. A preview shows the result while you type.

![The message templates](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/16-settings-messages.png)

**Accounts.** Add an account per host (`github.com`): the user name and a **personal access token** (for GitHub, create it in the account settings of the service) or the
path of an SSH key. *Create SSH key…* makes a new key on this computer (Ed25519, or RSA for older servers), protected by a
passphrase if you give one, adds it as an account and shows the **public key**: *Copy* it into your account on the service, whose page Stemma opens
if you like. *Public key…* beside an account shows it again. A key file is never replaced. Choose in the repository settings which account a repository uses. The master password protects the encrypted secret file.

**Updates.** Once a day, a few seconds after the start, Stemma reads one small file of its public repository (`latest.json`) that names the newest version;
when it is newer than yours, a message offers **Download**. Nothing about you or your computer is sent. *Settings → General* switches this off or
names another address; *Help → Check for updates* looks at once. Development builds do not look by themselves.

**Anonymous usage data.** Stemma asks once, at the first start (and once after an upgrade from a version that did not ask), whether it may count itself. It is **off until you say
yes**. If you do, then once a day it sends one small message: a **random installation id**, the **version** and the **build number** (shown in *About*). The server adds the date and
the **country**, which it finds from the IP address of your computer. The application does not store the address; the web server's log keeps it for 30 days. Nothing else is sent: no names,
no repositories, no files, nothing about your computer, and nothing about what you do in Stemma. The author uses it to see how many installations are active, in how many countries and on which
versions. Everything is described on the [privacy page of the website](https://www.bastgen.info/stemma/privacy.html).

*Settings → General → Anonymous usage data* switches it on or off at any time, shows the id, and has **Reset id**, which makes a new random id (the old one stays on the server until it is
deleted after about 13 months, or on request: send the id to the contact address on the privacy page). The address of the server can be changed in the settings file (`telemetry.url`), for a server of your own;
only `https` addresses are used. A company can switch it off for every installation with the system property `-Dstemma.telemetry=off` or the
environment variable `STEMMA_TELEMETRY=off`; the check box is then greyed out and the question is not asked.

---

[← AI helpers and Cowork](https://github.com/jbastgen/stemma/wiki/AI-helpers-and-Cowork) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Repository settings →](https://github.com/jbastgen/stemma/wiki/Repository-settings)
