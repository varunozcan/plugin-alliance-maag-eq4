<h1 align="center">Plugin Alliance Maag Eq4 - Analog Air EQ Plugin on Windows 10/11</h1>

<p align="center"><i>A four-band equalizer modeled on the Maag EQ4 hardware, built around the fixed Air Band and low/mid frequency controls. This page covers requirements, settings, shortcuts, command-line flags, and Windows troubleshooting.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Plugin Alliance Maag Eq4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://varunozcan.github.io/plugin-alliance-maag-eq4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Plugin Alliance Maag Eq4 is a parametric equalizer plugin for VST, VST3, AAX, and AU hosts, with the Windows build targeting 64-bit Windows 10/11. It reproduces the Maag EQ4 hardware topology, including the fixed-frequency Air Band shelf used widely for vocal and mix brightness.

### What It Does

The plugin exposes low-frequency, low-mid, mid, and Air Band controls with stepped detents on some bands, plus output gain and phase inversion. The Air Band offers selectable fixed frequencies rather than a swept shelf, which keeps behavior consistent across reference sessions.

### Who It Is For

Tracking and mixing engineers use Maag Eq4 on lead vocals, snare, and full mix buses where a small Air Band boost adds presence without harsh upper-mid buildup. Mastering engineers use the low-frequency controls for broad tonal shaping.

### What Ships in the Build

The Windows installer registers VST3 and AAX builds, installs the Plugin Alliance installer service, and provides a plugin mirror for VST2 hosts. Presets are bundled with the plugin and synchronized through the Plugin Alliance account.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 2-core x86-64, SSE2 | 4-core x86-64, AVX2 |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x720, 100% scaling | 1920x1080, 125% scaling or lower |
| Storage | 500 MB free | 1 GB free on system drive |
| Host format | VST3 or AAX-capable host | VST3 host with sidechain support |

## Key Features

* **Air Band Shelf** , boosts the top end at fixed frequencies (2.5 to 40 kHz) using the hardware's Air Band circuit model.
* **Low Frequency Controls** , shape sub and low bands with independent gain and frequency detents.
* **Low-Mid and Mid Bands** , adjust body and bite with narrow to broad Q selection.
* **Output Gain Trim** , compensate level after Air Band boosts without affecting EQ curve.
* **Phase Invert** , flip polarity on the processed path for drum and multi-mic alignment checks.
* **Plugin Alliance Preset Library** , browse and load factory and user presets inside the plugin UI.
* **A/B Comparison** , toggle two parameter snapshots to compare tonal choices.

## Configuration

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\Plugin Alliance\MaagEq4\` | User settings, window size, and UI state |
| `%APPDATA%\Plugin Alliance\MaagEq4\Presets\` | User-created preset files |
| `%PROGRAMDATA%\Plugin Alliance\MaagEq4\` | Shared factory preset cache and license token |
| `%PROGRAMFILES%\Plugin Alliance\MaagEq4\` | Installed binaries and plugin mirror |
| `%LOCALAPPDATA%\Plugin Alliance\Installer\Logs\` | Installer and updater logs |
| `%APPDATA%\Plugin Alliance\Account\` | Cached account and activation metadata |

| Setting | Default | Notes |
|---------|---------|-------|
| UI scale | 100% | Adjustable per user; higher values increase memory use |
| Air Band frequency | 10 kHz | Selectable range 2.5 to 40 kHz |
| A/B snapshot | Slot A | Toggle with the on-screen A/B control |
| Preset autosave | Off | Persists last-loaded preset per host session |
| Update channel | Stable | Options: Stable, Beta |
| Log level | Info | Debug increases log verbosity for support cases |
| Telemetry | On | Anonymous usage stats; can be disabled in account settings |

## Engine Comparison

| Engine | CPU per instance (typical) | Latency (samples) | Oversampling | Best for |
|--------|---------------------------|-------------------|--------------|----------|
| VST3 (native) | 0.8 to 1.4% at 44.1 kHz | 0 | Off | Mixing on modern hosts |
| VST2 (mirror) | 1.0 to 1.8% at 44.1 kHz | 0 | Off | Legacy hosts without VST3 |
| AAX Native | 1.2 to 2.0% at 44.1 kHz | 0 | Off | Pro Tools sessions |
| VST3 with oversampling (host) | 3.0 to 5.5% at 44.1 kHz | 32 to 64 | 2x | Mastering and high-rate playback |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Toggle A/B snapshot | `A` |
| Reset focused parameter to default | `Double-click` |
| Fine-adjust focused knob | `Shift + drag` |
| Enable or bypass Air Band | `B` |
| Invert phase | `P` |
| Load next factory preset | `Right arrow` |
| Load previous factory preset | `Left arrow` |
| Open plugin settings | `Gear icon` |
| Resize UI to preset scale | `Ctrl + Alt + 1` |
| Close plugin window | `Esc` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--install` | `<path>` | Runs the silent installer against a specified plugin path |
| `--uninstall` | none | Removes VST3, VST2, and AAX registrations |
| `--preset-batch` | `<folder>` | Converts a folder of presets to the current plugin format |
| `--license-refresh` | none | Forces a re-check of the Plugin Alliance license token |
| `--log-level` | `info\|debug\|warn` | Sets log verbosity for the helper binary |
| `--ui-scale` | `<50-200>` | Overrides the persisted UI scale at launch |
| `--list-formats` | none | Prints detected plugin formats and versions |
| `--no-telemetry` | none | Disables telemetry for the session |

