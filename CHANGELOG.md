# Changelog

All notable changes to the mwm_ears Home Assistant integration.
Releases are tagged `v<version>`; version numbers live in
`manifest.json` and `const.py` in lockstep.

## [0.9.1] - 2026-12-03

### Fixed

- **One command per change.** A colour pick made together with a
  brightness change (and a brightness-only change) now goes out as ONE
  fused frame -- `24 58 00 48 0D D0 3E ll <right> <left>` -- carrying the
  whole pair state: both ears' colours, palette shades, and the level.
  Previously the level frame was followed by a repaint at full scale,
  which flashed the ears white between the two. Turning the level back up
  to 100% is explicit too, instead of relying on the sticky dimmer.
- A brightness-only change on a pair showing a palette shade no longer
  repaints it in the last simple colour: the dim frame re-states the
  pair's actual colours, so the shade survives a slider move.

### Changed

- Vendored protocol library pinned to **python-mwm v0.6.0** (was v0.5.0);
  `mwm.build_dim(..., left=...)` builds the fused pair frame.

## [0.9.0] - 2026-12-02

### Added

- **Brightness control.** The lights expose a real brightness: HA's slider
  sets the MWM `D0 3E` level (0x00 off .. 0x7F full) through the
  rig-verified `24 58 00 48 0D D0 3E ll` form, built by `mwm.build_dim`.
  The level is ROOM-WIDE -- the protocol has no per-ear brightness (probed
  exhaustively against real ears on 2026-12-02) -- so all three entities
  report the same value and dimming on any of them dims both ears.
  The raw byte is exposed as the `brightness_level` attribute. A dim pass
  on a palette shade or a split pair re-issues the pair's colours after the
  level frame; the level is sticky, so later colour and effect picks run at
  it. Dimming restarts the held colour program, which ends a running effect.
- A foreign `D0 3E` level overheard from a wand is adopted, so the entities
  track a wand dim instead of claiming full brightness.

### Changed

- Vendored protocol library pinned to **python-mwm v0.5.0** (was v0.4.0).

### Fixed

- Wand/paintbrush phrases (`96 19 ...`) decode again. The vendored library
  indexed the frame body as if its leading `96` marker were stripped, so
  an overheard wand push decoded as unknown opcodes
  (`describe_frame(...) -> "unknown 0x96; unknown 0x19; ..."`) and its
  colors were not adopted. Adoption now mirrors wand colors/effects as
  before, and `58 00` / `D0 3E ll` decode as a held brightness level.

## [0.8.12] - 2026-11-05

### Fixed

- **Removed MWM-IR availability linking.** HA's `Entity.available` is a
  `cached_property` and tracking underlying IR device state through it was
  unreliable. Entities are now always available; the transmit path still
  drops transmissions when the IR device is offline.
- **Companion reassembly and timing-buffer fixes** carried forward from
  0.8.8–0.8.11.

## [0.8.8] - 2026-11-04

### Fixed

- **Availability property must not use cached `super().available`.** Removed
  the stale cached check that kept entities stuck unavailable.

## [0.8.9] - 2026-11-04

### Fixed

- **Availability as a data descriptor.** Made `available` a data descriptor
  (with setter) so it overrides HA's `cached_property`.

## [0.8.10] - 2026-11-04

### Fixed

- **Availability via `_attr_available` + cache invalidation.** Replaced
  property override with direct `_attr_available` management and cache
  invalidation.

## [0.8.11] - 2026-11-05

### Fixed

- **Periodic availability watchdog.** Added 15-second fallback check for
  missed state change events.

## [0.8.7] - 2026-11-04

### Fixed

- **Companion frames now reassembled across signals.** HA's infrared platform
  delivers each frame of an MWM A-B-A' bundle as a separate signal. Raw
  timings are buffered per receiver and a bundle is reassembled when A, B,
  and A' arrive within ~250 ms, so the companion sensor reports the B block
  instead of staying unknown.
- **Entity availability tracks the underlying IR device.** Light, sensor, and
  switch entities now report unavailable when their bound infrared
  emitter/receiver is unavailable, and refresh on its state changes. Tasmota
  devices resting at `unknown` still count as available.
- **Idle/demo beacons are single frames**, not bundles; companion stays
  unknown during beaconing (correct).

