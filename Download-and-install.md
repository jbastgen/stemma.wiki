The newest version is **1.0.0-beta6**. Download the archive for your system, unpack it anywhere and start it:

| You have | Download | Start |
|----------|---------|-------|
| macOS with Apple silicon | [stemma-1.0.0-beta6-mac-aarch64.zip](https://github.com/jbastgen/stemma/releases/download/1.0.0-beta6/stemma-1.0.0-beta6-mac-aarch64.zip) | `Stemma.app` |
| Windows | [stemma-1.0.0-beta6-win.zip](https://github.com/jbastgen/stemma/releases/download/1.0.0-beta6/stemma-1.0.0-beta6-win.zip) | `Stemma\Stemma.exe` |
| Linux (x64) | [stemma-1.0.0-beta6-linux.zip](https://github.com/jbastgen/stemma/releases/download/1.0.0-beta6/stemma-1.0.0-beta6-linux.zip) | `Stemma/bin/Stemma` |
| macOS with an Intel processor | [stemma-1.0.0-beta6-mac.zip](https://github.com/jbastgen/stemma/releases/download/1.0.0-beta6/stemma-1.0.0-beta6-mac.zip) | `bin/stemma` (needs Java 21) |
| Linux on ARM | [stemma-1.0.0-beta6-linux-aarch64.zip](https://github.com/jbastgen/stemma/releases/download/1.0.0-beta6/stemma-1.0.0-beta6-linux-aarch64.zip) | `bin/stemma` (needs Java 21) |

- **Nothing to install.** The first three archives bring their own Java runtime. Stemma keeps its settings and logs in its own folder.
- **The first start.** The application is not signed by a registered developer. On macOS choose *Open* from the context menu of `Stemma.app`;
  on Windows choose *More info* and then *Run anyway*. `INSTALL.txt` in the archive says more.
- **Check the download.** [`SHA256SUMS.txt`](https://github.com/jbastgen/stemma/releases/download/1.0.0-beta6/SHA256SUMS.txt) has the checksum of every archive.
- **Other versions** are on the [releases page](https://github.com/jbastgen/stemma/releases).

### Update

Unpack the new version and copy the folder `config` of the old one into it. Stemma looks once a day whether a newer version is out;
*Help → Check for updates* looks at once.

### Your own Git

Stemma has a built-in Git. If you want to use your own instead, it must be version 2.30 or newer: choose it in *Settings → Git*.
