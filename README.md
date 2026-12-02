# Modbus King

A Windows Modbus polling master and slave simulator in one application.

**By Faisal Khan DK.** This repository distributes the compiled application; the source code is private.

## Download for Windows

**[Download Modbus King](https://github.com/dkfaisal99/Modbus-King/releases/latest/download/ModbusKing-Windows.zip)**

[Release notes and all downloads](https://github.com/dkfaisal99/Modbus-King/releases/latest)

1. Download the Windows ZIP from Releases.
2. Extract it into a folder.
3. Open **ModbusKing.exe**. No installer or IDE is needed.
4. Press **F1** for the offline manual.

Requires Windows with .NET Framework 4.x. The executable is currently unsigned.

## Try without equipment

Click **Local demo** to run a TCP master and slave together on 127.0.0.1:1502. Edit simulator values and watch the master update. Both roles run concurrently; stop each separately.

## Features

- Core Modbus coil/register reads and writes.
- TCP and serial RTU configurations; multiple simulated unit IDs.
- Large live reading matrix: double-click the reading bar or table.
- 5, 10, 20 or 25 values per row, with zoom controls.
- 400/500-register scans assembled from sequential requests.
- Resizable tables, seven themes, traffic inspection and CSV export.
- Searchable offline manual and an MK application icon.

## Validation and limits

**Early release.** 35 automated protocol checks and 13 UI data/layout checks passed. TCP loopback is tested. **Physical serial RTU adapter/device testing remains pending.**

Large register scans use sequential blocks and are not atomic device snapshots. Independent interoperability and long-duration testing are still pending. No claim of certification, full commercial feature parity, or faster-than-commercial performance is made.

Settings and simulator memory are not saved between launches. Charts, scaling, multiple master polling views and additional transports are not implemented. See the manual and feature review inside the download.

## Feedback

Use this repository’s Issues tab to report a problem. Include the app version, Windows version, operation and error. Remove sensitive device information from shared logs.
