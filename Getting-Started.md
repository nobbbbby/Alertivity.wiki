# Getting started

## Choose a build

| Capability in the current source | App Store / sandboxed target | Non-sandboxed source target |
| --- | --- | --- |
| CPU, memory, disk, and network monitoring | Yes | Yes |
| System status, menu bar customization, system thresholds | Yes | Yes |
| Sustained critical activity notifications | Yes | Yes |
| High-activity process list and process notifications | Unavailable | Yes, when process sampling is available |
| Process detection thresholds, ignore rules, and process actions | Unavailable | Yes, when process sampling is available |

The current app targets require **macOS 14 (Sonoma) or later**. Store releases may have different requirements and features from the source checkout.

For the distributed app, use [Alertivity on the Mac App Store](https://apps.apple.com/app/alertivity/id6756399719). For process features, follow the [source build instructions](https://github.com/nobbbbby/Alertivity/wiki/Developer-Guide).

## First launch

1. Open Alertivity and find its indicator in the macOS menu bar.
2. The optional welcome guide previews the menu bar style. Choose **Use This** to save a previewed style; browsing styles alone does not change your preferences.
3. Continue to notification setup if you want alerts. Permission is requested only after an explicit action.
4. Choose **Done**, **Skip for Now**, or close the guide. Monitoring continues either way.

Reopen the guide through **Help → Getting Started…**. Replaying it preserves existing preferences. The auto-switch option in the guide applies immediately; preview style choices apply only through **Use This**.

## Everyday use

Open the menu bar indicator to read the system summary and individual metrics. Open **Settings** to choose a default indicator, configure notifications, and adjust thresholds. Preferences are saved locally; valid system threshold edits apply immediately.

The interface supports English, German, French, Japanese, and Simplified Chinese.

Next: [Metrics and status](https://github.com/nobbbbby/Alertivity/wiki/Metrics-and-Status) · [Settings](https://github.com/nobbbbby/Alertivity/wiki/Settings)
