# Settings

Open **Alertivity’s menu bar indicator → Open Settings…**. The paths below start from that Settings window and use the English interface labels. Select the named tab, then find the control shown at the end of the path.

This guide follows the current source checkout; the installed Store release may differ. Detection requires the non-sandboxed build and available process sampling.

## General

| What you want to configure | Path | What to do |
| --- | --- | --- |
| Dock visibility | Settings → General → Hide app icon in Dock | Enable to hide the Dock icon; disable to show it. |
| Automatic startup | Settings → General → Launch at login | Enable to start Alertivity when you log in. |

If macOS requires login-item approval, open **Apple menu → System Settings → General → Login Items** and approve Alertivity. macOS section names can vary by version.

## Menu bar

| What you want to configure | Path | What to do |
| --- | --- | --- |
| Indicator visibility | Settings → Menu Bar → Show indicator | Enable to show the menu bar indicator. |
| Default reading | Settings → Menu Bar → Default icon type | Choose Status, CPU, memory, disk, or network. |
| Automatic metric selection | Settings → Menu Bar → Auto switch to busiest metric | Enable to follow a Critical metric; otherwise the selected default is used. |
| Show only during Critical activity | Settings → Menu Bar → Only show on high activity | Enable to hide the indicator unless overall status is Critical. Elevated activity does not make it visible. |
| Metric symbols | Settings → Menu Bar → Show metric icon | Choose whether a symbol accompanies the metric value. With auto switch enabled, symbols stay on and this control cannot be edited. |

For an indicator that stays visible, enable **Settings → Menu Bar → Show indicator** and disable **Settings → Menu Bar → Only show on high activity**. If the indicator is already hidden, reopen Alertivity to access Settings.

## System thresholds

Open **Settings → Thresholds**, then edit the Elevated and Critical columns for the relevant row:

| What you want to configure | Path | Allowed values |
| --- | --- | --- |
| System CPU severity | Settings → Thresholds → System CPU → Elevated / Critical | 1–100% |
| System memory severity | Settings → Thresholds → System memory → Elevated / Critical | 1–100% of physical memory |
| Disk activity severity | Settings → Thresholds → Disk throughput → Elevated / Critical | 0.1–100,000 MB/s, combined reads and writes |
| Network activity severity | Settings → Thresholds → Network throughput → Elevated / Critical | 0.1–100,000 MB/s, combined receives and sends |
| Restore system threshold defaults | Settings → Thresholds → Reset to Defaults | Select the button to reset all four metrics. |

These controls are available in both targets. Elevated must be strictly below Critical. Valid edits apply immediately; invalid edits show an explanation and preserve the last valid configuration.

Lower thresholds flag more activity; higher thresholds flag less. System thresholds affect severity, menu bar auto switch, and critical system alerts. Process detection uses separate limits. See [Metrics and status](https://github.com/nobbbbby/Alertivity/wiki/Metrics-and-Status) for defaults and measurement details.

## Notifications

| What you want to configure | Path | What to do |
| --- | --- | --- |
| App notification toggle | Settings → Notifications → Enable system notifications | Enable alerts in Alertivity. macOS must also allow notifications. |
| Sustained-activity duration | Settings → Notifications → High activity duration | Choose 30, 60, 120, 240, or 600 seconds; the default is 60 seconds. |
| macOS notification delivery | Apple menu → System Settings → Notifications → Alertivity | Allow notifications and choose delivery options. This is a macOS setting, outside Alertivity’s Settings window. |

The duration also controls sustained process detection when available. Alerts share a ten-minute throttle within an app session. See [Notifications and permissions](https://github.com/nobbbbby/Alertivity/wiki/Notifications-and-Permissions) for permission setup and timing.

## Process detection and whitelist

These paths appear only when process sampling is available in the non-sandboxed build.

| What you want to configure | Path | What to do |
| --- | --- | --- |
| Process CPU limit | Settings → Detection → CPU threshold | Enter 1–100%; the default is 80%. |
| Process memory limit | Settings → Detection → Memory threshold | Enter 5–50% of physical memory; the default is 25%. |
| Exclude an application or executable | Settings → Detection → Whitelist → Add | Choose an application or executable file, then confirm Add. |
| Resume detection for an ignored process | Settings → Detection → Whitelist → the process’s minus button | Remove its saved executable-path rule. The button’s accessibility label is Remove ignored process. |

Changing detection limits or whitelist rules restarts accumulated process detection timing. Ignored processes still contribute to system metrics. See [Process insights](https://github.com/nobbbbby/Alertivity/wiki/Process-Insights) for process actions and limitations.
