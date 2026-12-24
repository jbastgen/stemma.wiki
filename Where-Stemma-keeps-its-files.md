Stemma writes only to its own folders:

| Folder | Content |
|--------|---------|
| `config/` (in the application folder; `stemma-config` next to the runnable jar) | `settings.properties`, the library, `branding.json`, the encrypted secrets, the label index, the user mapping, `prompts/`, `avatars/`, `ai-cache/`, `cache/` (statistics), `backups/` (copies of your Git configuration) |
| `logs/` | one file per day, `stemma-YYYY-MM-DD.log`, kept 31 days |

Both can be moved with `STEMMA_CONFIG_DIR` and `STEMMA_LOG_DIR`.

## The About dialog

**About → System** has the version, the Git backend and the folders, to copy into a bug report:

![The version, the Git backend and the folders](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/07-about-system.png)

**About → Logs** shows the log with a filter and a search, errors in red and warnings in orange:

![The log with its filter](https://raw.githubusercontent.com/jbastgen/stemma/main/screenshots/08-about-logs.png)

---

[← Teams and companies](https://github.com/jbastgen/stemma/wiki/Teams-and-companies) · [User guide](https://github.com/jbastgen/stemma/wiki/User-guide) · [Keyboard shortcuts →](https://github.com/jbastgen/stemma/wiki/Keyboard-shortcuts)
