Omaquota's first tagged release brings CLIProxyAPI usage and per-subscription quota to the Omarchy bar. v1.1.0 is a minor bump from the previously untagged 1.0.0 manifest, covering the features added during development; existing settings remain compatible.

## In this release

- A keyboard-driven dashboard with rolling 24-hour and 7-day usage, request failures, latency, time to first token, top models and estimated cost.
- Separate uncached input, output, cache-read and cache-write accounting. The bar can show new input plus output, split input/output, requests, estimated cost, or just an icon; cache figures remain in the tooltip.
- Per-account quota windows and reset times for Claude, Codex and xAI, with provider summaries, account-name redaction and accounts ordered by remaining primary-window headroom. The bar warns when a primary Claude or Codex window has 10% or less remaining.
- Cached quota lookups, rate-limit backoff and stale-data indicators. xAI billing distinguishes weekly credits, monthly and on-demand caps, and accounts with no metered cap.
- Pricing from models.dev, refreshed every six hours and refreshed early for unfamiliar models, with a 15-minute retry floor. Unknown prices are marked as unpriced rather than presented as free.
- Seven days of local hourly usage history, optional import from an existing cap-token-usage-tracker, and explicit notes while rolling windows fill or imported estimates remain in view.
- Configurable bar icons, a full-width open-panel underline, and an invented demo fleet for screenshots. Demo mode suspends fetching; IPC can change the metric and icon without saving settings or discarding the demo.

## Install and use

Requires the Omarchy shell/plugin system, Python 3 and curl.

```sh
omarchy plugin add https://github.com/njpatel/omaquota.git --enable
~/.config/omarchy/plugins/njpatel.omaquota/bin/omaquota-setup
omarchy restart shell
```

Setup asks for the proxy URL and its plaintext management key, not the hash in the proxy's configuration. Enable `usage-statistics-enabled` on the proxy and `remote-management.allow-remote` when connecting from another machine.

Click the bar widget to open the panel. Use `e` for account/provider views, `t` for 24h/7d, `h` to redact names, `r` to cycle the bar metric, `i` to cycle the icon, `Enter` to refresh, and `j`/`k` to scroll.

## Important accounting limits

**Usage and cost figures remain indicative.** Token and cost accounting is still being verified against real traffic; this release does not remove the README's warning. The quota panel is unaffected by that accounting caveat.

The proxy's usage queue is **pop-on-read**: run exactly one consumer. Set `redis-usage-queue-retention-seconds` to **3600** in the proxy's `config.yaml`; the default of 60 seconds can discard records between refreshes and cause undercounting. A fresh installation's rolling windows fill as records arrive.

Cost is an estimate at [models.dev](https://models.dev) list prices, not an invoice or subscription charge. Context-tier and service-tier surcharges are not included.

## Credits

Created and developed by [Neil Patel (@njpatel)](https://github.com/njpatel). The history also credits Claude Fable 5 and Claude Opus 5 for co-authored work, and Pateltron (`pateltron[bot]`) for contribution-review documentation and release preparation.
