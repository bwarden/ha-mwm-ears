# Home Assistant integration: `mwm_ears`

[![HACS](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/bwarden/ha-mwm-ears)

Controls Disney "Made With Magic" / Glow With The Show ears through Home
Assistant's **infrared entity platform** (HA 2026.4+). Requires at least
one infrared proxy configured in HA (e.g. an ESPHome IR/RF proxy); the
integration is a *consumer* on that platform, not a hardware transport
itself.

> **Disclaimer:** Independent community project for interoperability with
> independently purchased hardware. Not supplied by, authorized by,
> affiliated with, or endorsed by Disney. "Made With Magic", "Glow With The
> Show", and all related names and marks are trademarks of their respective
> owners.

The component is self-contained: the MWM protocol library is vendored
under `custom_components/mwm_ears/_mwm/` (framing, CRC-8/Dallas,
palette tables, phrase decoder, timing codec) from the published
[`python-mwm`](https://github.com/bwarden/python-mwm) repository, pinned to
that repo's release tag. The framework's `Command` envelope type comes from
`infrared-protocols`, which Home Assistant's own `infrared` component already
installs, so the manifest does not (and must not) re-list it; MWM support
itself lives here.

## Install via HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=bwarden&repository=ha-mwm-ears&category=integration)

1. In HACS, add `https://github.com/bwarden/ha-mwm-ears` as a **custom
   repository** (category: **Integration**), then install it.
2. Restart Home Assistant.
3. Add a room via Settings -> Devices & Services -> Add Integration ->
   "MWM Ears".

The bundled Lovelace card is served and registered automatically (see
[Lovelace card](#lovelace-card)); no dashboard Resources step is needed.

## Install manually

Unpack the distribution into your HA config directory:

```
unzip dist/mwm_ears.zip -d ~/.homeassistant/
```

(or copy `custom_components/mwm_ears/` by hand). Restart Home
Assistant, then add a room via Settings -> Devices & Services -> Add
Integration -> "MWM Ears". One integration instance represents ONE MWM
room and binds two infrared entities -- usually two halves of the same IR
box, which the form suggests together; either half is optional:

- **Infrared emitter** -> exposes *Ears*, *Left Ear* and *Right Ear*
  lights driving every MWM ear in range as one paired set (all
  three share a device and always agree -- they are views over one
  room-state store). *Ears* maps to the protocol's native both-ear
  frames; *Left Ear* to the left-only frames; *Right Ear* is the
  composed proxy (both -> right color, then left-only restore).
  *Ears* is on when either ear is on, so turning it off turns both off.
  - Any color from HA's picker snaps to the nearest representable shade
    using hue-dominant matching (hue drift is penalised far more than
    brightness drift, so dark/muted requests stay in family instead of
    leaping to a bright neighbour), then transmits ONLY verified corpus
    frames (the verified corpus in python-mwm's
    [`samples/mwm-gwts-colors.tsv`](https://github.com/bwarden/python-mwm/blob/main/samples/mwm-gwts-colors.tsv);
    rig session 2026-08-23 confirmed multi-byte phrases are sequential
    opcode scripts -- last opcode wins on both ears -- so no per-side
    fused phrases are ever invented):
    - simple colors: both-ears `90 6X`, left-only `90 68+X`. Left-slot
      changes send the single left-only form (no visible flash); right
      changes compose `90 <right>` + `90 <left-only restore>`.
    - palette shades: both-ears `91 0E pp`, left-only `91 0E pp|80`.
      Right picks compose both+restore when the left ear already holds a
      palette shade, else degrade to the both-ears form.
    - equal pairs use just the canonical single frame (incl. `90 60` off).
    No leading `24` override precedes color writes: it blacks the ears
    for seconds and the canonical frames land without it (rig-verified).
    Effect invocation still leads with `24` (doc: required to escape a
    running program). Each logical command re-transmits as a GROUP --
    frames back-to-back, two passes ~1.8 s apart, mirroring the proven
    `ir-mwm-send` recipe for receivers that drop cold single frames.
  - Effects appear in HA's drop-down (the entity declares EFFECT
    support) and apply to the ears as a whole -- the protocol has no
    per-ear effect invocation. Effect picks invoke verified `48 XX`
    programs (bare, no `24` reset) seeded from the current colours.
    Bare toggles re-issue the remembered color, defaulting to white.
  - Brightness is a room-wide dimmer, not a per-ear one: the `D0 3E`
    level (an `48 0D` sequence held with `58 00`) is one level for the
    whole pair, so the slider on any of the three entities dims both ears
    (rig probes 2026-12-02 ruled out every per-ear form -- level clause
    per color, the color opcode's ear bit, the `D0 BE` mirror). A dim
    pass sends the level and then re-issues the pair's current colours, so
    palette shades and split pairs land on it too; the level is sticky,
    so later color picks and effects run at it until changed. Running a
    dim pass restarts the held colour program, which ends any effect.
  - By default the lights follow the room (passive): an overheard FOREIGN
    command (wand or other transmitter) is adopted into the displayed
    state and pauses our repeats until your next action; idle beacons keep
    the effect label current without touching anything. **Off is never
    repeated** beyond its initial multi-burst; effect invocations likewise
    fire once.
  - The *Enforce Ears* switch (one per room) flips this to sole control:
    when ON, the integration takes over: it re-asserts the light-entity
    state immediately any time it hears a foreign MWM phrase (beacon, wand,
    or other transmitter) rather than adopting it -- ears are pulled back
    onto your state, held OFF or ON. On the periodic timer: an enforced ON
    is re-asserted every ~10 s (to hold color against demo/standalone
    drift), while an enforced OFF backs off to every ~90 s -- just under
    the ~2 min after which ears fall back into demo mode -- so they stay
    dark without flogging the IR bus. Foreign commands are overridden rather
    than adopted; our own echoes are ignored. A beacon that proves the ears
    physically alive never moves an enforcing room's light entity either --
    the held command is the whole truth for its display, so a held OFF stays
    showing off even while the ears demo-beacon beneath the re-assert. When
    the switch is switched ON, whatever the room is *currently* showing
    (including a state a foreign wand just drove) becomes the held state, so
    the first re-assert never overrides the live display with a stale
    command. **Enforcement never assumes off**. Defaults to OFF (passive).
  - The assume-off silence rule applies only while NOT enforcing: if no
    beacon is heard for ~180 s (3 min) while a light is ON (and the enforce
    switch is off), we assume the ears powered off and the lights reflect
    off. The window exceeds the ~2 min of silence ears naturally show after
    a command before they begin demo-beaconing again, so it can't misfire on
    an on-but-quiet pair. A room that is enforcing instead always re-asserts
    its target state.
- **Infrared receiver** -> captured timing signals are decoded locally
  (end-bit-swallowed bytes recovered by CRC brute-force) into diagnostic
  sensors:
  - *last phrase*: message A of the most recent capture (the whole capture
    when it wasn't a bundle), with our decoded interpretation; the state is
    truncated to Home Assistant's 255-character cap when a single non-bundle
    capture carries many repeated frames (the full capture is always on the
    `all_frames` attribute),
  - *last companion*: message B of an A-B-A' bundle -- effect/cycle/clock
    parameters; state is `none` unless the last capture was a bundle. A'
    duplicates A and is not reported separately,
  - *assumed state*: best-effort inference of what nearby ears are doing,
    aggregated across ALL receivers and transmitters in the room,
  - *message count*: traffic volume since start.

Both halves' entities live on one Home Assistant device, whether the
emitter and receiver are the same physical box or not. At startup the
integration waits for the bound infrared entities to exist (retrying with
backoff), so MQTT-discovered IR boxes that appear late simply delay the
room instead of requiring a manual reload. Diagnostic sensors carry
descriptive names (Last Phrase, Last Companion, Assumed Ear State,
Message Count) rather than sharing the room name. Entries created
before v0.3 (per-kind transmitter/receiver bindings) cannot migrate;
delete and re-add them.

## Lovelace card

A Lovelace custom card is bundled with the integration
(`custom_components/mwm_ears/frontend/mwm-ears-card.js`) for controlling the
ears from the dashboard. It shows three palettes — **Left Ear**, **Both
Ears**, **Right Ear** — with every representable color, plus an **effects**
picker, all driven through the integration's `light.*` entities so each pick
emits the correct, verified IR frames (color snapping, per-side composition,
and effect invocation are all handled by the integration).

### Install

The card ships inside the integration and is served straight from its install
path, so installing the component is enough — no manual copy into `www/` and
no separate resource registration:

1. Install the integration (HACS, or unpack the release zip into
   `custom_components/mwm_ears/`) and restart HA.
2. Nothing else. On storage-mode dashboards (the default) the integration
   registers the card module itself as a Lovelace resource, using a card URL
   versioned with the integration version
   (`…/mwm-ears-card.js?v=<version>`). When an updated integration is
   installed the registered URL changes, so the frontend fetches the new card
   instead of serving a stale one from the browser/app cache.

*YAML-only resource mode:* an integration cannot edit YAML resources. Add the
entry by hand, using a `?v=` suffix matching your installed version (the
integration logs the exact URL at startup):

```yaml
resources:
  - url: /custom_components/mwm_ears/frontend/mwm-ears-card.js?v=<version>
    type: module
```

If static serving is unavailable on your install (the log prints a warning),
fall back to copying `frontend/mwm-ears-card.js` into your HA `www/`
directory (e.g. `www/community/mwm_ears/mwm-ears-card.js`) and register the
resource URL `/local/community/mwm_ears/mwm-ears-card.js` instead. You can
also use *JavaScript* mode (paste the file contents) in either flow.

### Configure

A card element (via the visual editor, or YAML):

```yaml
type: custom:mwm-ears-card
entity: light.ears            # the "Ears" (Both) light — required
left_entity: light.left_ear   # optional
right_entity: light.right_ear # optional
title: My Ears
```

- `entity` is the Both-ear light; it drives the "Both Ears" palette and the
  effects picker.
- `left_entity` / `right_entity` are optional. The card auto-detects them as
  the `side`-stamped lights that share the Both entity's Home Assistant
  device (the integration registers the Left/Both/Right lights on one device
  per room), so `entity` alone is enough on a fresh install. Set them only to
  override the detection. A side whose entity is neither configured nor
  detected is shown read-only.
- The swatches come from the live `color_palette` entity attribute
  (`custom_components/mwm_ears/_mwm/palette.py::color_palette`), so the card
  always shows exactly the colors the integration can represent — no palette
  copy in JS.
- The three palettes sit side-by-side — **Left**, **Both**, **Right** — each
  a fixed 7-wide grid, so the 7 one-bit simple colors always fill the top
  row and the 30 palette shades flow into the rows below. At this density
  each swatch is a square cell whose name appears as a hover chip (the
  per-ear **Off** label stays visible); the On/Off and Effects rows stay
  full-width.

### Behavior

- Clicking a swatch calls the integration's `mwm_ears.select_color` action
  with the exact catalog selector (`simple:0x61`, `palette:4`) on the
  matching side entity. The action sends the selected shade **exactly** —
  bypassing color-wheel snapping — so near-identical shades that are
  distinct protocol commands (simple `0x61` blue vs palette `0x04` pure
  blue) can be sent and tested individually. The active swatch is matched by
  the entity's `color_identity` attribute (kind + code/index), never by RGB.
- Each ear section ends with an **Off** circle that turns just that ear off
  (the other ear keeps its color); it is highlighted while that ear is off.
  The global On / Off row covers the whole pair.
- Picking from the HA color wheel still snaps to the nearest shade, and
  palette shades that look identical to a one-bit simple color (e.g. lime
  green → simple green) resolve to the simple opcode, whose left-only
  primitive is a single command.
- **On / Off** control the whole pair (the Both entity). **Restore color**
  clears a running effect and re-issues the remembered color (a bare
  `turn_on`); it does not turn the ears off.
- The **Effects** picker runs a room-wide effect program via the Both entity
  (effect programs are not per-ear).

### Live vs batch (queued) mode

The card has two modes, toggled by a button under the title:

- **Live mode** (default): a swatch click, per-ear Off, or effect pick
  transmits immediately — the same behaviour as before.
- **Batch mode**: picks are queued instead of sent; a **Transmit** button
  sends everything as one `mwm_ears.set_state` call, and **Clear** drops the
  queue. The mode persists across redraws/restarts via the card `mode: batch`
  config key. A queued pick is shown in the summary line under the controls
  (`L=0x62 fx=Color rotation`).

In batch mode the transmit is effect-then-colors: picking an effect sweeps it
onto the *current* ear colours first, then re-issues the queued colours so
the running program adopts them. This matches the protocol (park/`48 XX`
effect frames carry timing, not colour — the program acts on the ear's
already-active palette) and the rig's verified result (pulse then blue = both
ears pulsing blue in unison).

The `select_color` action is also available from HA's Actions developer
tool, scripts, and automations. Its `color` field accepts a catalog name
(`"lime green"`, `"pure blue"`, case-insensitive, tolerating spelling
variants such as `gray`/`grey`) or a `"kind:value"` selector
(`"simple:0x61"`, `"palette:4"`, or `"palette:white"`), and targets any of
the three side entities.

### Native automation action: `mwm_ears.set_state`

`light.turn_on` can only express one ear at a time and cannot mix a palette
shade with a simple color in one action. For automations, `mwm_ears.set_state`
operates on the whole pair:

```yaml
action: mwm_ears.set_state
target:
  entity_id: light.mwm_ears_office_ears   # the Both entity (or mwm_ears device)
data:
  color: "simple:0x62"      # both ears in one native frame — or use per-side:
  left_color: "off"          #   left ear only (verified left-only form)
  right_color: "palette:4"   #   right ear only (composed fused form)
  effect: Color rotation     # room-wide program, run first so it adopts the colours
```

Multiple rooms can be targeted at once (the target accepts any list of our
light entities); each pair transmits the command once.

Fields:

- `color` — applies to both ears at once (protocol's native both form,
  a single transmission) when no side field overrides it.
- `left_color` / `right_color` — per-ear override, each accepting `"off"`,
  a catalog name, or a `"kind:value"` selector; the other ear stays exactly
  as it is (left-only / fused forms, no intermediate flash).
- `effect` — one of the effect-list programs. When set, the effect is issued
  FIRST (as a bare `48 XX` + any `58` cycle companion — no `24` reset, which
  blanks the ears), then the chosen colours are re-issued so the running
  program adopts them (rig-verified: pulse then blue = both pulsing blue).
  Effects run on the ear's current palette; park/`48 XX` frames carry timing,
  not colour.
- `incantation` — instead of a bare `effect`, run a verified *show
  incantation*: a single fused phrase in the exact shape captured from real
  park/wand/hat transmitters (per-ear palette + simple other ear + cycle
  timer + effect invoke + closing `D0` clause), reproduced byte-for-byte
  from the corpus. One of `pulse`, `strobe`, `fade` (out countdown),
  `rotation` (colour rotation + delayed fade-out), or `off` (stop the
  program: catalogue invoke-off `48 1F`; with no `left_color`/`right_color`
  it instead darkens both ears via `apply_off`). `pulse` reads a palette
  shade from `left_color` and the simple colour from `right_color`/`color`;
  the other effect incantations default to the current colours. See
  python-mwm's
  [`docs/mwm-show-protocol.md`](https://github.com/bwarden/python-mwm/blob/main/docs/mwm-show-protocol.md)
  §13 for the source frames each derives from and `_mwm/incant.py` for
  the builders.

Identical picks collapse to one frame, and off-ing an already dark ear is a
no-op, so the rig is not spammed by re-bursts. This action is the intended
entry point for later timing/sync/countdown fields.

### Show replay: `mwm_ears.play_show` / `mwm_ears.stop_show`

`mwm_ears.play_show` replays a `.msh` show script through the room's infrared
emitter. Unlike the maintainer's MQTT capture-rig sender, this goes
through Home Assistant's `infrared` entity platform, so it works on **any**
transmitter entity — ESPHome or MQTT — not just a Tasmota IR topic.

```yaml
action: mwm_ears.play_show
target:
  entity_id: light.mwm_ears_office_ears
data:
  file: mwm_shows/park-cascade-demo.msh   # relative to the HA config dir
  repeat: 1
  reset: true
```

Any number of rooms can be targeted at once (the target accepts a list of
our light entities); the same show then plays on every targeted room,
validated once before any room starts so a bad script or an unavailable
emitter starts nothing.

- `file` — path to a `.msh` file. Relative paths resolve under the Home
  Assistant config directory (`/config`); absolute paths are used as-is.
- `script` — inline `.msh` text, as an alternative to `file`.
- `repeat` — play count (default 1).
- `reset` — send an all-off frame when the show finishes (default true).

The parser supports the verbs the generator and sample corpus emit: `hex`
full frames, and `cue hex` / `cascade hex` delay-led phrases (with an
optional `members` clause). A `cue` expands to its countdown chain exactly
as `tools/mwm-send.py` does — the `F?` bytes pre-roll by their low nibble
× 100 ms and the immediate `20` go copy lands on the beat's `@ms` — and
consecutive publishes are held to a 30 ms gap, dropping pre-roll members
that cannot fit. Playback runs in the background and returns immediately;
`mwm_ears.stop_show` cancels it, as does unloading the entry. Show frames
are marked as ours, so their echoes do not look like a foreign wand, the
passive assume-off rule stays quiet, and enforcement stands down until the
show finishes — the show owns the room for its duration.

If the room's emitter is unavailable, `play_show` raises a descriptive error
instead of starting a show that could not be heard. Mid-playback, frames for
an emitter that drops offline are skipped and logged once per outage (they
are *not* silently thrown away). Note that healthy IR transmitters — e.g. a
Tasmota emitter, which never publishes a state — normally rest at
`unknown`, and that is a perfectly usable state.

A new `play_show` is **rejected** while a show is already running on the
same room: it raises an error telling you the active show's name and to call
`mwm_ears.stop_show` first. Repeated invocations can never stack or
silently restart a long show — each room plays at most one show at a time.

### Known issue: Tuya-firmware S18 IR blasters compress the bit clock

An S18-style IR blaster running **Tuya's stock firmware** (Tuya Local)
emits the MWM grid with the whole **bit clock ~8 % fast** (effective baud
≈2600 vs 2400): marks stay near-true but every space is shortened by a
fixed ~88 µs, so the mark+space period per bit falls short of 2×417 µs
(measured 2026-09 against a Tasmota TX through the same receivers: 1-tick
spaces 330 µs vs the nominal 417 µs, all longer spaces equally clipped).

Tolerant decoders like IRremoteESP8266 (Tasmota; ±150 µs/tick) still decode
these frames as valid MWM, which is why such a signal "looks fine" to a
Tasmota receiver yet real ears do not respond reliably: their tick clock is
strict and the short spaces walk the sampling point out of the bit window.

**Firmware-specific, not hardware:** the identical S18 hardware reflashed
with ESPHome/LibreTiny emits a correct bit clock (measured 2402 baud,
per-bit period 99.9 %). Its mark/space split is symmetric-shifted
(~±100 µs: marks 124 %, spaces 76 % of nominal) but the bit period itself
is exact, so the ears decode it. A Tasmota IR blaster is likewise exact
(mark and space both within ±7 %).

The Tuya-firmware compression is a fixed offset, so it is compensated by
pre-stretching every space by 88 µs before sending. The compensation is
keyed to the emitter's firmware identity — the entity must be exposed by the
`tuya_local` integration *and* its config entry must select the
`basic_ir_remote` driver (the S18 family). The identical board reflashed with
ESPHome/LibreTiny is exposed by `esphome`, and Tasmota transmitters by
`mqtt`; neither is corrected, so no other room's timing changes.

Rooms whose emitter was positively identified as an affected S18 also get a
per-room **"S18 Space Compensation"** switch on the MWM Ears device. Leave
it on to pre-stretch spaces; flip it off to send the nominal grid (the escape
hatch if a future firmware revision stops needing the correction).

## Room-level awareness

Every receiver feeds one shared hub. When it hears commands we did not
send -- wand pushes, another transmitter, idle beacons from ear hats --
the light entities reflect what was understood of them, and periodic
repetition suspends until you act again (we don't fight other controllers
for the room). Our own transmissions echoed back within a short window are
recognized as such and ignored for this purpose.

## Development

Tests use the stdlib only (`unittest`; homeassistant is not installed in
this environment). The vendored library and the pure state logic in
`ears.py` (refresh policy, ours-vs-foreign discrimination, suspension)
are fully unit-tested; the HA platform modules are syntax-checked.

```
make test    # build + run the stdlib unit suite, or:
PYTHONPATH=. python3 -m unittest discover -s tests -v
make dist    # rebuild dist/mwm_ears.zip for manual HA deploy
```

| Path | Purpose |
|------|---------|
| `custom_components/mwm_ears/_mwm/` | protocol library (framing, timings codec, decoder, palette) |
| `custom_components/mwm_ears/ears.py` | pure state logic: pair desired-state, refresh/suspend rules, observed-traffic hub |
| `custom_components/mwm_ears/show.py` | `.msh` show parser, publish scheduler, and background replay player |
| `tests/` | unittest suite for both |
| remaining modules | HA glue: config flow, light/sensor/switch platforms |

`tests/_bootstrap.py` loads `_mwm` standalone by path, and `ears.py`
falls back to the same alias when loaded outside a package, keeping
everything testable without homeassistant installed.

### Releases & versioning

The integration embeds the MWM protocol library from the published
[`python-mwm`](https://github.com/bwarden/python-mwm) repository under
`custom_components/mwm_ears/_mwm/`, pinned to that repo's release tag (the
tag is python-mwm's documented contract for vendored consumers). **Before
tagging a release, pull the pinned library in and verify it:**

```
make vendor   # clone python-mwm at the pinned tag (tools/vendor_mwm.py's
              # _MWM_TAG) into a gitignored .mwm/ cache, copy python/mwm
              # into _mwm/, and regenerate the services.yaml effect options
              # (MWM_SRC=... to vendor from a local checkout instead)
make test     # run the full suite against the freshly vendored library
```

To move to a newer library release, edit `_MWM_TAG` in
`tools/vendor_mwm.py`, then run `make vendor` + `make test`.

`make vendor` copies each library module byte-for-byte (the library is the
single source of truth for framing, palette, effects, and the effect
companion) and rewrites the effect `options:` list in `services.yaml` from
the vendored catalogue, so the effect selector and the library never drift.
A contract test fails if the committed `_mwm/` copy is not the release the
pin names. Commit the vendored bump + regenerated `services.yaml` as a
reviewed unit, then proceed as before:

HACS takes the version from the latest GitHub *release* (tag prefixed `v`,
e.g. `v0.8.2`) -- a bare tag is not enough. A release: run `make vendor` +
`make test`, commit the vendored library, tag `v<version>`, push the tag;
the `Release` workflow validates the tag matches both `manifest.json`'s
`version` and `const.py`'s `INTEGRATION_VERSION`, runs `make test`, builds
`dist/mwm_ears.zip`, and attaches it to the release -- so let that workflow
finish before telling users to update. CI validates the committed vendored
state (it has no `.mwm/` cache and never reaches the network); the pull-in
happens locally via `make vendor`. Bumping a version for a card-visible
change is required so the registered card URL
(`/custom_components/mwm_ears/frontend/mwm-ears-card.js?v=<version>`)
cache-busts and the frontend picks up the new card.

## Rig research tools

This repo is the self-contained Home Assistant integration. The interactive
**rig research tools** (which drive and analyse real ears directly over MQTT
with no Home Assistant) live in a separate `ir-remote-tools` monorepo that
is not published: they are the maintainer's own hardware-rig harness, not
part of the install. They share the same `mwm` protocol library vendored
here under `custom_components/mwm_ears/_mwm/`. The public protocol reference
and capture corpus are in
[python-mwm](https://github.com/bwarden/python-mwm) (`docs/`, `samples/`).

### color cycle test (`tools/color_cycle.py`)

Sends every simple color, palette shade, composite frame, and built-in
effect one at a time via MQTT (Tasmota IRsend), prompting for free-form
notes after each command. Results are logged to a JSON file for later
analysis. `--effects` runs a per-effect issuance-method probe instead.

### offline analysis (`tools/analyze_log.py`)

Parses a log produced by `color_cycle.py` (or a manually assembled
equivalent) and attempts to **decipher every observed command** — full
decoding where possible, or a note that the command could not be fully
decoded.

**Run both from the `ir-remote-tools` repo**, where they live at `tools/`
alongside the shared `_mqtt.py` / `_bootstrap.py` helpers; the flag tables
and usage are documented in that repo's README and `docs/`.
