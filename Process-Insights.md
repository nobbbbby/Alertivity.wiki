# Process insights

Use the non-sandboxed build for process investigation; compare availability in [Getting started](https://github.com/nobbbbby/Alertivity/wiki/Getting-Started#choose-a-build).

## Find sustained activity

Open the menu bar to see processes that qualify through sustained CPU or memory activity. Detection limits and duration are configured through the [Settings paths](https://github.com/nobbbbby/Alertivity/wiki/Settings#process-detection-and-whitelist). A brief spike or newly launched process may not qualify yet. Changing detection limits, duration, or ignore rules restarts accumulated process timing.

The list contains at most twelve candidates. It does not measure per-process network or disk activity, and the current menu hides the process section when disk is the selected system trigger. If the section is empty, check [Troubleshooting](https://github.com/nobbbbby/Alertivity/wiki/Troubleshooting#detection-or-processes-are-missing).

## Actions

| Action | Behavior and limits |
| --- | --- |
| Show in Activity Monitor | Opens Activity Monitor and attempts to search for the process. macOS can require approval for System Events. |
| Add to Whitelist | Saves the normalized executable path, excluding future matching processes from detection. Its resource usage still counts in system readings. Use the [whitelist settings](https://github.com/nobbbbby/Alertivity/wiki/Settings#process-detection-and-whitelist) to remove a rule. |
| Force Quit Process | Attempts termination. Save work and identify the process first; unsaved data can be lost. |

The termination implementation sends `SIGTERM` first, then attempts `SIGKILL` only if that call fails. It does not wait and escalate based on whether the process exits. macOS can refuse termination, and the displayed process may have exited since sampling. If an action has no effect, inspect the current process in Activity Monitor.

Keeping system readings independent of process exclusions is intentional in the current behavior; [Design decisions](https://github.com/nobbbbby/Alertivity/wiki/Design-Decisions#separate-system-health-from-process-investigation) explains the trade-off.
