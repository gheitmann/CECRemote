# CECRemote

## Original project

- Original repository: https://github.com/andrewjswan/CECRemote
- Original author(s): ajs, Tuomas, Springfield
- Licence: GNU General Public License v3.0 (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

HDMI-CEC remote control process plugin for MediaPortal 1.39 using libCEC (Pulse-Eight USB-CEC adapter).

## Package

`dist/CECRemote-1.0.0.999.mpe1` (1,036,674 bytes) installs:

- `CecRemote.dll` to `Plugins\process`
- `InputDeviceMappings\CECRemote.xml` to `defaults\InputDeviceMappings`
- `LibCecSharp.dll` and `cec.dll` for x64 or x86 to `Plugins\process\LibCecSharp` (selected by platform condition)

Install from MediaPortal Configuration via *Extensions -> File -> Install package*. A libCEC-compatible USB-CEC adapter and TV with HDMI-CEC are required for control.

## Status

- Built against MediaPortal 1.39 with MSBuild: 0 errors; AnyCPU assembly version 1.0.0.999.
- `CompatibleVersion` set to 1.39.0.0; `$WCREV$` version placeholder replaced with 999.
- MPE1 static preflight: PASS (4 package files for x64 after applying platform conditions).
- Portable x64 client smoke: PASS; plugin loaded as 1.0.0.999 with process start/stop and no load errors.
- Portable x86 client smoke: PASS.
- Not tested: operation with a physical USB-CEC adapter and TV; no adapter is attached.

## Building

Open `CecRemote/Source/CecRemote.sln` with .NET Framework 4.7.2 and MediaPortal 1.39 references. Copy `External\x64\LibCecSharp.dll` (or x86 for a 32-bit build) to `External` before compiling, matching the upstream build script.

## Licence

GPL-3.0; see `LICENSE`. Origin: https://github.com/andrewjswan/CECRemote.
