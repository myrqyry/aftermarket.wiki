# Troubleshooting

- Missing enhancement: confirm it is enabled for the relevant target and verify the matching OBS/Qt ABI.
- AudioBus route seems wrong: inspect Advanced Audio Properties and the native monitoring mode. Independent device sends require Audio Monitor.
- Changes do not apply to an unfamiliar dialog: Aftermarket intentionally declines unsupported targets rather than editing arbitrary settings.
- Dock layout is difficult to recover: use a verified workspace checkpoint or native layout tools; review the recovery guide before editing configuration manually.
- Runtime evidence is primarily Linux/X11, OBS 32.2 and Qt 6.4.2. Companion plugins and other platforms have separate requirements; no production binary-release guarantee.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/aftermarket/issues)

---

Documented against [public source 2333edc](https://github.com/myrqyry/aftermarket/tree/2333edc574da9e42cea5cff457995e23d7c0a471) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/aftermarket/blob/main/README.md).
