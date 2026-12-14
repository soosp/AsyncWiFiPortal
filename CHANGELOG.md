# Changelog

All notable changes to this project will be documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12.14

### Added

- Advanced: a band field (automatic, 2.4 GHz, 5 GHz) on a dual-band radio (the
  ESP32-C5), saved in the profile (`WiFiConfig::band`). The connection test
  runs on the chosen band, set before `begin()` as NetworkManager does, and a
  failed test puts the radio back on automatic, since it also carries the setup
  AP

### Changed

- `WIFI_PORTAL_TEST_MS` defaults to 20 s on a dual-band radio (15 s elsewhere):
  the test's all-channel scan covers 5 GHz there, passive on the DFS channels
- Requires NetworkProfile 0.13.0 (the band); the header says so at compile time
  against an older one

## [0.2.2] - 2026-10-28

### Fixed

- Bump NetworkProfile dependency to 0.11.2

## [0.2.1] - 2026-10-28

### Fixed

- The MAC-derived AP password is read from `ESP_MAC_BASE` on ESP32, not from
  `ESP_MAC_WIFI_STA`. The two are the same address on every ESP32 with a radio
  of its own, so no existing password changes. On an ESP32-P4, whose WiFi runs
  on an ESP-Hosted co-processor, the station address is not in the chip's MAC
  table: the read failed and every P4 derived the same password from zeros

## [0.2.0] - 2026-10-07

### Added

- `setNote()` puts a line of text under the heading on the setup form, for
  whatever identifies this device to the person in front of it.

  A MAC address is the usual answer. The portal is the only place it can be read
  before the device has joined a network, which is exactly when someone wants it
  — to reserve a DHCP lease. Afterwards the router already knows it and the
  question does not arise. An access point name carrying the last few hex digits
  tells two devices apart but is not something that can be typed into a DHCP
  table.

  Escaped on output.

## [0.1.0] - 2026-08-26

First release. The API may still change before 1.0.0.

### Added

- Reboot-into-portal recovery for ESP32 and ESP8266: the application requests the
  portal with `rebootToPortal()` and restarts; the next boot runs the portal
  alone, connects, saves, and reboots onto the network. A persisted five-state
  machine (`state()`, `clear()`) reports the outcome and is self-limiting across
  crashes and power loss.
- Captive portal: a soft-AP with the core's built-in DHCP, a wildcard DNS, and a
  Host-header redirect that pops the sign-in window on Android, iOS and Windows.
- Configuration form: SSID, password, hostname; optional static addressing
  (IP / mask / gateway / DNS) with client- and server-side coherence checks; and
  TX power — a drop-down of the discrete levels on ESP32, a bounded number input
  on ESP8266.
- Two-phase connection test, run outside the request handler: credentials are
  tried in RAM and written to flash only on success, so a mistyped password never
  overwrites a working configuration. Includes a failure taxonomy (not found /
  rejected / DHCP / timeout), a live green/red result showing the device's IP on
  success (following the ESP32 Channel Switch Announcement), and a "save anyway"
  escape hatch for false negatives. A write that does not go through keeps the
  portal up and reports it, rather than restarting onto a configuration that was
  never stored.

  On ESP32 the test scans every channel before choosing an access point, rather
  than taking the first beacon with the right SSID as the core does by default.
  On a network with several access points that choice is otherwise arbitrary,
  and where a controller enforces a signal floor a distant one refuses the
  association — which arrives as `WL_CONNECT_FAILED` and would be reported as
  "check the password", sending the user to fix the one thing that is right.
- Three access-point security modes chosen by the deployment: `Open`,
  `Passphrase` (one fleet-wide value), and `MacDerived` (a per-device password
  from the factory base MAC and a salt). `tools/genpass.py` prints matching
  labels; firmware and tool share a bundled HMAC-SHA256 + Crockford base32 and
  produce byte-identical passwords on both platforms.
- Low-power setup AP (`WIFI_PORTAL_AP_TX_DBM`, default 8 dBm) so a weak-antenna
  board stays reachable while it is being configured.
- Shares `AsyncConfigPortal`'s stylesheet and class contract when both are built,
  so the recovery portal looks like the rest of the UI; standalone it falls back
  to a compact sheet defining the same names. `setCss()` / `setCssExtra()` apply
  an application style, which is separate from the config server's because the
  portal runs in its own boot.
- Configuration through `setApSecurity()`, `setTimeout()`,
  `setProfileNamespace()` and the `WIFI_PORTAL_*` compile-time macros. The
  stylesheet is reused from `AsyncConfigPortal` when it is present, falls back to
  a compact built-in one otherwise, and can be overridden with `WIFI_PORTAL_CSS`.

### Known limitations

- On ESP8266 there is no Channel Switch Announcement, so the phone drops during
  the connection test and the live result may not appear — the device still
  connects and saves in the background. See `docs/DESIGN.md` §7.
- The static-address reachability probe (a gateway ARP/ICMP check, and ACD on an
  isolated segment) is designed but not yet implemented; a static connection
  currently reports success on association plus a set address.

[Unreleased]: https://github.com/soosp/AsyncWiFiPortal/compare/0.3.0...HEAD
[0.3.0]: https://github.com/soosp/AsyncWiFiPortal/compare/0.2.2...0.3.0
[0.2.2]: https://github.com/soosp/AsyncWiFiPortal/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/soosp/AsyncWiFiPortal/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/soosp/AsyncWiFiPortal/compare/0.1.0...0.2.0
[0.1.0]: https://github.com/soosp/AsyncWiFiPortal/releases/tag/0.1.0
