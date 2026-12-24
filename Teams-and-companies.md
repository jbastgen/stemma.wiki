**On this page:** [Branding](#branding) · [Shared labels and users](#shared-labels-and-users) · [Company settings](#company-settings) · [Portable settings](#portable-settings)

## Branding

*Settings → Appearance → Branding* sets one to three company colours (typed as `#rrggbb` or chosen with the picker beside each field), the company name and web address, and a logo. They show on
the library page and in the window title; the brand colour becomes the accent.

![The library with the colours and the logo of a company](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/library-branding.png)

A **branding file** (`branding.json`) in the configuration folder is loaded at every start, so one file can give a whole team the same look. *Import* and *Export* are on the same page. See
[branding-file.md](https://github.com/jbastgen/stemma/wiki/Branding-file).

## Shared labels and users

The label index and the user mapping are files; put them on a shared drive and point *Settings → Labels* and *Settings → Users* to them.

## Company settings

An administrator can put a `company.json` in the configuration folder (or name it with `STEMMA_COMPANY_FILE` / `-Dstemma.company.file`). It gives

- **defaults** for the settings, used until the user changes them;
- **locks**: a locked setting shows *Set by your company* and cannot be changed;
- the branding, the labels of the company (as a start or as the only labels) and extra prompts for the Cowork view.

The first page of *Settings* says who manages the settings and how many are locked. Git settings are defaults only, and personal or secret settings and the consent to usage data cannot be set.

**Bring the file in.** The welcome screen offers *Select company file…* when no company file is in use; the chosen file is checked and copied to the configuration folder. A damaged file is reported
once and ignored.

**Write the file.** It may contain `//` and `/* */` comments. [company.template.json](https://github.com/jbastgen/stemma/blob/main/docs/company.template.json) lists every possible entry, all commented out, as a start; see also
[company-settings.md](https://github.com/jbastgen/stemma/wiki/Company-settings) and the example [company.example.json](https://github.com/jbastgen/stemma/blob/main/docs/company.example.json).

## Portable settings

Set `STEMMA_CONFIG_DIR` (or `-Dstemma.config.dir=…`) to put the configuration folder elsewhere, for example on a read-only installation or a USB stick.

---

[← Repository settings](https://github.com/jbastgen/stemma/wiki/Repository-settings) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Where Stemma keeps its files →](https://github.com/jbastgen/stemma/wiki/Where-Stemma-keeps-its-files)
