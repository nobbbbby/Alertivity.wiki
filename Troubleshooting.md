# Troubleshooting

## The menu bar indicator is missing

Reopen Alertivity, open Settings, enable the menu bar indicator, and disable the option that shows it only during high activity. That option requires Critical status. A hidden Dock icon does not mean the app has quit.

## I receive no notifications

Check both Alertivity’s notification toggle and macOS authorization under System Settings → Notifications → Alertivity. Check Focus and notification delivery options. Allow the selected metric to remain Critical for the configured duration; the default is 60 seconds. A change in selected Critical trigger restarts that timer. A previous notification blocks further submissions for ten minutes within the app session.

## Detection or processes are missing

The App Store target does not support process sampling. For a non-sandboxed source build, wait for sustained CPU or memory activity above the Detection limits, check ignored executable paths, and inspect logs if sampling fails. System thresholds are separate from process limits. Granting Accessibility permission does not add process features to the sandboxed build.

## Readings differ from Activity Monitor

Compare the same interval and units. Memory percentage is not Memory Pressure; network totals exclude several virtual interfaces; disk is combined throughput rather than capacity. Initial rate measurements need successive samples, and some sampling failures or zero disk readings retain prior values. See [Metrics and status](https://github.com/nobbbbby/Alertivity/wiki/Metrics-and-Status).

## Activity Monitor opens without finding the process

Check System Settings → Privacy & Security → Accessibility and Automation for the source build and System Events. Retry after granting any requested access. You can search manually in Activity Monitor if UI automation fails or the process has already exited.

## Launch at login does not work

Check the General tab in Alertivity and System Settings → General → Login Items. macOS may need approval. If registration fails, the app refreshes the toggle to reflect the system state.

## The welcome guide or a setting is different

This documentation follows the current source checkout. An installed Store version can lag behind it. The current guide can be reopened through Help → Getting Started…; skipping it does not reset preferences.

## Report a problem

Use the [repository issue tracker](https://github.com/nobbbbby/Alertivity/issues). Include the app version/build variant, macOS version, steps, expected and observed behavior, relevant settings, and whether it reproduces. For a source build, include the commit ID. Console.app can filter Alertivity logs by subsystem `com.Nobby.Alertivity` (sandboxed) or `com.Nobby.Alertivity.standalone` (source build), and categories `lifecycle`, `metrics`, `notifications`, or `reviews`. Review logs and screenshots before sharing them; remove private process paths and unrelated personal information.
