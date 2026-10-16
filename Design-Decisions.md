# Design decisions

Alertivity aims to help someone notice unusual activity, understand the signal, and decide whether to investigate. The rationale below interprets the current implementation and its documented onboarding choices; it does not claim user-research findings or a future product commitment.

## Make the first glance useful

The menu bar starts with one status, then exposes individual readings and process actions on demand. Taking the highest metric severity prevents a busy resource from disappearing inside an average. A fixed tie-break order keeps the selected trigger predictable.

**Trade-off:** a single status compresses detail. “Critical” means a configured activity threshold was reached; it cannot diagnose a fault. Keep the metric explanation close to the status. See [Metrics and status](https://github.com/nobbbbby/Alertivity/wiki/Metrics-and-Status).

## Spend attention carefully

Sampling, sustained-activity qualification, a notification throttle, and a short auto-switch confirmation reduce reactions to brief spikes. Auto switch follows Critical readings, keeping routine activity from constantly replacing the chosen default.

**Trade-off:** detection and delivery are delayed, and an alert is not guaranteed for every event. The shared throttle can suppress another qualifying condition. Preserve visibility of current readings so users can inspect activity while alerts are quiet. Timing belongs in [Notifications and permissions](https://github.com/nobbbbby/Alertivity/wiki/Notifications-and-Permissions#when-an-alert-is-eligible).

## Separate system health from process investigation

System thresholds answer “How busy is my Mac?” Process limits answer “Which executable has stayed busy enough to investigate?” Ignoring an executable removes it from process detection while its usage still contributes to the system readings.

**Trade-off:** users have two sets of controls to understand. Keep their labels and explanations distinct; a whitelist must not make overall activity appear lower. The sandboxed target’s system-only behavior reflects its runtime restrictions, rather than a permission that users can unlock through Accessibility. See [Getting started](https://github.com/nobbbbby/Alertivity/wiki/Getting-Started#choose-a-build) for availability.

## Make setup optional and reversible

Monitoring starts without completing onboarding or granting notifications. Style exploration requires **Use This** to save, while the guide’s auto-switch toggle applies immediately. Skipping and replaying preserve preferences.

**Trade-off:** mixing preview and immediate controls requires clear feedback. Keep the apply action near the preview and explain which choices save immediately. Offer permission in the context of enabling alerts, and keep the guide reachable through Help. These choices follow the documented intent of brief, optional onboarding with deferred customization; see the [first-launch walkthrough](https://github.com/nobbbbby/Alertivity/wiki/Getting-Started#first-launch).

## Let users adapt sensitivity without accepting invalid states

Editable thresholds acknowledge that normal workloads differ. Valid changes apply immediately; invalid pairs leave the last valid configuration active. Reset to Defaults offers a recovery path.

**Trade-off:** a partially edited form may differ from active settings. Keep the validation explanation visible so users understand why a reading has not changed. Keep configuration instructions in [Settings](https://github.com/nobbbbby/Alertivity/wiki/Settings#system-thresholds).

## Prefer platform behavior and visible limits

Native Settings access, macOS notification authorization, and login-item registration let the operating system own approval and delivery. Process investigation offers inspection and exclusion alongside termination.

**Trade-off:** macOS can refuse an action or alter notification presentation, and process information may become stale between sampling and action. Explain those limits where the action is used. The current termination implementation has no wait-and-escalate policy; its exact signal behavior is documented in [Process insights](https://github.com/nobbbbby/Alertivity/wiki/Process-Insights#actions).

## Questions for future changes

Before changing these behaviors, ask: Does this make the first glance clearer? Does it justify another interruption? Can a user explore or recover safely? Is the active configuration understandable? Does the explanation match both build variants? Treat the answers as review criteria, then validate the resulting behavior rather than assuming the rationale proves usability.
