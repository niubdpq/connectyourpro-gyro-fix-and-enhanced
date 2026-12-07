# connectyourpro2 — Gyro Enhanced

[![Download connectyourpro2.exe](https://img.shields.io/badge/Download-connectyourpro2.exe-238636?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/niubdpq/connectyourpro-gyro-fix-and-enhanced/releases/latest/download/connectyourpro2.exe)

**[Download connectyourpro2.exe (Windows x64)](https://github.com/niubdpq/connectyourpro-gyro-fix-and-enhanced/releases/latest/download/connectyourpro2.exe)** · [All releases](https://github.com/niubdpq/connectyourpro-gyro-fix-and-enhanced/releases)

A fork of [connectyourpro](https://github.com/KW0j/connectyourpro) with enhanced motion controls for the Nintendo Switch 2 Pro Controller.

## Improvements

- Corrected Bluetooth DSU gyro axis mapping for Cemu.
- Live, independently adjustable Y/Z direction inversion.
- Adjustable gyro sensitivity from 1% to 200%, with 50% matching the original speed and 100% doubling it.
- Saved motion preferences and simultaneous XInput and DSU support.

## Getting started

1. Download the standalone executable above. No ZIP extraction is required.
2. Install ViGEmBus if not already installed (see the [original project](https://github.com/KW0j/connectyourpro) for prerequisites and setup).
3. Run `connectyourpro2.exe`, connect your controller via Bluetooth, and select Xbox 360 output.
4. Enable Gyro (DSU) in Motion & rumble and adjust sensitivity.
5. In Cemu, add XInput and DSUController under the same emulated Wii U GamePad; enable motion on DSU (127.0.0.1:26760).

The download is published automatically after a successful Windows build and regression tests on the main branch. [Build history](https://github.com/niubdpq/connectyourpro-gyro-fix-and-enhanced/actions).

Original project by KW0j; see [LICENSE](LICENSE).
