# Metrics and status

Alertivity normally samples about every five seconds. CPU and throughput readings need successive samples to calculate activity, so initial readings can be zero or show that data is being collected.

The overall status follows the highest severity among CPU, memory, disk, and network. **Normal** means all readings are below their elevated thresholds; **Elevated** and **Critical** mean at least one reading reached that level. At equal severity, trigger priority is CPU, memory, disk, then network. A Critical reading describes activity above a configured threshold, rather than proving a hardware fault.

## Default system thresholds

| Metric | Elevated at | Critical at | Measurement |
| --- | --- | --- | --- |
| CPU | 50% | 80% | Total system processor utilization |
| Memory | 70% | 85% | Used physical memory as a share of total |
| Disk | 30 MB/s | 120 MB/s | Combined read and write throughput |
| Network | 5 MB/s | 20 MB/s | Combined receive and send throughput |

Values below the elevated threshold are Normal. Threshold comparisons include the boundary: CPU at 80% is Critical with the defaults. MB/s uses decimal megabytes (1 MB = 1,000,000 bytes), not megabits. Change these values under **Settings → Thresholds**; process detection has separate controls.

## Reading limitations

Memory usage is calculated from physical memory minus free and inactive pages. It is not the same measurement as Activity Monitor’s Memory Pressure graph. Network totals exclude loopback and several virtual/tunnel interface types to avoid double counting; they are not a per-app traffic meter or a connection speed test. Disk activity is throughput, not remaining storage space.

Some unavailable system readings retain their last usable value. In particular, the provider can retain the preceding disk reading when a new sample reports zero. A flat reading therefore deserves comparison with Activity Monitor before drawing conclusions.

Auto switch chooses a **Critical** metric, using the priority above, after two consecutive matching samples. When none is Critical, it returns to the chosen default after the same sampling check. It does not select by comparing raw numbers across incompatible units.

See [Settings](https://github.com/nobbbbby/Alertivity/wiki/Settings) and [Notifications and permissions](https://github.com/nobbbbby/Alertivity/wiki/Notifications-and-Permissions).
