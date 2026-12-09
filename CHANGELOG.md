# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice for TOLO (no logo: none found for the TOLO brand)

## [0.1.2] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-24

### Added

- TOLO steam generators and saunas (App Box) on the local network, in UDP
  (port 51500), at an IPv4 address typed in the configuration: one device.
- Heating on (read only), status, temperature, humidity, setpoint, time left,
  water level, tank temperature, lamp and fan (on/off).
- "Turn off" button, never held back, sent again while the App Box is silent
  and reaffirmed for 2 min (guard kept in `/data`).
- "Turn on (heat)" button and setpoint behind "Allow heating from Gladys"
  (off by default): every turn on first sets the timer to the session
  duration (30 min by default, 60 at most) and caps the setpoint (50 °C by
  default, 60 at most).
- A turn on is confirmed only when a read shows the timer running; a session
  started from Gladys is held to its duration (the timer is set again to what
  is left, never more), turned off when it cannot be, and read at its planned
  end, also after a restart.
- "Turn off" takes any value; a lamp or fan command that turns the App Box
  on is followed by a turn off.
- "Test the connection" button; documentation in English and French.

[Unreleased]: https://github.com/LM1LC3N7/gladys-tolo/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-tolo/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-tolo/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-tolo/releases/tag/v0.1.1
