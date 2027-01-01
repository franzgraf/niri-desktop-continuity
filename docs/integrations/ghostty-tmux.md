# Ghostty and tmux integration

This guide describes how to use Niri Desktop Continuity (NDC) with Ghostty and tmux.

The integration allows NDC to restore individual Ghostty windows connected to their original tmux sessions instead of opening unrelated terminal shells.

## 1. Architecture

The integration has four responsibilities:

1. **tmux-resurrect** restores tmux sessions, windows, panes and layouts.
2. **Ghostty launcher** creates a dedicated tmux session for each new Ghostty window and identifies that session through an environment variable.
3. **Restore prerequisite** ensures that tmux restoration has completed before desktop restoration starts.
4. **NDC** restores Ghostty windows and reconnects them to their original tmux sessions.

NDC does not restore tmux sessions or panes itself.

## Prerequisites

- Niri Desktop Continuity installed and configured.
- Ghostty configured to use the launcher described below.
- tmux installed; a tmux server must be available before NDC restores terminal windows.
- tmux-resurrect configured to save and restore tmux state.

Optionally, tmux-continuum can automate periodic saves and restoration
when the tmux server starts. Ensure automatic restoration is enabled
if using this approach.

## 2. Ghostty launcher

Create a launcher script, for example `~/.local/bin/ghostty-tmux`:

```bash
#!/bin/bash
set -e

session=$(tmux new-session -d -P -F '#{session_name}')
export NDC_TMUX_SESSION="$session"
exec tmux attach-session -t "=$session"
```

Make it executable:

```bash
chmod +x ~/.local/bin/ghostty-tmux
```

Configure Ghostty to start this launcher instead of starting tmux directly.

For example, the Ghostty configuration can use:

```ini
command = /home/USER/.local/bin/ghostty-tmux
```

Replace `USER` with the appropriate account name.

Each invocation creates a separate tmux session. The launcher exports `NDC_TMUX_SESSION` before attaching to that session.

The exact-session target (`=SESSION`) prevents ambiguous session-name matching.

NDC's restoration command attaches to an existing session directly and does not invoke this launcher.

## 3. How NDC identifies the tmux session

When capturing a terminal window, NDC examines the terminal's process tree and identifies its tmux client process.

It reads the explicit `NDC_TMUX_SESSION` marker from:

```text
/proc/PID/environ
```

NDC uses this marker to construct a restoration command equivalent to:

```bash
env NDC_TMUX_SESSION=SESSION \
    tmux attach-session -t =SESSION
```

This preserves the association between the Ghostty window and its tmux session.

The marker must be present in the tmux client process environment
when that process is started. Exporting it in the launcher before
executing the tmux client ensures that NDC can read it from
`/proc/PID/environ`.

NDC does not infer the session from terminal titles or guess which session should be attached.

If the association is missing or ambiguous, NDC uses an unknown restoration recipe rather than silently attaching to an incorrect session.

## 4. Restore ordering

The tmux server and its sessions must be available before NDC restores the corresponding Ghostty windows.

A typical restoration sequence is:

1. The graphical session starts.
2. A tmux server is available.
3. tmux-resurrect restores the saved tmux state.
4. A prerequisite service waits until the required tmux state is ready.
5. NDC restores the Ghostty windows.
6. Each Ghostty window attaches to its associated tmux session.

A user-level systemd service can implement the prerequisite.

The NDC restore service can then declare:

```ini
[Unit]
Requires=niri-tmux-restore-before-ndc.service
After=niri-tmux-restore-before-ndc.service
```

This drop-in establishes the dependency and ordering.

`Requires=` also means that NDC restoration will not proceed if the prerequisite service fails.

The prerequisite service is an integration-specific component and
is not provided by NDC. It must coordinate with the chosen tmux
restoration mechanism and verify that restoration has completed.

The `After=` dependency provides ordering; it does not itself wait
for tmux-resurrect to finish. That readiness check is the
responsibility of the prerequisite service.

### Important considerations

The prerequisite must verify that tmux restoration has actually completed. Merely checking whether the tmux server exists is insufficient: the server can be running while the expected sessions and panes are still being restored.

The prerequisite should:

- Wait for the expected sessions to appear.
- Verify relevant pane counts and layouts when necessary.
- Have a bounded timeout.
- Exit successfully only when the required state is ready.
- Avoid modifying an already-running tmux server's restored state.

The expected sessions and layouts are user-specific. They should be configured by the user rather than hard-coded into NDC.

## 5. Responsibilities and limitations

| Component | Responsibility |
|---|---|
| tmux-resurrect | Restores tmux state |
| Ghostty launcher | Creates and identifies tmux sessions |
| systemd prerequisite | Coordinates restoration order |
| NDC | Restores terminal windows and session associations |

The integration does not make NDC responsible for restoring terminal applications or reconstructing tmux panes. Those remain the responsibility of tmux and its plugins.

## 6. Troubleshooting

### Ghostty opens but attaches to the wrong session

Check that the launcher exports the correct `NDC_TMUX_SESSION` value and that the restoration command uses an exact session target:

```bash
tmux attach-session -t =SESSION
```

### NDC restores before tmux sessions are available

Check the prerequisite service:

```bash
systemctl --user status niri-tmux-restore-before-ndc.service
journalctl --user -u niri-tmux-restore-before-ndc.service
```

Then check the NDC restore service:

```bash
systemctl --user status niri-desktop-continuity-restore.service
journalctl --user -u niri-desktop-continuity-restore.service
```

### Session association is unavailable

Verify that the tmux client process has the expected environment marker:

```bash
tr '\0' '\n' < /proc/PID/environ | grep '^NDC_TMUX_SESSION='
```

Replace `PID` with the tmux client process ID.

## 7. Scope

This is an optional integration pattern for users combining NDC, Ghostty and tmux.

The Ghostty launcher and systemd prerequisite are user configuration examples. They are not required for users who do not use tmux.
