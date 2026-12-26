# Error Catalog — semcod/clickmd

Consumer error catalog required by `wellmanifest/logs` for `semcod/clickmd`.

## Operational Error Surface (`src/clickmd/`)

| Exception | Source | Summary |
| --- | --- | --- |
| `ImportError` | `src/clickmd/decorators.py`, `src/clickmd/help.py` | Raised when optional extras (such as `clickmd[click]`) are not installed. |
| `ValueError` | `src/clickmd/themes.py` | Raised when an unknown theme name is requested. |
| `UsageError` / `FileError` | `src/clickmd/decorators.py` | Fallback exception classes used when `click` is unavailable. |

## Runbook Registration Rule

Whenever `semcod/clickmd` introduces a custom structured error code `{CODE}`, register it in this catalog with a matching `errors/{CODE}.md` runbook.
