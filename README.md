# paldenGIT

A from-scratch Python implementation of core Git internals, built to understand how version control systems like Git store objects, manage references, track history, and ignore files under the hood.

See [`notes.md`](./notes.md) for companion study notes on Git's commit structure and Merkle DAG model.

## Implemented Commands

Defined in [`git.py`](./git.py):

| Command | Arguments | Description |
| --- | --- | --- |
| `init` | `[directory]` | Initialize a new, empty repository (defaults to `.`). |
| `cat-file` | `<type> <object>` | Display the content of a repository object (`blob`, `commit`, `tag`, `tree`). |
| `hash-object` | `[-t <type>] [-w] <path>` | Compute an object ID and optionally write the object into the database (`-w`). |
| `tag` | `[-a] [name] [object]` | List existing tags, or create a lightweight/annotated (`-a`) tag pointing to `HEAD` or `<object>`. |
| `log` | `[commit]` | Dump Graphviz data representing commit history starting at `<commit>` (defaults to `HEAD`). |
| `checkout` | `<commit> <path>` | Check out a commit or tree into an empty target directory. |
| `show-ref` | — | List repository references. |
| `ls-files` | `[--verbose]` | List staged files from the index. |
| `check-ignore` | `<path>...` | Check one or more paths against ignore rules. |
| `rev-parse` | `[--wyag-type <type>] <name>` | Resolve revision or object identifiers. |

## Usage

> **Note:** The wrapper script [`paldenGIT`](./paldenGIT) currently imports `CustomGIT_VC_proj.git`. When running from a directory that is not named `CustomGIT_VC_proj` (or without that module on `PYTHONPATH`), invoke `git.py` or adjust the import to point to the local `git` module.

```bash
# Example using the wrapper script (when CustomGIT_VC_proj is on PYTHONPATH)
./paldenGIT init my-repo
./paldenGIT hash-object -w README.md
./paldenGIT log HEAD
./paldenGIT show-ref
```

## Project Structure

- `git.py` — Core CLI parser, repository/object/tree/index classes, and command implementations (~1,059 lines).
- `paldenGIT` — Executable Python entry point calling `git.main()`.
- `notes.md` — Notes on commits, SHA-1 hashing, and Merkle DAGs.
- `assets/` — Supporting diagram assets referenced from `notes.md`.