```
"MaagEq4Helper.exe" --install "C:\Program Files\Common Files\VST3" --log-level debug --no-telemetry
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | General failure |
| 2 | Invalid argument or path |
| 3 | License validation failed |
| 4 | Plugin registration error |

## Troubleshooting

### Plugin Does Not Appear in Host

The VST3 or AAX build is installed but the DAW scan does not list it.
1. Confirm the plugin files exist under `%PROGRAMFILES%\Plugin Alliance\MaagEq4\`.
2. Force a re-scan in the host's plugin manager, or clear the host plugin cache.
3. Check that the host is 64-bit; the Windows build does not ship a 32-bit binary.
4. Run `MaagEq4Helper.exe --list-formats` and verify VST3 or AAX is reported.

### GUI Is Blurry or Oversized After Display Scaling

The plugin window does not render crisply on high-DPI displays.
1. Right-click the plugin UI and open the settings panel.
2. Set UI scale to match the host DPI, or launch with `--ui-scale 100`.
3. Restart the host so the setting is applied at next load.
4. If the issue persists, set the host's process DPI awareness to Per-Monitor v2.

### Air Band Boost Distorts on Hot Signals

Air Band boosts push the output past 0 dBFS in the host.
1. Reduce the output gain trim before increasing the Air Band.
2. Confirm no pre-plugin clipping on the channel; add input trim upstream.
3. Avoid stacking Air Band with additional high shelves on the same bus.
4. For high-rate sessions, enable host oversampling and re-check levels.

### License Not Detected After Update

The plugin reports a missing or expired license after a Plugin Alliance update.
1. Sign out and back in to the Plugin Alliance account inside the plugin UI.
2. Run `MaagEq4Helper.exe --license-refresh`.
3. Confirm `%APPDATA%\Plugin Alliance\Account\` is writable by your user.
4. If offline activation is required, re-import the offline token from the account page.

## FAQ

### Does the Air Band change frequency based on the source?

No. Air Band uses fixed frequency detents from 2.5 to 40 kHz, and the shelf shape is fixed by the hardware model. Choose the detent that matches the source rather than automating frequency.

### Can I run multiple instances in one session?

Yes. The plugin is lightweight enough for dozens of instances at 44.1 or 48 kHz. If you enable host oversampling, budget CPU per instance accordingly, especially on mix buses.

### Is there a 32-bit build for older Windows hosts?

No. The current Windows installer provides only 64-bit VST3, VST2, and AAX builds. For 32-bit hosts, use a bit-bridge host or migrate the session to a 64-bit DAW.

## Notes

Plugin Alliance Maag Eq4 is a trademark of Plugin Alliance and its licensors. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Product behavior, presets, and settings may differ by release version and host application.