# Readout

A companion app for the **EEVblog 121GW** multimeter, for iPhone, iPad, Mac, Android, Windows
and Linux. Built with .NET 10 and .NET MAUI.

The [README](https://github.com/amd989/readout#readme) has what the app does and screenshots;
the [website](https://amd989.github.io/readout/) has the store links. This wiki is for building
and working on it.

## Pages

- [Building](Building): the SDKs, running the tests, building each platform, the simulated meter.
- [Publishing](Publishing): the store packages and Linux tarballs, and releasing from a tag.
- [Linux](Linux): running the app on Linux (GTK4 and BlueZ), what's different there, testing it in Docker.
- [Repository layout](Repository-Layout): what each project and folder holds.

## In the repository

- [PROTOCOL.md](https://github.com/amd989/readout/blob/main/docs/PROTOCOL.md): the 121GW Bluetooth protocol.
- [MCP.md](https://github.com/amd989/readout/blob/main/docs/MCP.md): the MCP server for AI assistants (Mac, Windows and Linux).
- [FS9721.md](https://github.com/amd989/readout/blob/main/docs/FS9721.md): cheap FS9721 meters through an ESP32 Bluetooth bridge.
- [STORE-CI.md](https://github.com/amd989/readout/blob/main/docs/STORE-CI.md): releases from GitHub Actions.

> Readout is an independent, open-source project. It is not made, endorsed or supported by
> EEVblog. 121GW and EEVblog are trademarks of their owners.
