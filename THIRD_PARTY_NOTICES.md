# Third-party notices

This file records code and asset level third-party notices; for the full licence texts of the engine runtime libraries and static dependencies, see the licence table in [README](README.md) and the `engine/*/licenses/` directories.

## Ethornell / BGI

The bundled `libethornell.so` is built on ethornell-rs. The licences for the source baseline, the local patches and the added MP4 decoding dependency are in the [bundled attribution notice](engine/src/main/assets/licenses/ethornell/upstream-source.txt).

## libjpeg-turbo (IJG / BSD-3-Clause)

The JPEG codec inside the System4 runtime uses libjpeg-turbo (IJG licence + Modified BSD licence). Under the IJG licence distribution terms, the product documentation must include the following statement:

> This software is based in part on the work of the Independent JPEG Group.

- IJG README (must be preserved verbatim when distributing): [engine/xsystem4/licenses/README.ijg](engine/xsystem4/licenses/README.ijg)
- Upstream licence notes and the Modified (3-clause) BSD text: [engine/xsystem4/licenses/libjpeg-turbo-LICENSE.md](engine/xsystem4/licenses/libjpeg-turbo-LICENSE.md)

## mochi-compose (MochiToast)

The in-app notice capsule (`app/src/main/java/com/tyranor/next/ui/common/notice/NoticeHost.kt`) follows the
interaction and motion design of `MochiToast` from **mochi-compose** by the mochi-compose contributors:
a capsule that grows out of a small top-center "island", continuous size morphing between consecutive notices
with blurred icon/text replacement, press to enlarge / glow / pause the timer, flick up to dismiss and a
rubber-banded downward pull.

- Project: [mochi-compose](https://github.com/feice11/mochi-compose)
- License: Apache License 2.0
- Copyright 2026, mochi-compose contributors

The Tyranor-Next implementation is a re-implementation on this project's own motion tokens, notice queue
(`NoticeCenter`) and theme system; constants such as the island size (120 x 36 dp), the press scale (1.04),
the follow distance (4 dp), the dismiss distance / velocity (24 dp / 600 px/s) and the exit timing (190 ms) are
taken from the original design. The original license text is available at the project URL above.

## Miuix (determinate progress indicator)

The drawing in `MotionLinearProgressIndicator.kt` is adapted from
`ProgressIndicator.kt` in [Miuix](https://github.com/compose-miuix-ui/miuix) 0.9.2.
Copyright 2025, compose-miuix-ui contributors. License: Apache License 2.0.
