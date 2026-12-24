**On this page:** [Install Stemma](#install-stemma) · [The first start on macOS](#the-first-start-on-macos) · [The welcome screen](#the-welcome-screen) · [Git in one picture](#git-in-one-picture)

## Install Stemma

Download the archive for your system from the [releases page](https://github.com/jbastgen/stemma/releases), unpack it anywhere and start it. The archives are
called `stemma-<version>-<platform>.zip`:

| System | Platform in the name | Start |
|--------|----------------------|-------|
| macOS with Apple silicon | `mac-aarch64` | `Stemma.app` (the first time see below) |
| Windows | `win` | `Stemma\Stemma.exe` |
| Linux | `linux` | `Stemma/bin/Stemma` |
| Any system with Java 21, also macOS with an Intel processor (`mac`) and Linux on ARM (`linux-aarch64`) | | `bin/stemma` or `bin\stemma.cmd` |

- **No Java needed.** The application has its own Java runtime, so Java does not have to be installed.
- **Portable.** Stemma keeps its settings, the list of repositories and its logs in one folder next to the application and writes nothing to your home
  directory (see [section 20](https://github.com/jbastgen/stemma/wiki/Where-Stemma-keeps-its-files)).

## The first start on macOS

Stemma is not notarised by Apple, so macOS blocks the first start and only offers *Done*. Then:

1. Open *System Settings → Privacy & Security* and scroll down to *Security*.
2. Press **Open Anyway** beside Stemma and confirm. The button is there for about an hour after the blocked start.

On macOS 14 and older a right click on `Stemma.app` and *Open* is enough.

> **Learn more:** [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) (Apple)

## The welcome screen

At the first start a welcome screen appears:

![The welcome screen](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/01-welcome.png)

It names the three things worth doing first, none of them required:

1. **Git.** Stemma works at once with its built-in Git. If you prefer the Git that is installed on your computer (version 2.30 or newer), open *Settings → Git*
   and choose *System git installation*. Enter your **name and e-mail address** there too, if your own Git configuration has none.
2. **AI** (optional). Everything that uses an AI service is off until you switch it on in *Settings → AI*; see [section 16](https://github.com/jbastgen/stemma/wiki/AI-helpers-and-Cowork).
3. **Your projects.** Add repositories to the library ([section 3](https://github.com/jbastgen/stemma/wiki/The-library)).

Press **Start using Stemma** (or Esc). The welcome page can be shown again from *About → Open the welcome page…*.

After the welcome screen Stemma asks, once, whether it may send **anonymous usage data** (see [Anonymous usage data](https://github.com/jbastgen/stemma/wiki/Settings#anonymous-usage-data)). The two buttons are
equal; closing the window counts as *No*; nothing is sent before you say yes.

## Git in one picture

If you are new to Git, this is all you need to know to begin. A change goes through four places, and the buttons of Stemma move it from one to the next:

![Your files, the staged changes, your history and the remote, with the actions between them](https://raw.githubusercontent.com/jbastgen/stemma/main/docs/illustrations/git-areas.svg)

| Word | What it means |
|------|---------------|
| **Repository** | a folder whose history Git keeps |
| **Working tree** | the files in that folder, as they are now |
| **Staged** | chosen for the next commit |
| **Commit** | one saved step of the history, with a message, an author and a date |
| **Branch** | a line of commits with a name, such as `main` or `feature/search` |
| **Remote** | a copy of the repository on a server, usually called `origin` |

> **Learn more:** [What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) and the [glossary](https://git-scm.com/docs/gitglossary) of the Git
> project · [Learn Git Branching](https://learngitbranching.js.org/), an interactive course in the browser

---

[User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [The window →](https://github.com/jbastgen/stemma/wiki/The-window)
