# cmux-backlog

Working folder for putting the Backlog.md board inside cmux: opened from the sidebar or a key, without leaving the agents. Started 2026-12-12 (Archie with Claude).

The cmux source is a separate clone at `~/Coding/cmux` (upstream `manaflow-ai/cmux`; the terminal version is the `cmux-tui/` folder). The Backlog.md fork it shows is `~/Coding/backlog.md`, branch `archie-comments`. The comment relay that feeds the board is `~/Coding/agent-desk/comment-relay/relay.py`.

## Goal

From anywhere in cmux, one click in the sidebar or one key opens the task board for the project you're in. You see at a glance what needs you (questions, To Review, answered comments), and you can go from a task to its agent and back.

## Decision so far

**Approach 3: build it into cmux** (Archie, 2026-12-12), over the two cheaper approaches (below). The interface flow is agreed (next section). Not built yet.

### The approaches considered

1. **A Board workspace, using cmux as it is.** A workspace called Board whose tab runs `backlog board`; the relay posts cmux notifications on it so its sidebar row gets an unread mark. No changes to cmux or Backlog.md. Rejected as the end state, kept as a fallback.
2. **The web board in a cmux browser tab** (`backlog browser`). Mouse and drag and drop, but a second interface without the fork's changes (comment icons, preview strip, comment key). Rejected.
3. **Built into cmux.** A board pop-up over the current view, opened by a key or a sidebar item, live counts in the sidebar ("3 to review · 1 question"), and jumps between a task and its agent's pane. Chosen. The most work, and means keeping a patched cmux up to date.

## Interface flow (agreed 2026-12-12)

Agreed with Archie in a grilling session; the terms are defined in [GLOSSARY.md](GLOSSARY.md).

### Opening and closing

- `Ctrl-b b` (free in cmux; `Ctrl-b B` is the browser prompt) or the **Board button** toggles the **Board view**.
- The Board view fills everything except the sidebar. Toggling it off puts back exactly what was there.
- Inside it, `q` and `Esc` also hide it. Where the board uses `Esc` itself (closing a pop-up, cancelling a search or a move), it keeps that meaning; `Esc` hides the view only at the top level.

### Which board

- The **Project** of the active pane decides the Board. From a pane outside any project, the view says "no board here".
- Each project's board keeps running in the background, so it reopens instantly with the same selection and filters.

### Between tasks and agents

- `g` on a task closes the Board view and focuses the **Lane agent**'s tab (the `g` key is in the fork, added by the backlog-agents agent on 2026-12-12).
- `Ctrl-b b` from a Lane agent's pane opens the Board with that agent's task selected; from any other pane, where you left it.
- Clicking a workspace or an agent in the sidebar closes the Board view and goes there.
- The mouse works inside the Board view (cmux forwards it, as for panes; the fork reads SGR mouse since 2026-12-12).

### Signals while the board is closed

- **Board button**: top of the sidebar. "Board" when nothing waits; "Board · 2" in the attention colour when 2 **Needs-you items** wait; highlighted while the Board view is open.
- **Status bar**: counts for the current pane's project, such as "2 to review · 1 question".
- **Notifications**: the relay posts a cmux notification when an agent asks a question or a task reaches To Review. An answered comment only changes the counts.
- **Sound**: cmux's bell, switched on in `~/.config/cmux/cmux-tui.json` (`notifications.bell: true`, 2026-12-12). It rings for every cmux notification, agents' finished turns included; Archie accepted that for now. Konsole sounds only if its own bell is set to make a sound. Not chosen: a notify command in the patch (desktop banner with sound) and teaching cmux about Konsole.

### Patch or config

| Needs the cmux patch | Config and our scripts |
|---|---|
| The Board view layer: fills all but the sidebar, keeps running, takes keys and mouse | The bell |
| The Board button with a live count | The status-bar counts (`status_bar` `run` segment) |
| `q`/`Esc` hiding the view | The relay's notifications for questions and To Review |
| Sidebar clicks closing the view | |
| Opening on the Lane agent's task | |

## Findings (checked 2026-12-12)

### Where the source is

