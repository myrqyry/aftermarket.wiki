# Feature guide

### Mixer and AudioBus
Click **AudioBus** at the bottom of Audio Mixer to show the track/monitoring patchbay. Select an audio source and click a destination or drag a wire. These connections edit native OBS track assignments (1–6), not a new DSP graph. The headphones node controls native monitoring. Click **Audio Mixer** to return. Optional independent playback-device sends require the separate Audio Monitor plugin; its filters handle the actual audio.

### Mix with knobs
Enable the desired rotary mixer controls. Gain, pan and sync operate native source settings. Double-click resets gain to 0 dB, pan to center and sync to 0 ms. Right-click sync for exact milliseconds; hold Shift while dragging for fine adjustment. The sync indicator can turn continuously, but the stored offset is clamped. Mixer menu options include channel order, automatic grid and output loudness configuration. The loudness dots use EBU R128 measurements, not channel peaks.

### Organize the workspace
Use Workspace to manage per-dock rules, saved dock arrangements and appearance. The Action Strip provides quick actions; Cue Deck and Command Center offer navigation/control workflows. Contextual notes, source inspector and native filter graph help navigate existing OBS objects. Use the detailed user guide for each feature's scope and shortcuts.

### Reuse source and filter settings
In supported Properties or Filters dialogs, use the preset strip to Save a named preset and explicitly Load it. Selecting a name is not an apply action. Whole filter chain mode works in native Filters List view. Source OK/Cancel semantics differ from filters, which apply live; the preset overflow menu has its own scoped undo. Preset files may contain credentials, private text or paths: keep them local.

### Create a recovery checkpoint
Open **Tools → Aftermarket → Workspace → Dock layouts → Workspace checkpoints…**. A named checkpoint saves the active collection and documented Aftermarket settings. Restore docks only when the required docks exist. Export scene or recovery files for careful offline recovery; this is not a full live restore or backup of profiles, media or third-party binaries.

## Detailed references

- [README](https://github.com/myrqyry/aftermarket/blob/2333edc574da9e42cea5cff457995e23d7c0a471/README.md)
- [user guide](https://github.com/myrqyry/aftermarket/blob/2333edc574da9e42cea5cff457995e23d7c0a471/docs/user-guide.md)
- [dock layouts](https://github.com/myrqyry/aftermarket/blob/2333edc574da9e42cea5cff457995e23d7c0a471/docs/dock-layouts.md)
- [ci](https://github.com/myrqyry/aftermarket/blob/2333edc574da9e42cea5cff457995e23d7c0a471/docs/ci.md)
- [README](https://github.com/myrqyry/aftermarket/blob/2333edc574da9e42cea5cff457995e23d7c0a471/docs/screenshots/2026-11-30/README.md)

---

Documented against [public source 2333edc](https://github.com/myrqyry/aftermarket/tree/2333edc574da9e42cea5cff457995e23d7c0a471) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/aftermarket/blob/main/README.md).
