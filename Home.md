# Rust Commander wiki

Rust Commander (`rc`) is a terminal file manager built in Rust with Midnight Commander-style navigation and keybindings. This guide covers installation, everyday workflows, configuration, and development for [version 0.4.0](https://github.com/hbbio/rc/releases/tag/v0.4.0).

See the [repository](https://github.com/hbbio/rc) for source code, the [changelog](https://github.com/hbbio/rc/blob/main/CHANGELOG.md) for release history, and the [roadmap](https://github.com/hbbio/rc/blob/main/ROADMAP.md) for planned work.

## Contents

- [Install and launch](#install-and-launch)
- [Navigate and select files](#navigate-and-select-files)
- [Manage files and background work](#manage-files-and-background-work)
- [Use the Unix shell](#use-the-unix-shell)
- [Inspect, search, and compare](#inspect-search-and-compare)
- [Browse and extract archives](#browse-and-extract-archives)
- [Connect to remote files and helpers](#connect-to-remote-files-and-helpers)
- [Configuration and MC customization](#configuration-and-mc-customization)
- [Develop and contribute](#develop-and-contribute)
- [Troubleshoot common issues](#troubleshoot-common-issues)

## Install and launch

Use Rust 1.100 or later and an ANSI-compatible terminal. To install or upgrade from [crates.io](https://crates.io/crates/rust-commander/0.4.0), run the following commands.

```sh
cargo install rust-commander --version 0.4.0 --locked
rc --version
rc
```

The `rust-commander` package installs the `rc` executable. Check that `rc --version` prints `rc 0.4.0`.

Common launch options:

```sh
rc --path /some/start/dir
rc --skin modarin256
rc --skin julia256 --skin-dir /path/to/mc/skins
```

To run the same release from source, check out its tag.

```sh
git clone --branch v0.4.0 https://github.com/hbbio/rc.git
cd rc
cargo run -p rust-commander --locked
```

### Platform scope and optional tools

The modal command prompt and persistent shell are available on Unix. Remote connections and MC extfs helpers are also Unix features. Windows shell integration and remaining Windows path, permissions, ownership, and terminal work are deferred in the roadmap.

| Feature | Additional requirement |
| --- | --- |
| SFTP | Local OpenSSH client and a remote SFTP v3 server |
| SSH Shell link | Local OpenSSH; remote Unix host with Python 3.6 or later as `python3` |
| FTP/FTPS | Local curl with FTP and TLS support |
| Additional package/archive formats | MC extfs helpers and the tools those helpers call |
| File comparison | `difft` from difftastic, or `diff` as fallback |
| Directory comparison | `diff` |
| External editing | Your configured editor |

Native ZIP and TAR browsing uses rc's built-in backends. Install optional tools for the workflows you use.

## Navigate and select files

Each panel keeps its own directory, sorting, filter, and listing settings. File operations use the active panel's selection or tagged entries.

| Key | Action |
| --- | --- |
| `Tab` | Switch active panel |
| `Ctrl-U` | Swap panels, retaining selection, tags, settings, and history |
| `Enter` | Enter a directory/archive, run an executable, or open a document |
| `Backspace` | Go to the parent |
| `Space`, `Insert`, or `Ctrl-T` | Toggle the selected entry's tag |
| `/` or `Alt-C` | Open Quick CD |
| `Alt-T` | Open the directory tree |
| `Alt-H` | Open the directory hotlist |
| `Ctrl-X q` | Show Quick view in the passive panel |
| `Ctrl-X i` | Show file information in the passive panel |
| `Ctrl-X y` | Copy the selected entry's full path |
| `r` or `Ctrl-R` | Reread the active panel |
| `F9` | Open the menu bar |
| `q`, `Esc`, or `F10` | Quit from the file manager |

Quick CD accepts exact paths, `~`, Unix `~user`, and `-` for the previous directory, and offers ranked, case-insensitive directory search. The directory tree supports incremental search; `F2` rescans a subtree, `F3` forgets it, and `F4` changes navigation mode. In the hotlist, use `a` to add, `e` or `F4` to edit, and `d` or `Delete` to remove an entry.

Panel filters and group selection accept globs or regular expressions. Group selection affects visible entries and preserves tags hidden by a filter. `Ctrl-Space` calculates recursive apparent sizes for tagged directories, or all visible directories when none are tagged. The scan is cancelable, supports archives, skips local symlink traversal, and reports unreadable entries as partial results.

Native filesystem notifications refresh local panels and the open tree while preserving selection and tags. Press `Ctrl-R` to reread the active panel where filesystem notifications are unavailable, including some network filesystems.

Click to select and activate a panel; double-click to open an entry. Wheel and supported touchpad events scroll the panel under the pointer. Dialogs, viewers, and Quick CD suggestions also support scrolling.

## Manage files and background work

Use `F5` to copy, `F6` to move or rename, `F7` to create a directory, and `F8` to delete. Tag entries first for a batch operation. Copy workflows provide Skip, Rename, and Overwrite policies.

`Ctrl-J` opens Jobs. `Alt-J` cancels the latest or selected job. Background operations report progress and support cancellation; completed work can remain after cancellation or a later failure. Read the reported result before retrying a partially completed batch.

Copies use staging and overwrite recovery. If a cross-filesystem move finishes copying but cannot remove its source, rc preserves the completed destination and reports the source, destination, and any retained backup. A failed overwrite attempts to restore the previous destination.

### Keep several screens open

Press **Alt + backtick** to open the screen list. Select **File manager** to leave a viewer, search, tree, help, or jobs screen open, then restore it later with its cursor and search state intact. Background searches and captured commands continue while suspended. Up to 16 screens can be suspended; restore and close one normally to free a slot.

### Permissions and links on Unix

The **File** menu provides Chmod (`Ctrl-X c`), Chown (`Ctrl-X o`), and Advanced chown for selected or tagged entries. Chmod accepts octal modes or explicit symbolic clauses such as `u+rw,g-w,o=r`. Chown accepts names or numeric IDs; blank fields retain existing values. These operations are nonrecursive. Chmod rejects symlinks; chown changes the link itself.

Use **Link**, **Symlink**, or **Relative symlink** (`Ctrl-X l`, `Ctrl-X s`, `Ctrl-X v`) to create links. Destinations are literal paths relative to the passive panel; `.` retains original names there. Tagged batches require an existing destination directory. Existing destinations are preserved, and hard links require regular files on the same filesystem.

**Edit symlink** (`Ctrl-X Ctrl-S`) changes the literal target, including dangling targets. Editing symlinks requires Linux or macOS and a filesystem with atomic exchange support. Concurrent changes may produce a preserved recovery path. Completed batch changes remain after subsequent errors or cancellation.

## Use the Unix shell

Press `>` for the modal command prompt in the active local directory. Bash, Zsh, Fish, sh, and dash use a persistent PTY shell, retaining variables, functions, and directory changes between commands. Other shells and custom command templates use one-shot execution.

`Ctrl-O` switches between the panels and the shell. Programs keep running while the panels are visible. The terminal supports full-screen applications, colors, resizing, mouse input, and bracketed paste. `Shift-PgUp` and `Shift-PgDn` scroll shell output. `exit`, or `Ctrl-D` at an empty prompt, closes the shell; `Ctrl-O` starts another when needed.

The shell and active panel synchronize directories when the shell is ready. A running command cannot replace a directory you subsequently chose in the panels. Unfinished shell input blocks injected commands and directory changes. Clear it with `Ctrl-C` before retrying; this can also be necessary after leaving an application with a single key.

### Prompt controls

| Key | Action |
| --- | --- |
| `Tab` / `Shift-Tab` | Complete and cycle candidates |
| `Up` / `Down` | Browse command history |
| `Enter` | Accept a completion or run the command |
| `Alt-Enter` / `Ctrl-Enter` | Insert the selected filename |
| `Ctrl-Shift-Enter` | Insert the selected full path |
| `Ctrl-X t` | Insert active-panel tagged names, or the selected name |
| `Ctrl-X Ctrl-T` | Insert passive-panel tagged names, or the selected name |
| `Alt-Shift-H` | Open command history for recall and editing |
| `F1` | Open contextual help |
| `Esc` | Return to panels, preserving the draft |

Inserted arguments are quoted for the configured shell. Unix filenames with invalid UTF-8 or control bytes may appear as quoted `RC_NATIVE_HEX_...` references. Keep those references intact: rc supplies their native byte values to the shell. Successful literal `cd` commands refresh and synchronize the active panel.

## Inspect, search, and compare

### View or edit a file

`F3` opens the viewer by default; `F4` launches the external editor. Configured `mc.ext.ini` rules can customize local Open, View, and Edit actions. Editor selection uses the configured command, `$EDITOR`, `$VISUAL`, or detected editors such as `hx`, `nvim`, `vim`, `vi`, and `emacs`.

The viewer supports syntax-highlighted text, hex, wrapping, search, and bounded previews of large files. **File / View file** accepts an entered path. `Alt-Shift-E` opens the session's 100 most recent viewed/edited entries, including archive members.

| Key | Viewer action |
| --- | --- |
| `F7` / `Ctrl-S` | Search forward |
| `Shift-F7` | Search backward |
| `n` / `Shift-N` | Continue forward/backward |
| `g` / `Alt-L` | Go to a line or offset |
| `w` | Toggle wrapping |
| `h` | Toggle text/hex |
| `r` | Reload an open local file |
| `c` | Copy the loaded text or hex dump |
| `Esc`, `q`, or `F10` | Close |

A change notice appears when an open local file changes on disk. The loaded version stays available until a reload succeeds. Clipboard copying uses that loaded version and requires OSC 52 support; the pre-encoding limit is 449,991 bytes.

### Search and panelize

Open Find with `Alt-F`, `Alt-?`, or `Ctrl-/`. Search local filenames with globs or regular expressions, optionally adding content search, whole-word matching, and ignored directories. Results can be opened or placed in a panel. In results, `F4` searches again, `F5` panelizes, `F6` pauses/resumes, and `Alt-J` cancels. Bounded searches may report partial results.

External panelize (`Alt-P`, `Ctrl-P`, or `Ctrl-X !`) runs a command from a local directory and collects newline-separated paths from its output. Relative paths resolve against that directory. For example:

```sh
find . -type f -name '*.rs'
```

The resulting listing refers to local files, so local file operations act on those paths. Archive and remote mounts have their own read-only restrictions. Panelize supports named presets and per-panel result history. In the preset dialog, `Tab` selects custom input; `F2`, `F4`, and `F8` add, edit, and remove presets. Its line-based format cannot represent filenames containing newlines.

### Capture output and compare

**File / Filtered view** (`Alt-!`) streams a command's stdout and stderr into the searchable viewer. It runs in the active local directory without interactive stdin. `Esc` returns to panels while it continues; use Jobs and `Enter` to reopen its output. Capture stops at 8 MiB per command. Up to eight outputs are retained, with the oldest completed, closed output evicted first.

**Command / Compare files** (`Ctrl-X Ctrl-D`) compares the selected local file in each panel, preferring `difft` and falling back to unified `diff`. **Compare directories** (`Ctrl-X D`) recursively compares the two local panel directories using `diff`; leave panelized results first. Differences count as a successful comparison. Read or tool errors appear as failed jobs.

## Browse and extract archives

Press `Enter` on a supported archive, browse its directories, and use `F3` or Quick view to inspect a member. `Backspace` or `..` moves upward and leaves the archive at its root.

| Built-in format | Extensions |
| --- | --- |
| ZIP | `.zip` |
| TAR | `.tar` |
| Gzip TAR | `.tar.gz`, `.tgz` |
| Bzip2 TAR | `.tar.bz2`, `.tbz2`, `.tbz` |

Extensions are case-insensitive. Sorting, filters, hidden-file control, tags, and directory-size calculation work inside archives. Use `F5` to copy selected files or directory descendants to a local destination, with progress, cancellation, and overwrite policies.

Archive mounts are read-only. Move, delete, rename, edit, mkdir, and copying into them are blocked. The command prompt, Find, directory tree, external panelize, and adding the current directory to the hotlist require a local directory.

### Reading and caching

ZIP listings read metadata without decompressing payloads; extraction decompresses selected entries. Plain TAR reads headers and seeks past payloads. A compressed TAR without a saved index requires an initial cancelable decompression scan. rc builds indexes without writing a full decompressed TAR or an extracted directory tree.

Subsequent gzip reads resume from checkpoints; bzip2 reads use block indexes. Reading a member can still decode preceding bytes within its checkpoint interval or block. Indexes are shared between panels and reused for navigation and reads.

The in-memory cache retains up to eight recent indexes with a soft 64 MiB budget. Unix metadata caches persist under `$XDG_CACHE_HOME/rust-commander/archive-indexes`, or `~/.cache/rust-commander/archive-indexes` when unset. Disk caching has soft limits of 64 indexes and 256 MiB, with a 64 MiB per-index limit. Larger indexes remain usable in memory.

Source identity, size, and timestamps determine invalidation. Missing, stale, or corrupt cache entries are rebuilt; cache write failures do not block access. Compressed seek checkpoints are rebuilt on the first member read after restarting. Manually reread an open archive after an external change.

### Nested archives and limits

Supported archives can be opened inside archives, up to eight container levels. Inner containers use private temporary files, limited to 512 MiB each and 1 GiB combined. Files are reused while cached and removed on eviction or exit; incomplete files are removed after cancellation or errors. Changes to an enclosing archive invalidate descendants. Extraction cannot overwrite the outer source archive.

ZIP Stored/Deflate and TAR regular files/directories are supported, including GNU long names and PAX paths, sizes, and modification times. Encrypted ZIP payloads, archive symlinks/hard links, sparse files, and special files cannot be viewed or extracted. Unsafe member paths are omitted. Unix member paths retain native bytes; unsupported names or destination encodings report errors.

## Connect to remote files and helpers

These Unix mounts support browsing, filtering, tagging, previews, directory sizes, and `F5` copies to local directories. They are read-only: uploads, remote editing, deletion, renaming, and shell commands within a mount are unavailable. Links and special files have backend-specific read restrictions described below.

Use **Command / Active VFS list** (`Ctrl-X a`) to reopen, reconnect, or close a mount. Up to 16 connections are listed. Leaving through `..` keeps the mount available. Closing cancels its jobs and dependent mounts and returns affected panels to their containing location.

**Options / Virtual FS** controls new archive, helper, and remote mounts. Disabling a type leaves existing mounts usable until closed. Relative Quick CD and View file paths stay within their typed location; Quick CD suggestions are disabled there.

### SFTP and SSH Shell links

Choose **Left / Right / SFTP link**, enter `[user@]host[:port]`, and supply the directory separately. Bracket IPv6 addresses. SSH aliases, configuration, keys, and agents are supported. Authentication is noninteractive, and host-key verification is mandatory. Verify the host and arrange working SSH authentication before connecting. Agent forwarding and local SSH commands are disabled.

**Shell link** uses the same connection fields and authentication, running an in-memory helper on a Unix host with Python 3.6 or later. It works without a server SFTP subsystem and installs nothing remotely.

Both stream regular-file reads and preserve native filename bytes. Links and special files cannot be read or copied. Each RPC has a 30-second deadline; directory listings have five minutes. Listings allow up to 100,000 entries and 16 MiB of metadata; metadata expires after 30 seconds.

Interrupted or failed operations discard the connection and reconnect on the next operation. Rescan clears metadata and the idle connection. Reconnect cancels pending jobs for that mount and refreshes its panels. SFTP change checks depend on server attributes, including second-resolution modification time; Shell links also use device, inode, and nanosecond timestamps.

### FTP and FTPS

Choose **FTP link** and enter the address and directory separately:

| Address | Behavior |
| --- | --- |
| `[user@]host[:port]` or `ftpes://...` | Explicit TLS, default port 21 |
| `ftps://...` | Implicit TLS, default port 990 |
| `ftp://host[:port]` | Anonymous plain FTP only |

Authenticated connections require TLS on control and data channels, with certificate and hostname verification. Store credentials in a regular `~/.netrc` owned by your user with no group/other permissions, typically mode `600`. The file must be at most 64 KiB; symlinks are rejected. A username in the address selects that host's login. Plain FTP never reads the credential file. Curl configuration and proxy environment settings are disabled.

Servers must support MLSD with type and regular-file size facts. CR, LF, and NUL in names are unsupported. Listings allow 100,000 entries, a 16 MiB response, and 16 MiB metadata. Transfers have a five-minute deadline and stop after 30 seconds without progress.

Reads stream without temporary downloads and compare metadata before and after reading. Each operation opens a fresh connection. Reported links and special files cannot be read or copied, although servers may expose followed links as ordinary files. Rescan and Reconnect clear the 30-second metadata cache; Reconnect also cancels jobs and refreshes panels.

### MC extfs helpers

Installed helpers add formats such as 7z, RAR, RPM, DEB, ar, and cpio through `u7z`, `urar`, `rpm`, `deb`, `uar`, and `ucpio`. Quick CD accepts paths such as `/path/package/u7z://subdirectory` and standalone prefixes such as `rpms://`.

Discovery checks absolute directories in `RC_EXTFS_PATH`, then the `rust-commander/extfs.d` and `mc/extfs.d` directories beneath `$XDG_DATA_HOME` (default `~/.local/share`), followed by common system and Homebrew MC locations.

Helpers use MC's `list`/`copyout` protocol, so previews materialize a selected member privately. Limits are five minutes per helper, 16 MiB listings, 100,000 entries/64 MiB metadata, and 256 path components. Temporary members allow 512 MiB each and 1 GiB combined. Zero listed size may mean unknown; totals can undercount generated entries. Links and special files cannot be copied. Newline-containing names cannot use this listing format. Install each helper's external dependencies separately.

## Configuration and MC customization

Configure layout, panels, confirmations, appearance, display, and shell behavior through **Options**. Choose **Save setup** to persist changes. Precedence, from lowest to highest, is built-in defaults, saved configuration, environment, then command-line options.

Settings live in `$XDG_CONFIG_HOME/rc/settings.ini`. An unset, empty, or relative `XDG_CONFIG_HOME` uses `~/.config`. Saving through a symlink updates its existing regular target; a dangling link causes an error.

### Appearance, keys, and paths

Import MC's saved skin choice with:

```sh
rc --import-mc-skin
```

This reads `mc/ini` beneath the same configuration root, saves the skin in rc's settings, and exits. Other settings remain separately configured in rc.

**Options / Learn keys** assigns a captured chord in a chosen context. Changes apply immediately; Save setup persists them. Clear a learned command to restore the underlying keymap binding. Bundled defaults live in [`mc.default.keymap`](https://github.com/hbbio/rc/blob/main/crates/core/assets/mc.default.keymap).

Choose **Listing format / User defined** for columns such as `perm size:9 name`. Available fields are `name`, `size`, `mtime`, `perm`, `nlink`, `uid`, `gid`, and `inode`; widths range from 1 to 256. An unsized name fills remaining space. Save setup retains formats per panel.

On Unix, **Encoding** (`Alt-E`) selects filename decoding for listings, sorting, and filtering while operations retain original bytes. It changes filename interpretation only. Editable paths use reversible `\xHH` byte escapes and `\\` for literal backslashes. Preserve those spellings when editing unusual filenames.

### Extensions, menus, and highlighting

The **Command** menu opens the effective extension, user-menu, and highlighting files in your editor. User files beneath the configuration root's `mc/` take precedence over installed defaults. Editing an installed/bundled file creates a private user copy first.

`mc.ext.ini` requires `[mc.ext.ini]` with `Version=4.0`. Ordered Directory, Regex, Shell, and Type matchers choose Open/View/Edit actions, with Include sections and Default fallback. Actions use `/bin/sh` and supported MC macros for filenames, directories, tags, passive-panel entries, prompts, variables, `%view`, and `%cd`. Values are quoted by default; `%0` inserts raw shell source. Templates/arguments are limited to 64 KiB. Here-document templates are unsupported; use a separate script with arguments. INI regexes use Rust regex syntax and require doubled backslashes.

`F2` reads the user menu each time. On Unix, a local `.mc.menu` takes precedence when it is a regular file owned by you or root and has no group/other write permissions. Local symlinks are ignored. User configuration, installed menus, and bundled entries provide fallbacks. Menus require an active local directory. Macros cannot pass virtual files from the passive panel to external actions.

`filehighlight.ini` supplies ordered type, regex, and extension rules. Valid edits reload after the editor closes; invalid highlighting edits retain the previous valid rules. Selected/tagged colors retain precedence.

## Develop and contribute

For development, work from `main`. If you cloned the release tag above, run `git switch main` first.

| Directory | Responsibility |
| --- | --- |
| `crates/app` | Terminal lifecycle, event loop, input normalization |
| `crates/core` | State, commands, routes, jobs, filesystem workflows |
| `crates/platform` | Platform-specific terminal and process integration |
| `crates/shell` | Shell selection, completion, cancellation, Unix PTY transport |
| `crates/ui` | Ratatui rendering and skins |

If your application uses [`rust-commander-ui`](https://crates.io/crates/rust-commander-ui/0.4.0), upgrade Ratatui from 0.28 to 0.30 when moving to 0.4.0. The `rc_ui::render` function now takes a Ratatui 0.30 `Frame`.

[`vfs.rs`](https://github.com/hbbio/rc/blob/main/crates/core/src/vfs.rs) separates local, archive, and mounted identities and provides shared cancelable reads. Only local identities expose native filesystem paths. Archive backends provide metadata/member readers, while compression readers provide indexed seeking. Use these boundaries when extending formats or backends.

With `cargo-nextest` installed, run the CI baseline:

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo nextest run --workspace --all-targets --all-features --locked
```

Additional dependency, security, coverage, and packaging checks live in `scripts/` and `.github/workflows/`. The project is licensed under [GPL-3.0-or-later](https://github.com/hbbio/rc/blob/main/LICENSE) and derives from Midnight Commander.

## Troubleshoot common issues

| Symptom | What to check |
| --- | --- |
| A directory change is missing | Use manual reread; some filesystems lack native notifications. Watch failures appear in the status line and are retried. |
| Shell commands or directory sync are blocked | Switch to the shell and clear unfinished input with `Ctrl-C`. Windows shell integration is deferred. |
| An SSH mount cannot authenticate | Confirm ordinary SSH succeeds with the intended alias/key/agent and a verified host key. rc uses batch authentication. |
| An FTP connection fails | Check curl's FTP/TLS support, the server's MLSD support, TLS verification, and `.netrc` ownership/permissions. |
| An archive or remote file cannot be edited | Copy it to a local directory first. These mounts are read-only. |
| A compressed archive opens slowly | Its initial index scan may need to decompress the stream. The scan is cancelable and later operations reuse indexes. |
| Clipboard copy does nothing | The terminal and any multiplexer must permit OSC 52 writes. Content above 449,991 bytes before encoding is rejected. |
| Settings disappear after restarting | Use Save setup and check the effective configuration root and any settings symlink target. |

Runtime diagnostics go to `rc.log` beside `settings.ini`. Set `RC_LOG_FILE` to change the destination and `RUST_LOG` to change the default `warn` filter. Logs stay out of the terminal interface. When reporting an issue, include your rc version, OS, terminal, relevant operation, and a minimal reproduction; redact sensitive paths or connection details from logs.
