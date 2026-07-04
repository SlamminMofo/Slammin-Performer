# Slammin Performer

![Slammin Performer main GUI](images/main-gui.png)

Slammin Performer is a multi-slot NAM performance host for players who want to move between complete amp/IR setups quickly. It provides a 12-slot player rack, per-slot model and IR loading, per-slot enable and gain controls, MIDI learn, preset recall, oversampling, tuning, and input/output management in one stage-focused interface.

This repository is the public release and download page. Source code is maintained privately.

![Slammin Performer settings](images/settings.png)

## Downloads

Get the latest installers and checksums from the [Releases](https://github.com/SlamminMofo/Slammin-Performer/releases) page.

V1.0.0 provides:

| Platform | Format | File |
| --- | --- | --- |
| Windows | VST3 x64 | `SlamminPerformer-V1.0.0-Windows-VST3-x64.zip` |
| macOS | AUv2 universal | `SlamminPerformer-V1.0.0-macOS-AU.zip` |

## Installation

Windows:

1. Download and unzip the Windows VST3 package.
2. Copy `Slammin Performer.vst3` to `C:\Program Files\Common Files\VST3`.
3. Rescan plugins in your DAW.

macOS:

1. Download and unzip the macOS AU package.
2. Copy `Slammin Performer V1.0.0.component` to `~/Library/Audio/Plug-Ins/Components`.
3. Rescan Audio Units or restart your DAW.
4. If macOS blocks the local build because of quarantine, run:

```sh
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Slammin Performer V1.0.0.component"
```

## Core Workflow

Use the central rack to build a set of up to 12 model/IR combinations. Each slot can load its own `.nam` model and optional `.wav` IR, be enabled or bypassed, and receive its own gain trim. The Player control selects the active slot, and the player cycler can step through slots during a performance.

Input and Output set the overall gain structure around the rack. The tuner can be enabled from the lower-left control area. Preset controls save and recall full performance setups.

## Oversampling

Slammin Performer uses model-aware oversampling for the NAM processing path. At 2x through 32x, the neural model runs at the selected multiple of its native rate with convolution dilation scaled to preserve timing and response. This is better suited to neural amp captures than a simple post-model resampling wrapper.

The Multicore section includes Off, On, and Player modes. Player mode is designed for the rack workflow, where the active player context matters for distributing work cleanly.

## MIDI Control

The settings page provides MIDI Target, MIDI, Learn, and Clear controls. Targets include preset navigation, player slot navigation, player cycler, slot enable, model/IR toggles, per-slot core assignment, per-slot slim control, and per-slot gain. Program Change messages can recall preset slots.

## Presets

The built-in preset cycler provides 31 slots, numbered `0` through `30`. A preset stores the player rack, model and IR paths, slot settings, gain structure, MIDI settings, and performance controls.

The plugin also maintains an external preset-bank file in its application settings folder, so you can build reusable performance databases outside a single DAW project.

## Credits

Slammin Performer is based on [NeuralAmpModelerPlugin](https://github.com/sdatkinson/NeuralAmpModelerPlugin/) and the Neural Amp Modeler ecosystem.

[www.neuralampmodeler.com](https://www.neuralampmodeler.com/)
