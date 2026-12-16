# Origin and licence

This repository contains a MediaPortal 1.39 port of **CECRemote** (authors ajs, Tuomas, Springfield; libCEC by Pulse-Eight), based on https://github.com/andrewjswan/CECRemote.

The original project is licensed under the GNU General Public License version 3 (see `LICENSE`); these port changes are distributed under the same licence.

Changes for this port:
- `CompatibleVersion` updated to 1.39.0.0; `.NET Framework 4.7.2` target confirmed
- `$WCREV$` placeholder set to 999 for assembly/file version 1.0.0.999
- MPE1 built with platform-specific libCEC binaries and absolute output location; build reference uses the 1.39 assemblies