### Changed

- **Singles report immediately** while the timing buffer still watches for
  bundles, so message counters no longer stall.

## [0.8.6] - 2026-10-31

### Fixed

- **ESPHome receivers now ingest MWM traffic.** `extract_timing_candidates()` only
  recognized `list`/`tuple` timing sequences; HA's ESPHome infrared platform
  delivers them as a protobuf `RepeatedScalarContainer`, so signals were counted
  (`signals_seen`) but never decoded and `message_count` stayed at 0. Any sized
  iterable of numbers is now accepted, and `Timing` objects / `(mark, space)`
  pairs are converted to signed microsecond timings.
- **Google Assistant state reporting no longer crashes.** Lights reported
  `brightness=None`; assistants that divide brightness by 255 raised
  `TypeError`. MWM has no brightness concept, so full scale (255) is reported.

### Changed

- **Per-instance assumed state.** Each room now has its own hub/assumed-state
  tracking instead of a single global; a command heard by one receiver no
  longer rewrites every room's assumed state.

## [0.8.5] - 2026-09-30

### Fixed

- **Drop the redundant `infrared-protocols` requirement from the manifest.**
  Home Assistant's own `infrared` component already installs
  `infrared-protocols` (its manifest pins `infrared-protocols==10.1.0`), so the
  custom integration re-listing it was both unnecessary and forbidden -- Hassfest
  rejects a custom integration that declares a Home Assistant core dependency:

      [ERROR] [REQUIREMENTS] Requirement infrared-protocols is a dependency of
      Home Assistant itself and must not be listed in the manifest of a custom
      integration.

  The `Command` envelope import in `_mwm/command.py` is unaffected: it resolves
  from HA's already-installed package, with the existing self-contained fallback
  for non-HA test environments.

## [0.8.4] - 2026-09-30

### Fixed

- **Compensate the Tuya-firmware S18 bit-clock compression.** An S18 IR
  blaster running Tuya's stock firmware shortens every space by a fixed
  ~88 µs, pushing the effective baud to ~2600 vs 2400 nominal. Tolerant
  receivers decode it, but the ears' strict tick clock does not, so rooms
  bound to such an emitter were unreliable. Every space is now pre-stretched
  by 88 µs before sending, restoring the nominal 417 µs grid.

### Changed

- **Space compensation is keyed to the emitter's firmware identity, not the
  room.** A room's compensation applies only when its emitter entity is
  exposed by `tuya_local` *and* the owning config entry selects the
  `basic_ir_remote` driver. The identical board reflashed with
  ESPHome/LibreTiny (`esphome`) and Tasmota transmitters (`mqtt`) reproduce
  the grid exactly and are left untouched, so no other room's timing changes.
  Any emitter not positively identified sends the nominal grid.

- **New per-room "S18 Space Compensation" switch** on the MWM Ears device,
  created only for rooms whose emitter was positively identified as an
  affected S18. Turn it off to send the nominal grid — the escape hatch if a
  future firmware revision stops needing the correction.

## [0.8.3] - 2026-09-26

### Setup

- **Declared the `http` and `lovelace` dependencies** — both are used
  during `async_setup_entry` (the card's static path is registered through
  `hass.http`, then the Lovelace resource collections are read and written),
  but neither was in `dependencies`. Hassfest caught it on the first public
  run of the Validate workflow:

      [ERROR] [DEPENDENCIES] Using component http but it's not in 'dependencies' or 'after_dependencies'
      [ERROR] [DEPENDENCIES] Using component lovelace but it's not in 'dependencies' or 'after_dependencies'

  In practice, when Lovelace was not set up yet, the card registration hit
  the "Lovelace not loaded yet" branch in `__init__.py` and was deferred to
  a later setup -- so an install could come up with no dashboard card until
  something forced a reload. `dependencies` (not `after_dependencies`) is the
  correct list here: both touches happen during our own setup, so they must
  be set up *before* us. The defensive `try`/`except` and the deferral
  branch stay, since they still cover YAML resource mode and a failed
  static-path registration.
