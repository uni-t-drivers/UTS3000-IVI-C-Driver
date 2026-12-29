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
| `UTS3000_1.0.0.0_IVIC_x64.zip` | 2,164,413 B | `b135e23e9cb9cc4e1973b253819222c3bc9b66d0b39722139cea0098ee692aec` |
| `UTS3000_1.0.0.0_IVIC_x64.exe` (single entry inside the ZIP) | 2,725,967 B | `9aeae965b127be0d380dd0d26a1ee158d9f2f0ca700a90d8e87cdcc3392e387b` |
| `UTS3000_64.dll` (installed driver DLL) | 110,080 B | `0068aff272371d0c5fdb5f81844e4bf5face6fbc6ced60478e9008294c16145e` |

The release also attaches the compliance statement (`UTS3000.pdf`, 127,606 B, SHA-256 `5169cfbcb6f2925cdb29380d24faf7d1534e46b62db9cbb14e359eb211dcb17a`; `UTS3000.txt`, 33,995 B, SHA-256 `91698f3a35040f3e230c1e48ef964d96581fa238bdb180d63ce9496ebf1bd73e`).

## Requirements

- 64-bit Windows (Windows 7/8/10/11 64-bit). No 32-bit driver DLL or import library is provided.
- NI-VISA 5.0 or later (64-bit `visa64.dll` / `visa64.lib`).
- IVI Shared Components 2.5 or later (pre-installed by a valid IVI installation; the installer verifies `IVISharedComponentVersion.dll` and does not install or remove IVI Shared Components or VISA).
- Microsoft Visual C++ 2015-2022 x64 runtime (`VCRUNTIME140.dll`). On Windows 7/8 the Universal CRT (UCRT) is installed together with this redistributable; on Windows 10/11 it is part of the operating system.

## Installation

The ZIP contains a single Inno Setup installer, `UTS3000_1.0.0.0_IVIC_x64.exe`:

1. Run `UTS3000_1.0.0.0_IVIC_x64.exe` as administrator (Windows shows a User Account Control prompt); follow the wizard.
2. Silent installation (no user interaction, non-zero exit code on failure):

   ```cmd
   UTS3000_1.0.0.0_IVIC_x64.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG="%TEMP%\UTS3000_install.log"
   ```

   Both modes write an ASCII English step log to `%TEMP%\UTS3000_setup.log`.

3. The installer checks 64-bit Windows, locates the IVI standard root (`HKLM\SOFTWARE\IVI`, `IviStandardRootDir64` / `IviStandardRootDir`), verifies IVI Shared Components 2.5 or later, checks for an existing installation (refuses downgrades and foreign-vendor DLLs), installs the files into the standard IVI subdirectories, registers the `UTS3000` Software Module in the IVI configuration store, and registers an uninstall entry in Programs and Features. If Software Module registration fails, the installation is rolled back automatically.
4. Uninstall from **Programs and Features** (`UTS3000 IVI-C Driver 1.0.0.0`) or run `unins000.exe` from `<IVI root>\Drivers\UTS3000\Installer` (silent: `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`). Uninstallation removes the UTS3000 files, the `Drivers\UTS3000` folder, the Software Module and the uninstall entry, while preserving IVI Shared Components and existing Driver Sessions.

Installed files follow the standard IVI layout under the IVI standard root: `Bin\UTS3000_64.dll`, `Include\UTS3000.h`, `Lib_x64\msc\UTS3000.lib` and `Drivers\UTS3000\...`.

## Package contents

The single installer contains:

- `Bin\UTS3000_64.dll` – 64-bit IVI-C driver DLL (embedded type library, TYPELIB ID 1)
- `Include\UTS3000.h`, `Lib_x64\msc\UTS3000.lib` – public header (71 exported functions, 68 attributes) and import library
- `Drivers\UTS3000\` – `UTS3000.chm` help, `UTS3000.fp` function panel, `UTS3000.sub` attribute information, `UTS3000AttributeInfo.html`, introduction documentation (`___Introduction to UTS3000___.html/.pdf`), `readme.txt`, compliance statement (`UTS3000.txt`, `UTS3000.pdf`, `UTS3000_Compliance.md`), `Source\` (full C source with standalone CMake build), `Examples\` and the `UTS3000_config_reg.exe` Software Module registration helper (installed in `Drivers\UTS3000\Installer\`)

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
