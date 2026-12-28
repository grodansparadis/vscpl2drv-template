# Changes in vscpl2drv-template

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: link to the documentation at the top of the README
- vscp library b77097bc: VSCP event dates read from JSON and XML were one month late, and the legacy JSON key `vscpObId` is read
## v2026.12.9 - 2026-12-23

- Docs: install with apt from the VSCP apt repository, https://apt.vscp.org
- Replaced the external README logo with a locally included, attributed VSCP logo.
- Fix: a log file that cannot be opened no longer stops the driver: it is reported, and the driver logs without it. The log file is only opened when file logging is enabled.
- Fix: debug and trace messages reach the log when its level asks for them (the logger itself held them back at info).

## v2026.12.1 - 2026-12-01

- Build against vscp v26.12.1.3 (was d75d4f5c6)
- Fix: after a driver instance was closed (also after a failed open) the next VSCPOpen in the same process crashed, because close() dropped all loggers and shut spdlog down. The instance's logger is now replaced by one without sinks, and the thread pool is created only once
- Fix: a second instance in the same process threw when it registered its logger (the name was taken)
- Fix: VSCPWrite leaked the copy of the event when the send queue was full; it now frees it and returns CANAL_ERROR_FIFO_FULL
- CI: one workflow per platform (Linux, macOS, Windows), each uploading the built driver as an artifact with SHA256SUMS; README badges for license, the three builds and project status
- Build against the latest vscp master (d75d4f5c6)
- Man page vscpl2drv-template(1) describes the driver and its configuration file. It is converted from man/vscpl2drv-template.1.md with pandoc when the driver is built and installed in share/man/man1; old man page scripts and generated files are removed
- Fix the CI checksum step: readable SHA256SUMS files, bash 3.2 on macOS, and jobs that run in a subfolder
- Add scripts/download-artifacts.sh to download and verify the newest CI build artifacts
- CI writes a SHA256SUMS-<artifact> checksum file into every uploaded build artifact
- chore: bump version after push (95933fd)
- Auto update of verision patch # (8958d8c)

## v2026.11.1 - 2026-11-10

- Updated version (d8b0fb0)
- Changed initial copyright text (6db0825)
- Create VSCP level II driver template based on vscpl2drv-websocksrv (4a8b6a7)
- Initial commit (b0bd94f)
