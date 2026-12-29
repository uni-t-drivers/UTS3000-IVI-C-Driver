# UTS3000 IVI-C Instrument Driver

IVI-C specific instrument driver for the **UNI-TREND UTS3000 series spectrum analyzers**.

| Item | Value |
|---|---|
| Driver | UTS3000 IVI-C Specific Instrument Driver |
| Version | 1.0.0.0 (64-bit only) |
| Vendor | Uni-Trend Technology (China) Co.,Ltd |
| Compliance category | IVI-C IviSpecAn Specific Instrument Driver |
| Class specification | IviSpecAn 2.00 (IVI-4.8 Rev 2.0) |
| IVI generation | IVI-2014 |
| Prefix / component identifier | `UTS3000` |
| Supported instrument models | UTS3021B, UTS3036B, UTS3084B, UTS3084T, UTS3036A, UTS3060A, UTS3084A |
| Supported bus interfaces | USB (USB-TMC via VISA), LAN (TCP/IP via VISA) |
| Supported operating systems | Windows 7 (64-bit), Windows 8 (64-bit), Windows 10 (64-bit), Windows 11 (64-bit) |

## Download

**Latest release:** [UTS3000 IVI-C Driver v1.0.0.0](https://github.com/uni-t-drivers/UTS3000-IVI-C-Driver/releases/latest)

Direct link to the installation package:

<https://github.com/uni-t-drivers/UTS3000-IVI-C-Driver/releases/download/v1.0.0.0/UTS3000_1.0.0.0_IVIC_x64.zip>

| File | Size | SHA-256 |
|---|---|---|
| `UTS3000_1.0.0.0_IVIC_x64.zip` | 749,157 B | `b5d6629a5e990d6fff8948314ade42365cf3aaa5ba19005a3d2d745345bf920c` |
| `UTS3000_64.dll` (inside the package) | 110,080 B | `0068aff272371d0c5fdb5f81844e4bf5face6fbc6ced60478e9008294c16145e` |

The release also attaches the compliance statement (`UTS3000.pdf`, `UTS3000.txt`).

## Requirements

- 64-bit Windows (Windows 7/8/10/11 64-bit). No 32-bit driver DLL or import library is provided.
- NI-VISA 5.0 or later (64-bit `visa64.dll` / `visa64.lib`).
- IVI Shared Components 3.0 or later (pre-installed by a valid IVI installation; not installed or removed by this driver installer).
- Microsoft Visual C++ 2015-2022 x64 runtime (`VCRUNTIME140.dll`). On Windows 7/8 the Universal CRT (UCRT) is installed together with this redistributable; on Windows 10/11 it is part of the operating system.

## Installation

1. Extract `UTS3000_1.0.0.0_IVIC_x64.zip`; the top-level folder is `UTS3000_1.0.0.0\`.
2. Open an **administrator** PowerShell in that folder and run:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-UTS3000.ps1
   # or double-click / run: install.bat
   ```

   The installer runs in dialog mode by default (prints a summary, asks `Proceed with installation? [Y/n]`, then reports each step). Non-administrator invocations re-launch elevated through UAC; silent mode refuses with exit code 5.

3. Common options:

   ```powershell
   # silent install with an ASCII log
   powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-UTS3000.ps1 -Silent -LogPath C:\Temp\uts_install.log
   # command-line uninstall
   powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-UTS3000.ps1 -Silent -Uninstall
   ```

   Exit codes: `0` success, `1` failure (rolled back, no residue), `2` cancelled by user (no residue), `5` administrator rights required or UAC declined.

4. Uninstall from **Programs and Features** (`UTS3000 IVI-C Driver 1.0.0.0`) or by running `uninstall.bat` / `Uninstall-UTS3000.ps1` as administrator. Uninstallation removes the UTS3000 files, the `Drivers\UTS3000` folder, the Software Module and the uninstall entry, while preserving IVI Shared Components and existing Driver Sessions.

Installed files follow the standard IVI layout: `Bin\UTS3000_64.dll`, `Include\UTS3000.h`, `Lib_x64\msc\UTS3000.lib` and `Drivers\UTS3000\...` under the IVI standard root directory.

## Package contents

- `Install-UTS3000.ps1`, `Uninstall-UTS3000.ps1`, `install.bat`, `uninstall.bat` – installer and uninstaller
- `Tools\UTS3000_config_reg.exe` – Software Module registration helper (IVI Configuration Server)
- `Payload\Bin\UTS3000_64.dll` – 64-bit IVI-C driver DLL (embedded type library, TYPELIB ID 1)
- `Payload\Include\UTS3000.h`, `Payload\Lib_x64\msc\UTS3000.lib` – public header (71 exported functions, 68 attributes) and import library
- `Payload\Drivers\UTS3000\` – `UTS3000.chm` help, `UTS3000.fp` function panel, `UTS3000.sub` attribute information, `UTS3000AttributeInfo.html`, introduction documentation (`___Introduction to UTS3000___.html/.pdf`), `readme.txt`, compliance statement (`UTS3000.txt`, `UTS3000.pdf`, `UTS3000_Compliance.md`), `Source\` (full C source with standalone CMake build) and `Examples\`

## Compliance documentation

The IVI-3.1 Section 5.23 compliance statement is installed with the driver in `Drivers\UTS3000\` as `UTS3000.txt`, `UTS3000.pdf` and `UTS3000_Compliance.md`, and is embedded as the Compliance page of `UTS3000.chm`. It documents the optional features supported, the unit-test and installation-test setups, and the known issues/limitations, including:

- Self-test is not supported by the instrument firmware (`*TST?` hangs firmware V1.04.0088); `UTS3000_self_test` returns the positive warning `IVI_WARN_NSUP_SELF_TEST` (`0x3FFA0067`).
- Delta markers: firmware measures Delta relative to another physical marker; the driver emulates the fixed IVI-4.8 reference point by snapshotting the marker, borrowing and then restoring a reference marker, and compensating for later reference-marker movement.
- `UTS3000_ATTR_FREQUENCY_OFFSET` is maintained as driver-side software state (not stored in the instrument); a reset clears it.
- Only the 64-bit driver is provided; no 32-bit binary is shipped.

## Support

Technical support for the UTS3000 spectrum analyzer and this driver is provided by Uni-Trend Technology (China) Co.,Ltd:

- Official website and support portal: <https://www.uni-trend.com>
- Authorized distributor: contact the UNI-TREND distributor from whom the instrument was purchased for local support.
