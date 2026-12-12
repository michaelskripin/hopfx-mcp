# HOPFX — MCP for Houdini

Connect an AI assistant to SideFX Houdini. Works with Claude, Cursor, Windsurf, Cline, and any MCP client.

One pure-Python wheel (`py3-none-any`) installs on macOS (Apple silicon), Windows (x64) and Linux (x64). See [Platform support](#platform-support) for what has been verified on which system.

---

## Install

Download the wheel from the release page, then install it into its own virtual environment.

macOS / Linux:

```bash
python3 -m venv "$HOME/.venvs/hopfx"
"$HOME/.venvs/hopfx/bin/pip" install hopfx-1.0.0-py3-none-any.whl
"$HOME/.venvs/hopfx/bin/hopfx" setup
```

Windows (PowerShell):

```powershell
py -3 -m venv "$env:USERPROFILE\.venvs\hopfx"
& "$env:USERPROFILE\.venvs\hopfx\Scripts\pip.exe" install hopfx-1.0.0-py3-none-any.whl
& "$env:USERPROFILE\.venvs\hopfx\Scripts\hopfx.exe" setup
```

Python 3.10 or newer is required for the MCP server. Houdini itself loads the plugin with its own bundled Python (3.9 – 3.14 are covered).

`hopfx setup`:

1. finds Houdini installations (standard locations, `HFS`, `PATH`) — or use `--houdini <path to $HFS | 22.0 | 22.0.508>` / `--all`;
2. copies the plugin to the per-user state directory (below);
3. creates the auth token (owner-only file; the token is never printed and never written into the Houdini package);
4. writes `hopfx.json` into `<Houdini user prefs>/packages`, using the preference directory Houdini itself resolves (honours `HOUDINI_USER_PREF_DIR`);
5. records the port in `config.json` and prints the MCP client configuration.

Start Houdini normally afterwards. The plugin starts automatically, listens on `127.0.0.1` only, and requires the token on every request.

### Where things live

| | macOS | Windows | Linux |
|---|---|---|---|
| state (token, config, plugin, jobs, logs) | `~/Library/Application Support/hopfx` | `%LOCALAPPDATA%\hopfx` | `$XDG_DATA_HOME/hopfx` (default `~/.local/share/hopfx`) |
| cache (documentation indexes, HDA cache) | `~/Library/Caches/hopfx` | `%LOCALAPPDATA%\hopfx\Cache` | `$XDG_CACHE_HOME/hopfx` (default `~/.cache/hopfx`) |
| Houdini package | `~/Library/Preferences/houdini/<X.Y>/packages` (or `~/houdini<X.Y>/packages` if that folder exists) | `<Documents>\houdini<X.Y>\packages` | `~/houdini<X.Y>/packages` |

`HOPFX_STATE_DIR` and `HOPFX_CACHE_DIR` override the first two rows; `HOUDINI_USER_PREF_DIR` (must contain `__HVER__`) overrides the last.

## Connect your MCP client

`hopfx setup` prints the configuration, with the absolute path of the `hopfx` launcher in the environment you installed into, so no `PATH` setup is needed:

```json
{
  "mcpServers": {
    "hopfx": {
      "command": "/Users/you/.venvs/hopfx/bin/hopfx"
    }
  }
}
```

## Verify

```bash
hopfx doctor            # needs Houdini running
hopfx doctor --offline  # installation checks only
hopfx doctor --json     # machine-readable
```

`doctor` checks the token (existence and permissions), plugin files and version, the package JSON (`hpath`, port, token file), port agreement between `config.json` and the package, the live connection, that a request **without** the token and one with a **wrong** token are both rejected, and that the port is **not** reachable on the machine's other network addresses. Exit status is 1 if any check fails.

## Update

Close Houdini, install the new wheel into the same environment, then:

```bash
hopfx update            # refresh plugin and every recorded Houdini package; token and port are kept
hopfx update --port 8101
hopfx update --rotate-token
```

Restart Houdini and your MCP client.

## Remove

```bash
hopfx remove            # package JSON(s), plugin copy, token, config
hopfx remove --purge    # also jobs, logs and caches
```

(`hopfx setup --remove` is the same.) Then uninstall the wheel (`pip uninstall hopfx`) or delete its virtual environment. `remove` only deletes files HOPFX created; other packages in your Houdini `packages` folder are left alone.

## Port conflict

The default port is 8100. `hopfx setup --port 8101` (or `hopfx update --port 8101`) changes it in one place; the plugin, the MCP server and `doctor` all read the same value. Precedence: `HOUDINI_PORT`, `HOPFX_PORT`, `config.json`, 8100.

## Houdini documentation tools

`search_docs` reads the help that ships with the Houdini installation found by `hopfx setup`. To point at another one, set `HOPFX_HFS` (or `HFS`) in the MCP client's environment to that installation's `$HFS`.

The offline API tools (`get_houdini_api_doc`, `get_hom_class_doc`) need a one-time data build. Unpack the sdist and run the two scripts; by default the server looks in `<state dir>/hom`, so no environment variable is needed:

```bash
python3 scripts/build_api_index.py --hou-py /path/to/hou.py --out "<state dir>/hom/hou_api.json.gz"
python3 scripts/extract_hom_docs.py --hfs /path/to/$HFS --out "<state dir>/hom/hom_docs"
```

`HOPFX_HOM_DATA_DIR` overrides the location.

## Platform support

Three levels, kept apart on purpose.

| | macOS arm64 | Windows x64 | Linux x64 |
|---|---|---|---|
| Wheel installs in a clean venv and `setup` / `update` / `doctor` / `remove` run | **verified** (hopfx 1.0.0, Python 3.11 and 3.12) | CI matrix | CI matrix |
| Unit suite | **verified** | CI matrix | CI matrix |
| Plugin loads in real Houdini through the package (`hpath`, env), binds `127.0.0.1`, rejects missing/wrong token, MCP client round-trip | **verified** with Houdini 22.0.508 (Python 3.13), headless `hython` in an isolated profile | not verified on a real Houdini | not verified on a real Houdini |
| GUI auto-start via `python3.X libs/uiready.py` | shim present for 3.9 – 3.14 and identical; not exercised in this verification (it was run via `hython`, which does not execute `uiready.py`) | not verified | not verified |
| Windows process identity (`GetProcessTimes`, `taskkill /T`) | n/a | covered by a native test in CI | n/a |

"CI matrix" means the checks are defined in `.github/workflows/ci.yml` and run natively on those systems; a result is only a result once that workflow has run.

## License

Free for personal and paid work, including internal studio use. Modification, redistribution, and resale are restricted. See [LICENSE](LICENSE).
