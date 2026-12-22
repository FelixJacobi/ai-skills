---
name: codex-profile-threads
description: Locate, inspect, or continue an existing Codex thread in another local CODEX_HOME, including aip profiles and their app-server daemons. Use when an exact thread ID is known but the current instance cannot load it.
---

# Codex threads across local profiles

1. Keep the requested UUID. A `thread not loaded` response from the current app server only describes that server. Use `aip list` to identify the profile when aip is available. If the owner is unclear, look for the exact ID in the candidate profile's session index or rollout filenames. A mention of the UUID in another thread's transcript or tmux scrollback does not establish ownership.
2. Check the owning profile's running daemon from a subshell. For an aip profile named `work`:

   ```sh
   (
     eval "$(aip env codex work)"
     codex app-server daemon version
   )
   ```

   Use the returned `socketPath` when the status is `running`. For a profile managed without aip, run the same daemon command with its verified `CODEX_HOME`. Resolve the socket through the daemon output so that a changing socket name under the temporary directory does not affect the workflow.
3. For a read-only status check, connect to the Unix socket using a WebSocket client. The daemon socket expects an HTTP WebSocket upgrade on `/` and JSON-RPC as WebSocket text frames. Send `initialize`, wait for its response, send the `initialized` notification, then send `thread/read` with `includeTurns: false`. Use the returned thread ID and status. For example, send these messages in sequence:

   ```json
   {"id":1,"method":"initialize","params":{"clientInfo":{"name":"profile-thread-check","version":"1.0"}}}
   {"method":"initialized"}
   {"id":2,"method":"thread/read","params":{"threadId":"<exact UUID>","includeTurns":false}}
   ```

   If checking a tmux pane as well, verify its Codex process belongs to the same profile. Read only the profile-related environment variables you need. A TUI can be open while the thread is idle, so report the work status separately from the presence of the frontend.
4. To continue interactively, reuse the existing matching frontend if available. For a stopped thread, use the profile's regular launcher with the exact ID, for example `aip run codex work resume "$thread_id"`. From within tmux, use `aip run --no-tmux codex work resume "$thread_id"` in the intended pane to avoid nesting.
5. For an authorized follow-up through the daemon, check `codex queue --help` for the installed version. Where supported, run `codex queue --remote "unix://${socket_path}" --thread "$thread_id" --message "$prompt"` in the owning profile's environment. Use `--resume` when the request calls for starting an idle thread. A successful queue operation can still report a failed resume, so verify the thread status before saying that work started.
