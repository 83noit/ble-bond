# Changelog

Notable changes, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/): every 1.x release stays backward compatible.

## [Unreleased]

## [1.3.0] - 2026-12-22

### Added

- `BondedLink.unpair()`: makes the adapter or proxy forget its bond with the device, so a
  device that lost its half (reset, replaced) can pair again. Through an ESPHome proxy it
  connects without pairing, asks that proxy to drop the bond (`last_source` names which one)
  and hangs up. On a local BlueZ adapter it calls `remove_bluez_bond`. It returns False where
  nothing can be removed, such as a proxy without pairing support or macOS. Meant only for a
  re-pairing the user started.
- `FakeClient.unpair()`, with `unpaired` and `unpair_error`, for tests.

## [1.2.0] - 2026-12-19

### Added

- `Verdict`: a reply check can now return `Verdict.MISMATCH` for a frame shaped like the reply
  but not the one asked for (another object, say). The frame is skipped, as an unrelated one
  is, in case it is a stray, but the request then waits only `LinkPolicy.mismatch_grace`
  (1 s by default) for the real reply, not its whole timeout. A check that returns anything
  other than a `Verdict` works as before: a true value is the reply, a false one is not.
- `MismatchedReply`, a `RequestTimeout`: no reply came after a mismatch. It holds the last
  mismatch as `frame`, and the link is closed as after any timeout.

### Changed

- The README is rewritten in plainer English, along with this changelog and the security
  policy.

## [1.1.0] - 2026-11-16

### Changed

- Every frame sent and received now goes to its own logger, `ble_bond.frames`, which starts at
  INFO. So debug logging for `ble_bond` (Home Assistant's "Enable debug logging") shows what the
  link is doing without a dozen frame lines per exchange. Set `ble_bond.frames` to debug to see
  the frames. If you set a level for it before the import, it's kept.

## [1.0.0] - 2026-11-16

### Added

- `BondedLink`: a bonded Bluetooth LE link. It pairs on every connection, notes the adapter
  or proxy each attempt used, runs one request at a time with a reply check you supply, and
  closes the link whenever a request doesn't finish. Taken from grundfos-ble 0.2.0 and
  mira-ble, where it already ran on real devices.
- `LinkPolicy` and `SubscribeRetry` for what differs between devices.
- `PairingRequired` (with `refused`), `PairingUnsupported`, `ConnectionLost` and
  `RequestTimeout`, all of them `LinkError`s.
- The BlueZ pairing agent (`bluez_pairing_agent`), `remove_bluez_bond` and `bluez_device_path`.
- `ble_bond.testing`: `FakeClient` and `patched_establish`.

[Unreleased]: https://github.com/83noit/ble-bond/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/83noit/ble-bond/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/83noit/ble-bond/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/83noit/ble-bond/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/83noit/ble-bond/releases/tag/v1.0.0
