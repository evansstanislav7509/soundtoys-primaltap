<h1 align="center">Soundtoys Primaltap - Modeled Dual Delay Plugin for Windows 10/11</h1>

<p align="center"><i>Soundtoys Primaltap is a delay plugin that recreates the character of early digital delay hardware, complete with its unusual clocking behavior. It is aimed at mixers, producers, and sound designers who want echo effects that color and reshape a sound rather than simply repeat it.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Primaltap on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://evansstanislav7509.github.io/soundtoys-primaltap/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Primaltap

Soundtoys Primaltap is a modeled dual delay plugin from Soundtoys, a company known for hardware-inspired effects processors. What sets it apart from ordinary delay plugins is its variable sample rate clocking, which lets the delay time change the pitch and texture of repeats the way vintage digital units did, rather than offering clean, sterile echoes.

The plugin was built for studio mixing and sound design work on Windows 10 and 11, where it runs inside a DAW as a VST or AAX effect. It sits on insert slots alongside your EQ, compression, and reverb, and it accepts any audio you route through it, from a single vocal take to a full drum bus. Sessions that already rely on Soundtoys plugins will find it fits the same installation and preset workflow.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 | Quad-core or better |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB free for plugin files | 500 MB free, SSD |
| Host | VST3 or AAX compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Delays incoming audio through two independent delay lines with separate time and feedback settings.
* Alters the sample rate clock in real time to bend pitch and smear repeats as the delay time moves.
* Drives the input stage to add saturation and grit before the signal reaches the delay lines.
* Adjusts grain size to break repeats into coarse or fine fragments for lo-fi and glitch textures.
* Modulates delay time with an LFO for chorus-like movement, vibrato, and drifting echoes.
* Routes feedback between the two delays to build cascading, self-reinforcing repeat patterns.
* Saves and recalls full plugin states as presets inside your DAW session.

## Why It's Useful

Most delay plugins give you clean repeats, and that is fine until you want an echo that feels like part of the instrument. Primaltap's clocking behavior means that when you move the delay time, the pitch of the repeats slides with it, which is the sound of early digital hardware pushed past its limits. If you have ever tried to fake that wobble with automation on a clean delay, you know it never quite lands.

It is also useful when a part needs to sit back in the mix without disappearing. The input drive and grain controls let you dirty up the repeats so they occupy their own space instead of competing with the dry signal. For sound design, short grain settings turn a simple vocal or synth note into stuttered, broken textures that would otherwise take a sampler and a lot of editing to produce.

Finally, it removes the need to chain several plugins to get an interesting echo. Drive, modulation, filtering, and feedback routing all live in one window, so tweaking a delay is a matter of turning a few knobs rather than rebuilding a signal chain each time.

## Getting Started

1. Run the Soundtoys installer and let it place the VST3 and AAX files in their default locations, then restart your DAW so it rescans plugins.
2. Create an audio track, open the insert menu on that track, and load Primaltap from the Soundtoys folder.
3. Set the mix knob to roughly 30 percent so the dry signal stays present while you audition the effect.
4. Pick a delay time with the time control, then nudge it slowly and listen for the pitch shift as the clock adjusts.
5. Raise the feedback knob until the repeats sustain the way you want, then save the result as a preset with the DAW's preset menu.

## Common Tasks

**Set up a tempo-synced echo.** Enable sync in the plugin, choose a note division such as a dotted eighth, and adjust feedback so the repeats decay over two or three taps. This is the go-to setting for vocals and lead lines.

**Create a lo-fi tape-style delay.** Lower the grain size and push the input drive until the repeats break up, then add a small amount of LFO movement to the delay time. The result sits behind the dry signal with a worn, unstable character.

**Build a pitch-bending transition.** Automate the delay time knob across a build or breakdown so the repeats slide in pitch as the section changes. Keep feedback moderate so the effect resolves cleanly when the automation stops.

**Design a stutter texture from a single hit.** Set a very short delay time, raise feedback near self-oscillation, and sweep the grain control while the source plays. Print the result to a new track if you want to edit the stutter further.

## FAQ

### Does Primaltap sync its delay time to the host tempo?

Yes, the plugin includes a sync mode that locks delay time to your DAW's tempo, with note divisions from whole notes down to short subdivisions. You can also switch sync off and set time freely when you want the pitch artifacts that come with unsynced changes.

### Can I use Primaltap on more than one track in the same session?

You can load as many instances as your CPU can handle, and each instance keeps its own settings. Many users run one instance on a vocal and another on a guitar or synth bus, then save each as a separate preset.

### What is the difference between the two delay lines?

Each delay line has its own time and feedback controls, and the routing options let feedback from one line feed the other. That cross-feedback is what produces the cascading, layered repeats the plugin is known for.

### Does the plugin require an iLok account?

Soundtoys plugins are authorized through an iLok account, and you can activate either to a physical iLok dongle or to your computer. Check the license terms that come with your purchase for the number of activations allowed.

## Notes

Soundtoys and Primaltap are trademarks of Soundtoys, Inc. This page is an independent informational overview and is not affiliated with or endorsed by Soundtoys. Plugin availability, licensing, and host compatibility are governed by the vendor's own terms.