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
path of an SSH key, or sign in with the browser (below). *Create SSH key…* makes a new key on this computer (Ed25519, or RSA for older servers), protected by a
passphrase if you give one, adds it as an account and shows the **public key**: *Copy* it into your account on the service, whose page Stemma opens
if you like. *Public key…* beside an account shows it again. A key file is never replaced. Choose in the repository settings which account a repository uses. The master password protects the encrypted secret file.

**Sign in with the browser…** needs no access token for **GitHub** and **GitLab**: Stemma shows a short code and opens the page of the service; sign in there, enter the
code and allow the access. The account appears by itself and works for Git and for pull requests. Stemma never sees your password. It asks for access to all repositories
you can reach (GitHub: `repo` and `workflow`; GitLab: `api` and `write_repository`), which you can take back at any time on the page of the service. Tokens that expire are renewed
by themselves; an account that *has to sign in again* says so in the list. A **server of your own** (GitHub Enterprise, GitLab 17.2 or newer) needs an OAuth application registered there with the
*device flow* switched on (GitHub: *Enable Device Flow*; GitLab: *Device authorization grant* on and *Confidential* off): enter its host and its client id, which your administrator knows.

**Unlock with the keychain of this computer** (below the master password) is **on by default** and saves typing the master password: as soon as you have set it, or typed it once, the key of the secret file, not the
password, is put into the keychain of macOS, the data protection of Windows or the Secret Service of Linux (GNOME Keyring, KWallet; needs the program `secret-tool`). The
secrets themselves stay in the encrypted file. Think about it on a shared computer: the key is then protected only by your login there, and other programs that run
under your user name may be able to read it. With the configuration folder on another computer, or after **Lock**, Stemma asks for the master password as before.
Switching the setting off removes the key, and Stemma remembers your choice; you can also switch it off before you set the master password. Keep the master password
in a safe place all the same: you need it to change it, after **Lock**, and on another computer.

**Updates.** Once a day, a few seconds after the start, Stemma reads one small file of its public repository (`latest.json`) that names the newest version;
when it is newer than yours, a message offers **Update…**. Nothing about you or your computer is sent. *Settings → General* switches this off or
names another address; *Help → Check for updates* looks at once. Development builds do not look by themselves.

![The offer of a new version](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/60-update.png)

*Update…* shows what is new since your version, with the **Release page** and **Update now**. Nothing is loaded or installed before you press *Update now*. Then Stemma

1. loads the archive for your system from the release on GitHub, with the progress and *Cancel* (*Hide* lets it go on in the background), and compares it with the checksum of the release;
2. unpacks it beside the installed version, which is not touched, and asks for the restart. *Later* is fine: *Check for updates* and the next start ask again;
3. closes with **Restart now**, puts the new version in place and starts it. The old version is kept until the new one shows its window, and is put back if anything goes wrong.

Your settings, the library, the log files and every file Stemma does not know stay as they are, also the options for Java you added to the native application. Stemma
refuses and says why when it cannot work: a folder that may not be written, no room on the disk, Stemma open more than once from the same folder, a Git operation that runs, a
development build, the universal jar. The way by hand always works: unpack the new version and copy the folder `config` of the old one into it. *Settings → General → Offer to install
a newer version* switches the update from inside off; the message then only leads to the release page.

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