- **Dropped the dead `homeassistant` key from the manifest** — hassfest
  rejected the whole manifest on it:

      [ERROR] [MANIFEST] Invalid manifest: not a valid option, did you mean 'homekit'? at 'homeassistant'. Got '2026.4.0'

  It is not a key in HA's integration manifest schema and the runtime loader
  ignores it entirely. The minimum-version statement is unchanged in
  substance: it lives in `hacs.json`'s `homeassistant`, which HACS does
  enforce against the running instance.

## [0.8.2] - 2026-09-25

### Vendored library

- **Re-vendored from the published `python-mwm` release** — `_mwm/` now
  carries python-mwm `v0.3.0`, the published tag that the library's own
  docs define as the pin for vendored consumers. Only the version stamp
  moved: the six protocol modules were already byte-identical to `v0.3.0`,
  so there is no protocol behaviour change in this release. `_mwm/\_\_init\_\_.py`
  had been left stamped `0.1.0` while its modules already held `0.3.0`
  content, so nothing in the integration could say which release it was
  built from.
- **Vendoring pins the tag, not a sibling checkout** — `make vendor`
  shallow-clones `github.com/bwarden/python-mwm` at the tag recorded in
  `tools/vendor_mwm.py` (`_MWM_TAG`) into a gitignored `.mwm/` cache, so a
  release is reproducible from the published repo alone. `make build` and
  `make test` vendor only when that cache (or an `MWM_SRC` override) already
  exists, so a fresh checkout and CI test the committed copy without
  network access. A cache left on a stale tag is replaced, not reused.
- **New contract test** — `VendoredLibraryContract` fails when the committed
  `_mwm/` copy is not the release the pin names, so a half-landed pull
  cannot ship again.

## [0.8.1] - 2026-09-20

### Vendored library

- **`unbundle` capability** — the vendored `_mwm` library ships
  `mwm.protocol.unbundle`, the byte-identical port of the TS
  `MwmProtocol.unbundle` capability: it splits a whole A+B+A' capture
  (Tasmota / IRremoteESP8266 commit 247bcdb3 logs it as one Data value)
  into its own frames via each frame's self-declared length nibble.
  `ObservedHub.ingest` already collapses a frame-level A+B+A' capture to
  its phrase; that triplet-unwrap is now documented as mirroring the
  capability's first-frame law, and the value-level raw path is noted as
  intentionally absent.

## [0.8.0] - 2026-09-18

### Added

- **`.msh` show replay** — `mwm_ears.play_show` replays a captured show
  script (file or inline) frame-by-frame through the targeted rooms'
  `infrared` transmitter entities (MQTT or ESPHome), matching
  `tools/mwm-send.py`'s wire behaviour; `mwm_ears.stop_show` cancels.
  Each show is planned with the same min-gap clamp, GO-anchoring and
  end-of-show all-off reset, and `show_playing`/`show_name` attributes
  report playback state.
- **Multi-room service dispatch** — `set_state`, `select_color`,
  `play_show` and `stop_show` address every ear light entity in the
  target, transmitting once per room (was: first room only).
- **Vendored library updates** — demo-mode beacon catalogue
  (`DEMO_BEACONS` / `demo_beacon_label`), cascade phrase builders
  (`build_cascade`, `build_sparse_cascade`, `CASCADE_DELAYS`) and `cue`
  decode coverage.

### Changed

- **Sensor state cap** — the `last phrase` sensor truncates to Home
  Assistant's 255-character limit (252 + `...`); the full capture remains
  on the `all_frames` attribute.
- **Emitter availability** — IR transmitters resting at `unknown` (a
  healthy Tasmota emitter never publishes a state) are now usable; only
  `unavailable`, or not yet discovered, blocks a transmission. A dropped
  emitter warns once per lapse instead of per frame.

### Fixed

- Entity labelling used the wrong registry API and raised
  `AttributeError: 'EntityRegistry' object has no attribute 'async_update'`;
  now uses `async_update_entity`.

### Card

- The Left / Both / Right palettes sit side-by-side as fixed 7-wide grids
  so the 7 one-bit colours always fill the top row and the 30 shades flow
  below; swatch names become hover chips at this density.

## [0.7.7] - 2026-09-02

- HACS-installable integration with HACS/Hassfest CI.
- Card live vs batch (queued) Transmit mode, per-ear Off circles, and
  effect fixes (effects act on current colour; versioned card resource
  cache-busting).