# System Monitor

A Windows resource monitor: CPU (a graph per core), memory, disks, network,
GPUs and a live process list, with a game overlay, game session history and
per-program rules.

## Download

Get `SystemMonitor.exe` from the [latest release](https://github.com/FearlessInnovations/system-monitor-releases/releases/latest)
and run it. It needs Windows 10 or 11 with the WebView2 runtime (already on
Windows 11).

Keep it in a folder of your own, such as Documents or Desktop, not
Program Files: it updates itself, and needs to be able to replace its own
file to do that.

Windows may warn that the program is from an unknown publisher the first time
you run it. Choose **More info → Run anyway**.

## Updates

System Monitor checks this page every few hours and installs new versions by
itself, while it is closed to the notification area and no game is running,
or the next time it starts. You can switch this off, or check right away,
under **Settings → Updates**. Every release is signed, and the app refuses
anything that is not signed by its author or does not match what was
published.

## Licence

Copyright (c) 2026 Brian Bearchief (FearlessInnovations). All rights reserved.
Free to download and use; see [LICENSE](LICENSE) for the terms. This
repository holds only the released program, not its source code.

The program includes third-party components under their own licences:
the PawnIO driver installer (GPL-2.0, source at https://github.com/namazso/PawnIO),
the IntelMSR module (LGPL-2.1, source at https://github.com/namazso/PawnIO.Modules),
and the Fira Sans Condensed, B612, IBM Plex Mono, Share Tech Mono and VT323
typefaces (SIL Open Font License 1.1).
