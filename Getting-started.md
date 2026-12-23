**Install.** Download the archive for your system from the [releases page](https://github.com/jbastgen/stemma/releases) (`stemma-<version>-<platform>.zip`
with `linux`, `linux-aarch64`, `mac`, `mac-aarch64` for Apple silicon, or `win`), unpack it anywhere and start:

| System | Start |
|--------|-------|
| macOS | `Stemma.app` (the first time see below) |
| Windows | `Stemma\Stemma.exe` |
| Linux | `Stemma/bin/Stemma` |
| Any system with Java 21 | `bin/stemma` or `bin\stemma.cmd` |

**The first start on macOS.** Stemma is not notarised by Apple, so macOS blocks the first start and only offers *Done*. Then open *System Settings → Privacy & Security*, scroll
down to *Security*, press **Open Anyway** beside Stemma and confirm. The button is there for about an hour after the blocked start. On macOS 14 and older a
right click on `Stemma.app` and *Open* is enough.

The application has its own Java runtime, so Java does not have to be installed. Stemma is **portable**: it keeps its settings, the list of repositories
and its logs in one folder next to the application and writes nothing to your home directory (see [section 20](https://github.com/jbastgen/stemma/wiki/Where-Stemma-keeps-its-files)).

**First start.** A welcome screen appears:

![The welcome screen](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/01-welcome.png)

It names the three things worth doing first, none of them required:

1. **Git.** Stemma works at once with its built-in Git. If you prefer the Git that is installed on your computer (version 2.30 or newer), open *Settings → Git*
   and choose *System git installation*. Enter your **name and e-mail address** there too, if your own Git configuration has none.
2. **AI** (optional). Everything that uses an AI service is off until you switch it on in *Settings → AI*; see [section 16](https://github.com/jbastgen/stemma/wiki/AI-helpers-and-Cowork).
3. **Your projects.** Add repositories to the library ([section 3](https://github.com/jbastgen/stemma/wiki/The-library)).

Press **Start using Stemma** (or Esc). The welcome page can be shown again from *About → Open the welcome page…*.

**One question.** After the welcome screen Stemma asks, once, whether it may send **anonymous usage data** (see [section 17](https://github.com/jbastgen/stemma/wiki/Settings)). The two buttons are
equal; closing the window counts as *No*; nothing is sent before you say yes.

---

[User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [The window →](https://github.com/jbastgen/stemma/wiki/The-window)