- Repo: <https://github.com/manaflow-ai/cmux>, terminal version in [`cmux-tui/`](https://github.com/manaflow-ai/cmux/tree/main/cmux-tui) (linked from <https://cmux.com/docs/tui>). Rust workspace, crates in `cmux-tui/crates/`: `cmux-tui`, `cmux-tui-core`, `cmux-pty`, `cmux-remote`, `cmux-remote-protocol`, `cmux-terminal-client`, `cmux-wg`, `ghostty-vt`, `ghostty-vt-sys` and others. These match the crate paths inside the installed binary (`strings ~/.cmux/bin/cmux`).
- Licence: GPL-3.0-or-later for the main project (`LICENSE`, `README.md` line 540). The server software (`web/`, Cloudflare workers, relay services) is Business Source License 1.1. A patched build for our own use is fine; publishing a modified version would have to be GPL too.
- The installed build is commit `70f31a8a5503` (2026-11-25, from `cmux skill show`). It's in the clone and only 7 commits behind `main` in `cmux-tui/` (clone made 2026-12-12 at `927be3c50fc`).
- Build: Rust 1.95.0 (`cmux-tui/rust-toolchain.toml`; rustup and cargo are installed here), Zig 0.16.0 and the `ghostty` submodule (`cmux-tui/README.md`: "Builds need Zig 0.16.0, a Rust toolchain, and the `ghostty` submodule initialized"). cmux.com/docs/tui still says Zig 0.15.2; the repo README is newer. Zig isn't installed yet (`sudo dnf install -y zig`; Fedora has 0.16.0). Commands: `cd cmux-tui && cargo build -p cmux-tui`, tests `cargo test`, smoke scripts `python3 scripts/smoke-tui.py` and `scripts/smoke-attach.py`.
- Set up 2026-12-12: branch `archie-board` in `~/Coding/cmux` at the installed commit `70f31a8a5503`, the `ghostty` submodule checked out, Rust 1.95.0 installed through rustup.

### What cmux can already do without a patch

