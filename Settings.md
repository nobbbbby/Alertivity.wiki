# Settings

## General

Use the General tab to hide the Dock icon or launch Alertivity at login. Login registration uses macOS `SMAppService`; macOS may require approval under **System Settings → General → Login Items**. Section names can vary by macOS version.

## Menu bar

Choose whether the indicator is visible, select Status or a specific metric as the default, and choose whether metric symbols accompany values. Auto switch temporarily follows Critical metrics and enables metric symbols. The option to show the indicator only during high activity displays it only at **Critical** status; Elevated activity does not make it visible.

If the indicator disappears, reopen Alertivity and use Settings to enable it and turn off the high-activity-only option.

## Thresholds

System thresholds are available in both targets. Each metric has an Elevated and Critical value. CPU and memory accept 1–100%; disk and network accept 0.1–100,000 MB/s. Elevated must be strictly below Critical. Invalid edits show an explanation and preserve the last valid configuration. **Reset to Defaults** restores all system thresholds.

Lower thresholds make the app flag more activity; higher thresholds make it flag less. These values affect system severity, menu bar auto switch, and critical system alerts. They do not change the process detection limits.

## Notifications and Detection

The Notifications tab enables alerts and selects the sustained-activity duration: 30, 60, 120, 240, or 600 seconds. The default is 60 seconds. macOS authorization is a separate requirement.

Detection appears only when process sampling is available. Its CPU and memory limits control the high-activity process list and process alerts. Defaults are 80% CPU and 25% of physical memory. CPU accepts 1–100%; memory accepts 5–50%. Ignored executable paths can be removed here to resume detection.

See [Process insights](https://github.com/nobbbbby/Alertivity/wiki/Process-Insights) for ignore behavior and [Notifications and permissions](https://github.com/nobbbbby/Alertivity/wiki/Notifications-and-Permissions) for alert timing.
