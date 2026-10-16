# Notifications and permissions

## Enable alerts

Choose notification setup in the welcome guide or open **Settings → Notifications**. Allow notifications when macOS asks and enable Alertivity’s notification toggle. Denying permission does not stop monitoring.

If permission was denied, open **System Settings → Notifications → Alertivity** and enable the desired delivery options. Alertivity refreshes authorization when it becomes active again. The app can open System Settings, with guidance to the relevant section, rather than relying on a private settings URL.

## When an alert is eligible

A system metric must remain Critical for the configured sustained-activity duration (60 seconds by default). If multiple metrics are Critical, the selected trigger follows CPU → memory → disk → network priority. The duration restarts when that selected trigger changes or no eligible Critical reading remains.

In a source build, a process can also qualify after sustained CPU or memory activity above its detection limits. Process details and actions are available only when process sampling is available. App Store builds use system alerts.

Notifications share a ten-minute throttle within a running app session. A new qualifying condition can therefore wait behind a previous notification. Sampling cadence also affects timing; this is not an exact countdown. macOS notification settings and Focus can affect what you see or hear after a notification is submitted.

## Other permissions

Monitoring runs locally. Notification permission is optional. Launch at login may require approval in macOS Login Items. In a source build, revealing a process in Activity Monitor uses System Events and may prompt for Automation or Accessibility access. Grant access for the action you intend to use, then retry it. These permissions do not unlock App Store process monitoring.

Process notifications can contain a process name and resource usage. Review macOS notification preview settings if that information should not appear on the lock screen.

See [Troubleshooting](https://github.com/nobbbbby/Alertivity/wiki/Troubleshooting) for missing alerts and process actions.
