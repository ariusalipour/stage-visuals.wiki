# Beta FAQ and limitations

## Is Stage Visuals free to download?

The current pre-release can be downloaded from the public Releases page. The
application source remains proprietary; public documentation and binaries do not
grant permission to redistribute or modify the app.

## Does it upload my footage?

No cloud account is required. Import, analysis, project storage, and rendering run
locally on your computer. GitHub is used only for downloads and community support.

## Do I need FFmpeg or developer tools?

No. Official packages include FFmpeg, FFprobe, fonts, the Electron runtime, and
required native libraries.

## Why does Windows show a warning?

`0.1.0-beta.1` is not code-signed, so Microsoft Defender SmartScreen may identify
it as an unknown publisher. Verify official downloads with the provided checksum.

## Is macOS supported?

Not in the first beta. macOS packaging is planned, but native Apple Silicon and
Intel validation, a self-contained media runtime, signing, and notarization must
be completed first.

## Are Performance and Doom HUDs available?

No. The public app contains Stage HUD. Performance and Doom are internal designs.
The public profile also excludes gun artwork, rounds/chamber graphics, surrounding
fade, glow, CRT effects, and inversion.

## Does the app calculate my official placing?

No. Stage percentage and position are entered manually from official match
results. Stage Visuals calculates the edited video's points, time, and hit factor
from your configured events and targets.

## Does it update automatically?

Not yet. Download and install a newer verified release manually. User data is
stored separately and preserved.

## What export format is supported?

Vertical 9:16 H.264/AAC MP4 at source height, 1080p, or 4K, with Draft, Standard,
and High quality choices.

## Where should I ask for help?

- [Issues](https://github.com/ariusalipour/stage-visuals/issues/new/choose) for bugs and feature requests.
- [Discussions](https://github.com/ariusalipour/stage-visuals/discussions) for questions and workflow feedback.
