# claude-mv

Move a project directory and migrate its Claude Code session history so `/resume` keeps working at the new path.

## The problem

Claude Code stores per-project session history under `~/.claude/projects/<encoded-path>/`, where the encoded path is the project's absolute path with `/` replaced by `-`.

If you rename or relocate the project dir, the encoded name no longer matches and Claude can't find your prior conversations. They aren't deleted — just orphaned.

## The fix

`claude-mv` performs the `mv` and renames the corresponding `~/.claude/projects/<encoded>` directory (plus any nested subproject history) in one step.

## Install

```bash
git clone https://github.com/johannespietsch/claude-mv.git
ln -s "$PWD/claude-mv/claude-mv" ~/.local/bin/claude-mv
```

Any location on `PATH` works. Requires Python 3.9+, no third-party dependencies.

## Usage

```bash
claude-mv [-n|--dry-run] <source> <destination>
```

### Examples

```bash
# rename a project
claude-mv ~/workspace/old-name ~/workspace/new-name

# move INTO an existing directory (mv semantics)
claude-mv ~/workspace/research-companion ~/workspace/filter.fyi/

# nested move (e.g. flatten foo into foo/web)
claude-mv ~/workspace/filter.fyi ~/workspace/filter.fyi/web

# preview without changes
claude-mv -n ~/workspace/foo ~/workspace/bar
```

## What it does

1. Resolves source and destination paths.
2. If destination is an existing directory, moves INTO it (`mv` style).
3. If destination lives inside source, the move is done via a sibling temp dir.
4. Finds `~/.claude/projects/<encoded-source>` and any nested subproject dirs.
5. Moves the directory.
6. Renames each history dir to its encoded-destination name.

## Caveats

- **Legacy encoding.** Older Claude Code versions also replaced `.`, `_`, and space with `-`. Current versions only replace `/`. `claude-mv` migrates the current-encoded history dir; when it spots a likely-legacy variant it prints a warning and leaves it alone (the legacy encoding is lossy and could collide on rename).
- **Tested on macOS** with POSIX paths. Should work on Linux. Windows is not supported.
- **No undo.** Use `--dry-run` first.

## License

MIT — see [LICENSE](LICENSE).
