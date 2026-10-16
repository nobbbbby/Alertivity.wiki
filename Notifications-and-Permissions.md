# Notifications and permissions

## Enable alerts

Use the [notification configuration paths](https://github.com/nobbbbby/Alertivity/wiki/Settings#notifications) to enable Alertivity’s toggle and macOS delivery. When authorization has not been requested, choose **Set Up Notifications…** in the app, then respond to the macOS authorization prompt. Denying permission leaves monitoring available.

After a denial, change authorization in macOS System Settings. Alertivity refreshes it when the app becomes active again. Focus and macOS delivery options can affect what you see or hear after a notification is submitted.

## When an alert is eligible

A system metric must remain Critical for the selected High activity duration. The timer restarts when the selected Critical trigger changes or no eligible Critical reading remains. Selection follows the [metric priority](https://github.com/nobbbbby/Alertivity/wiki/Metrics-and-Status).

When available, sustained [process activity](https://github.com/nobbbbby/Alertivity/wiki/Process-Insights#find-sustained-activity) can also qualify. Both kinds of notification share a **ten-minute throttle within a running app session**. A qualifying condition during that interval does not generate an immediate second submission. Sampling cadence also affects timing; this is not an exact countdown.

The duration choices and default are listed once in [Settings](https://github.com/nobbbbby/Alertivity/wiki/Settings#notifications). The rationale for these attention limits is in [Design decisions](https://github.com/nobbbbby/Alertivity/wiki/Design-Decisions#spend-attention-carefully).

## Permissions by task

| Task | Permission or approval |
| --- | --- |
| Display local system readings | Notification authorization is not required. |
| Deliver alerts | macOS notification authorization, in addition to the app toggle. |
| Start at login | macOS may require Login Items approval; follow the [General settings paths](https://github.com/nobbbbby/Alertivity/wiki/Settings#general). |
| Reveal a process in Activity Monitor | System Events may require Automation or Accessibility approval; follow [process action troubleshooting](https://github.com/nobbbbby/Alertivity/wiki/Troubleshooting#activity-monitor-opens-without-finding-the-process). |

Process notifications can include an executable’s name and resource usage. Review macOS notification preview settings if that information should not appear on the lock screen.
