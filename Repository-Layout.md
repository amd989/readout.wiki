# Repository layout

| Path | What |
|---|---|
| `Readout.Core/` | Everything about the meter that isn't UI or a Bluetooth stack: packet parsing, LCD decoding, key commands, logging and CSV, the simulated meter, the per-meter drivers. Plain `net10.0`. |
| `Readout.Core/Fs9721/` | The decoder for Fortune FS9721 meters, written from Fortune's datasheet. |
| `Readout.Mcp/` | The MCP server for AI assistants: the tools and a small loopback HTTP host, on the official MCP C# SDK. Plain `net10.0`. |
| `Readout/` | The .NET MAUI app: Bluetooth through Plugin.BLE, view models, pages, the LCD and graph drawings. |
| `Readout.Linux/` | The Linux build of the same app, on MAUI's GTK4 backend, with Bluetooth through BlueZ. See [Linux](Linux). |
| `Readout.Tests/` | xUnit tests for the core, the MCP server and the BlueZ helpers. |
| `firmware/fs9721-bridge/` | ESP32 firmware (PlatformIO, NimBLE) that forwards an FS9721 meter's serial output over Bluetooth LE. |
| `packaging/linux/` | The Linux packages' launcher, `.desktop` file, AppStream metadata and rpm spec, used by `package-linux.sh`. |
| `tools/linux-test/` | Runs the Linux build in Docker, with the simulated meter or a stand-in for BlueZ. |
| `docs/PROTOCOL.md` | The 121GW Bluetooth protocol, documented. |
| `docs/` | Also the GitHub Pages site (`index.html`, `privacy.html`, `support.html`) and the web screenshots. |
| `store/` | Full-size store screenshots. |
