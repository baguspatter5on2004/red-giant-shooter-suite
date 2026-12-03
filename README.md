<h1 align="center">Red Giant Shooter Suite - Footage Conversion and Delivery Toolkit for Windows 10/11</h1>

<p align="center"><i>A suite of tools for converting camera footage, syncing audio from field recorders, and preparing finished material for broadcast delivery. Editors and post-production teams use it when source media does not match the edit timeline or the delivery specification.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Red Giant Shooter Suite on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://baguspatter5on2004.github.io/red-giant-shooter-suite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Red Giant Shooter Suite

Red Giant Shooter Suite is a set of utilities from Maxon that handles the unglamorous work between a camera card and an edit timeline. It differs from a general-purpose video converter in that it is built around post-production tasks like format conversion, conforming, and audio sync rather than simple transcoding. Each tool in the suite runs as a standalone application or plug-in alongside the editor.

The suite was built for workflows where footage arrives in many shapes: footage recorded in a camera-native codec, audio captured separately on a field recorder, or media that needs to be conformed between offline and online stages. On Windows 10 and 11 it sits next to the NLE rather than replacing it, taking over the conversion, sync, and output steps so the editor can concentrate on the cut.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1809 or later) | Windows 11 64-bit, current build |
| CPU | Intel or AMD quad-core, 2.5 GHz | 8-core, 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | 2 GB VRAM, OpenGL 2.1 capable | 4 GB VRAM or more for preview and GPU acceleration |
| Storage | 10 GB free for installation and cache | SSD with 50 GB or more free for media and conform caches |
| Host application | Standalone tools run without an NLE | Compatible NLE installed for plug-in components (Premiere Pro, After Effects, DaVinci Resolve) |

## What It Does

* Converts footage from camera-native codecs into editable formats that an NLE can handle smoothly.
* Conforms clips between offline and online stages so edit decisions line up with full-resolution media.
* Syncs separately recorded audio from field recorders to the matching camera clips.
* Writes output that meets a chosen broadcast specification, including frame rate, resolution, and safe levels.
* Supports batch processing so a whole card or folder can be converted in one pass.
* Preserves clip metadata so timecode and reel names survive the conversion.
* Handles footage from common cinema and DSLR cameras without extra plug-ins.

## Why It's Useful

The obvious problem Shooter Suite solves is footage that will not open cleanly in an editor. Camera-native formats often play back poorly on Windows because the codec is heavy or the file is wrapped in a way the NLE handles clumsily. The suite converts that material into something the editor can scrub without dropped frames, which saves hours when a project has to move quickly.

The second problem is audio that arrives separately. Sound recorders capture high-quality audio on their own clock, while the camera rolls its own. Matching them by hand is slow and error-prone, and the sync tool compares the waveforms and offsets the audio automatically. For any production using a separate recorder, that step is often the difference between a usable take and a throwaway one.

The third problem is delivery. Broadcasters and streaming platforms specify exact frame rates, resolutions, and safe audio levels, and a project that looks right in the edit can still fail a technical check. Shooter Suite lets the team prepare conforming and spec-ready output as a repeatable step rather than a manual guess each time.

## Getting Started

1. Run the installer from the download page and accept the default install path, then launch Shooter Suite from the Start menu.
2. Open the Preferences or Settings window for the specific tool you plan to use and set the output folder to a fast drive with room for the converted files.
3. Add your first source folder or clip into the tool's queue and confirm the source format is detected correctly.
4. Choose an output format that matches your editor, start the job, and wait for the progress bar to reach the end.
5. Import the converted clip into your NLE and check that timecode, frame rate, and audio channels carried through intact.

## Common Tasks

**Convert a batch of camera clips to an editable format.** Open the conversion tool, add the source folder or card, choose a format your editor reads easily, set the output folder, and press Start. The queue runs through the list and reports each clip as it finishes.

**Sync audio from a field recorder.** Load the camera clips and the matching audio files from the field recorder, pick the sync tool, and let it compare waveforms. Review the offsets it suggests, accept the ones that match, and export the synced clips back to the project.

**Conform an offline edit to full-resolution media.** Point the conform tool at the offline project and the original camera files, and let it relink clip by clip using reel names and timecode. Check the report for clips that failed to match before sending the project to the online stage.

**Prepare a broadcast-spec master.** Open the output tool, pick the delivery preset for the broadcaster or platform, and run the project files through it. The tool applies the frame rate and audio level settings from the preset and writes a file ready for QC.

## FAQ

### Does Shooter Suite work without an NLE installed?
Yes. The standalone conversion, sync, and conform tools run on their own. An NLE is only required for the plug-in components that appear inside Premiere Pro, After Effects, or DaVinci Resolve.

### Can Shooter Suite sync audio from a recorder when the camera has no scratch track?
In most cases yes, as long as the field recorder captured usable sound. The sync tool matches waveforms between the two sources, so a clean recorder track is usually enough even without a camera scratch track.

### Does it change the original camera files?
No. Conversion and conforming write new files to the output folder you choose. The originals on the card or drive are read but not modified, so you can rerun a job with different settings if needed.

### Which NLE versions does the plug-in support?
The plug-in components support the current versions of Premiere Pro, After Effects, and DaVinci Resolve on Windows. Check the vendor's compatibility page for the exact version numbers before installing.

## Notes

Red Giant Shooter Suite is a product of Maxon, formerly Red Giant. Windows, Premiere Pro, After Effects, and DaVinci Resolve are trademarks of their respective owners. Version numbers and supported formats may change with software updates.