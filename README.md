# Brainhero Orbit: working software, again

**Have a Brainhero Orbit EEG headband in a drawer?** The official app stopped being
maintained when the company behind it closed, and the headband went quiet with it.

I have mine streaming again, on a Mac, with my own software. No vendor app, no cloud,
no account.

![Live dashboard with a Brainhero Orbit (demo signal)](docs/dashboard-focused.png)

## What works

- **Connects to the Orbit** over Bluetooth and streams all 4 EEG channels at 250 Hz.
  Tested on real hardware: a clean stream with no lost or corrupted frames.
- **Live dashboard in the terminal:** filtered EEG per channel, band power
  (delta, theta, alpha, SMR, beta), and relaxed / drowsy / focused trends.
- **Personal calibration:** a short eyes-open and eyes-closed baseline, so every
  readout is compared with *your* resting brain, not a generic average.
- **Several focus measures** you can switch between live, including the engagement
  index and the classic theta/beta and SMR neurofeedback measures.
- **Signal quality and artifacts:** contact per electrode, an impedance check, and
  detection of blinks and muscle noise, so tensing your forehead doesn't count as
  "focus".
- **Recording:** raw EEG, features and markers saved to local files for your own
  analysis. Nothing leaves your computer.
- **Brainhero Atlas** (the 22-channel cap) works too.

| Calibration | Relaxed, eyes closed |
|---|---|
| ![Calibration](docs/calibration.png) | ![Relaxed state with strong alpha](docs/dashboard-relaxed.png) |

*The screenshots use the built-in demo signal, so they show no one's real brain data.*

## Where to get it

The software is not public. It's a personal project, and the Orbit had to be
reverse-engineered for interoperability with a device I own.

If you own an Orbit (or an Atlas) and want to use it again, or you're working on
something similar, **get in touch:** open an
[issue in this repository](../../issues/new) and tell me what you have and what you'd
like to do with it.

## Small print

- Independent hobby project. Not affiliated with, endorsed by, or supported by
  Brainhero or its successors. "Brainhero", "Orbit" and "Atlas" are used only to
  name the devices.
- Contains no vendor firmware, app code or other vendor material.
- Not a medical device. For self-experimentation, learning and fun.
