# Exit codes and output

Scripts and CI pipelines can rely on this contract. A command that changes it
must update this page in the same pull request.

| Code | Meaning |
|---|---|
| `0` | The command finished and every check passed. |
| `1` | A check failed, or the install could not finish. The reason is printed. |
| `2` | The command was called wrongly (missing setting, bad argument). Nothing ran. |

## Commands

| Command | `0` | `1` | `2` |
|---|---|---|---|
| `install.sh`, `install.ps1` | Brainstem installed | Missing Python 3.11 or Git, download failed, or pinned version not found. Existing files are left untouched. | — |
| `python build_registry.py` | `registry.json` written | An agent or stack failed validation | — |
| `python3 tools/validate_agent.py <file>` | Every agent file valid | An agent file is invalid, or nothing was given | — |
| `python3 tools/check_fit_guides.py` | Every fit guide meets the form | A fit guide breaks the form | — |
| `tools/promotion_check.sh` | Staging is green to promote | A gate is missing or failing | Repository settings could not be read |

## Output

- Results go to standard output. Errors go to standard error where the
  command supports it.
- Failures start with `✗` in the installers, so a log search finds them.
- No command asks a question when it is not run in a terminal.