From [`cmux-tui/docs/configuration.md`](https://github.com/manaflow-ai/cmux/blob/main/cmux-tui/docs/configuration.md) and [`spec/plugins.md`](https://github.com/manaflow-ai/cmux/blob/main/cmux-tui/spec/plugins.md). The config file is `~/.config/cmux/cmux-tui.json` (JSON; it doesn't exist here yet; `cmux server reload-config` applies changes).

- **User commands with keys:** `commands[]` = `{id, name, run (argv), keys, cwd}`, up to 32. "Pressing a bound chord runs the argv as a new PTY tab in the active pane, exactly like `cmux run`." The child gets `CMUX_TUI_SOCKET`, so a script can drive the CLI (focus an existing Board tab instead of opening a second one).
- **Sidebar buttons:** a sidebar view's `actions` can include `"command:<id>"`, which "pins a user command from the top-level `commands` section as a button". So a **Board** button in the sidebar is config only.
- **Sidebar plugins:** `sidebar.plugin.command` runs a program in a PTY that replaces the sidebar. Mouse input isn't forwarded to it ("in this round"), and it replaces the built-in workspace list, so it's a poor fit for the board itself.
- **Agents in the sidebar:** the workspace list already shows each agent's state and an attention queue (blocked, done, working, idle); clicking a row focuses that agent's tab.
- **Status bar:** `status_bar.left/right[].run` runs a program every 5 s (by default) and shows its last line. That's a place for live counts ("3 to review · 1 question") with no patch.
- **Overlays exist** in the TUI (`crates/cmux-tui/src/ui/overlay.rs`: toast, menu, shortcut help, prompt, pairing dialog), but none hosts a terminal. A board pop-up means a new overlay that hosts a PTY. That's the core of the patch.

So most of what approach 3 asked for can be config, before any patch: a sidebar button and a key that open or focus the board, and counts in the status bar. What needs the patch is the **pop-up over the current view** (instead of a tab) and anything the sidebar should draw itself.

## Challenges

### Usability

- **Keys:** a cmux key must avoid keys the board, Claude and the shell use (arrows, `q`, `C`, `/`, Tab). Prefix chords (`Ctrl-b` then a key) avoid that; check `docs/keyboard.md` for free keys.
- **Space:** the board needs width (four columns and the preview strip). A pop-up should cover most of the screen; a narrow split brings back cut-off titles.
- **Focus:** opening the board never moves Archie's view on its own; notifications only mark.
- **Several projects:** a board belongs to one repo. It should follow the active pane's folder (user commands already default to it).
- **One shared state:** the board, the relay and the agents all write the task files; the board must refresh itself.
- **Mouse:** the fork's mouse now works in panes (SGR mouse fix, 2026-12-12). A sidebar plugin wouldn't get mouse input; a pop-up has to forward it.

### Technical

- **Keeping a patched cmux:** cmux changes daily (thousands of commits). Keep the patch small, on a branch, and rebase it; prefer config and the public CLI wherever they're enough.
- **Building:** needs Zig 0.16.0 and the Ghostty submodule; the Rust and Zig build is heavy.
- **Hosting a PTY in an overlay:** pane PTYs run on the server and the TUI client renders them, so the pop-up needs the same server-owned surface path panes and the sidebar plugin use, including resize and key and mouse forwarding.
- **Linking tasks and panes:** reuse the relay's mapping (the task's lane = the agent's tab name; `.git/agent-desk/agents.json`), not a second one.
- **Two parallel efforts in the fork:** another agent ("backlog-agents") is changing the board in `~/Coding/backlog.md` (agents' questions, a `g` key to jump to an agent). Coordinate builds and installs.

## Patch design (2026-12-12)

From a read of the source on branch `archie-board` (commit `70f31a8a5503`). Paths are under `~/Coding/cmux/cmux-tui/crates/`; line numbers are at that commit.

### Model: the sidebar plugin

The sidebar plugin is already a long-lived terminal program owned by the cmux server, which the TUI draws, focuses and feeds keys to (`cmux-tui-core/src/mux.rs`: `SidebarPluginRuntime` 1904, `spawn_sidebar_plugin_surface` 8730, `ensure_sidebar_plugin` 12627; server command `sidebar-plugin`, `server.rs:1097`; TUI side `app.rs:3518`, 15152–15209; drawing `ui/sidebar.rs:565`). The Board view copies it, with four differences: it draws over the content area instead of the sidebar, it gets the mouse, it has one program per **Project** instead of one in total, and it has its own action.

### Server (`cmux-tui-core`)

- `Mux` gets `boards: Mutex<HashMap<PathBuf, BoardRuntime>>`, keyed by the project root, modelled on `SidebarPluginRuntime` (surface, last size, last error, failures, retry time).
- A new server command `board-surface {root, argv, cols, rows, relaunch}` makes sure that project's board program is running, spawned as an auxiliary daemon-owned surface (`Surface::spawn_auxiliary_at_cell_pixels`, `surface.rs:2387`), and resizes it if it is. The argv travels in the request (no new owner config). It needs entries in `spec/commands.md` and `spec/inventory.json` (CI checks them).
- Board programs live on the server, so they survive the TUI detaching and keep running while hidden.

### TUI (`cmux-tui`)

- **Action** `toggle-board` (`config.rs`: `enum Action` 1666, `define_named_action_definitions!` 1969, `action_definitions()` count at 2156, definition and inventory matches), bound by default to prefix `b` in `Keys::default` (2913). Handled in `run_action_for_pane_with_prefix` (`app.rs:20213`) and listed in `action_is_frontend_local` (25065).
- **Which project:** `App::focused_surface_cwd()` (`app.rs:14715`), then walk up to the nearest `backlog.config.yml` (or `backlog/config.yml`). None found: "no board here".
- **State, client-side:** `board_visible`, `board_surface`, `board_root`, plus a `FocusTarget::Board` (`app.rs:4275`), like `sidebar_visible` and `sidebar_plugin_surface`.
- **Drawing:** in `ui/mod.rs:149`, a `draw_board(app, frame) -> bool` branch next to `draw_machine_transition` (187), which already takes over `content_area`, clears `pane_areas` and prunes hits at draw time. Because that happens after `sync_layout`, the hidden panes keep their sizes (clearing `pane_areas` in `sync_layout` would release their size leases).
- **Keys:** in `handle_direct_keyboard_to_inner` (`app.rs:18766`), when the board has focus, forward to the board surface (like `forward_sidebar_key`, 21248); the prefix still reaches cmux. `q` and `Esc` stay with the board program, which tells cmux to hide the view (below).
- **Mouse:** route clicks and the wheel inside the content area to `forward_pty_mouse_to_surface(board_surface, content_area, …)` (22355).
- **Sidebar clicks:** in `handle_left_down_with_admission` (22885), a click on a workspace or agent row hides the view first; a click on the Board button toggles it.
- **Board button:** a sidebar action `toggle-board`; its label is built every frame (`sidebar_action_rows`, 10614), so it can read "Board · 2". Pinned at the top of the workspace view through `sidebar.views[].actions` with `actions_position: "top"` (needs `sidebar.views` set in our config).
- **Exit:** if a board program exits, handle it in the `SurfaceExited` path (13636) like the plugin, and restart it on the next toggle.
- **Resize:** re-assert the board's size when the view is shown again (`reassert_visible_surface_sizes`, 17237).

### Board side (`~/Coding/backlog.md`)

- **Hide on q and Esc:** inside cmux (`CMUX_BOARD=1` in its environment), `q` and top-level `Esc` run `cmux board hide` instead of quitting. That needs a small CLI or socket verb `board-hide`; or the board writes an escape sequence cmux watches for. To decide when building.
- **Open on the agent's task:** cmux passes the active pane's tab name when showing the board (a new verb `board-select <lane>`, or an escape sequence typed into the board), and the board selects that lane's In Progress or To Review task.
- **`g`** already exists (backlog-agents, 2026-12-12): it focuses the agent's tab through the cmux CLI; it must also hide the Board view.

### The count

cmux knows nothing about tasks. The count comes from `.git/agent-desk/agents.json` and the task files, which the relay already reads: the relay writes a small `needs-you.json` (count per project root), and cmux reads it when drawing the button (cached, re-read at most every few seconds). The status-bar segment reads the same file through a `run` command.

### Order of work

1. Baseline: build cmux unchanged at `70f31a8a5503` and run it, to check the build works.
2. Server: `BoardRuntime` and the `board-surface` command.
3. TUI: `toggle-board`, the Board view drawing, keys and mouse, a hard-coded project to start with.
4. Project from the active pane, sidebar clicks, the Board button with its count, `needs-you.json` from the relay.
5. Board side: hide on `q`/`Esc`, open on the agent's task, `g` hides.

## Next steps

## Progress (2026-12-12)

Written on branch `archie-board` in `~/Coding/cmux` (uncommitted); compiles, and 60 targeted tests plus the spec inventory and SDK schema checks pass. Run live on 2026-12-12 under a separate session (`--session board-test`, inside a detached tmux, 160×40) against the orwin board: `Ctrl-b b` shows and hides it, keys and mouse clicks reach it, a sidebar click hides it, `q` and `Esc` hide it (with the fork's change), reopening keeps the selection, and a pane outside a project shows "No board here".

- **Server:** `mux/board.rs` (`BoardRuntime`, `ensure_board`, one board per project root, `CMUX_BOARD=1` and `CMUX_BOARD_ROOT` in its environment); the `board-surface` command in `server.rs`, `spec/commands.md`, `spec/inventory.json` and `spec/sdk-schema.json`.
- **TUI:** `app/board.rs` (state, project root lookup, show and hide, key and mouse forwarding, sidebar clicks hide the view); `toggle-board` action on `Ctrl-b b`; `draw_board` in `ui/mod.rs`; docs in `docs/keyboard.md` and `docs/configuration.md`. The board program is `backlog board`, or `$CMUX_BOARD_COMMAND`.
- **Hide request:** the board sets its terminal title (OSC 2) to `cmux-board:hide:<n>`, a new `<n>` each time; cmux hides the view when it sees a new one. In the fork (`src/ui/board.ts`, uncommitted): `q` and `Esc` do this when `CMUX_BOARD=1`, `C-c` still quits, and `G` (from the backlog-agents session) hides the view after jumping to the agent's tab.
- **Board button:** a built-in row, "▤ Board", on the workspace rail's first row under its top pad; "▤ Board · N" when N **Needs-you items** wait. A click toggles the view. The count is `needs_you.count` in `<git common dir>/agent-desk/agents.json`, which the comment relay now writes (agents waiting on Archie, plus tasks at To Review, each task once). Answered comments aren't counted, because the board keeps showing ↩ Answered after the task is Done. cmux re-reads the project and count every 3 s. Checked live 2026-12-12: "▤ Board · 1" with one agent waiting, and clicks toggle the view.
- **Worktrees:** the fork now runs every command in a git linked worktree against the main checkout (`BACKLOG_WORKTREE_LOCAL=1` opts out), so an agent's task edits reach the board. Installed 2026-12-12.
- **Still to do:** install it in place of the running cmux (needs a server restart); open on the agent's task; a status-bar segment.
