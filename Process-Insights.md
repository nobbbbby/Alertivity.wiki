# Process insights

Process features require the **non-sandboxed source build** and successful process sampling. The App Store build monitors system activity and does not expose process detection or actions.

## Find sustained activity

Open the menu bar to see qualifying high-activity processes. The default limits are CPU at least 80% or memory at least 25%, sustained for 60 seconds. The list is limited to twelve processes. A brief spike, a process below the thresholds, or a newly launched process may not appear yet. CPU and memory drive detection; this is not a per-process network or disk activity list.

Adjust the CPU and memory limits under **Settings → Detection**, and the duration under **Settings → Notifications**. Changing detection settings or ignore rules clears accumulated process detection timing, so qualifying activity must build up again.

## Actions

- **Show in Activity Monitor** opens Activity Monitor and attempts to search for the process. macOS may require Automation or Accessibility permission for System Events.
- **Add to Whitelist** saves the normalized executable path as an ignore rule. Future processes with that same path are excluded until the rule is removed from Settings → Detection. Ignore rules do not lower system metrics or suppress system Critical alerts.
- **Force Quit Process** attempts to terminate the process. The implementation sends `SIGTERM` first and attempts `SIGKILL` if that call fails; it does not wait and escalate based on whether the app exits. Save work and identify the process before using it, because termination can lose unsaved data.

macOS can refuse termination for a process you do not control. If an action has no effect, use Activity Monitor to inspect the current process and check permissions. The displayed process may have exited since it was sampled.

See [Troubleshooting](https://github.com/nobbbbby/Alertivity/wiki/Troubleshooting).
