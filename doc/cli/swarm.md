# `dotbot swarm` - operate the fleet over the air

Run experiments across many DotBots at once. `dotbot swarm` drives the
[SwarmIT](https://github.com/DotBots/swarmit) orchestration backend: it
OTA-flashes a sandbox app to every DotBot, starts/stops it, and watches status -
all wirelessly through a gateway.

For one cabled board, use [`device`](device.md). To build the apps you flash,
see [`fw`](fw.md). The host bridge and dashboard come from [`run`](run.md).

## The flow

```text
1. provision (once)   device flash mari-gateway + device flash swarmit-sandbox
2. host bridge        run gateway          (UART <-> MQTT)
3. the payload        fw fetch  (or fw build <app>)
4. operate            swarm               flash | start | stop | status | monitor
```

## 1. Provision once

Each DotBot needs the SwarmIT sandbox-host firmware; the gateway is an
nRF5340-DK running the Mari gateway firmware. Both are cabled flashes over
USB-C (the DotBot v3 has an on-board programmer - no separate J-Link needed).
Details and chip caveats live in [`device`](device.md).

```bash
dotbot device flash mari-gateway    --swarm-id 1234 --probe 10   # a DK -> gateway, net id 0x1234
dotbot device flash swarmit-sandbox --swarm-id 1234 --probe 77   # each DotBot -> sandbox host
```

## 2. Start the host bridge

The gateway board needs a host process bridging its UART to MQTT:

```bash
dotbot run gateway -m mqtts://argus.paris.inria.fr:8883 -p /dev/cu.usbmodem...
```

`run gateway` is the host *process*; `device flash mari-gateway` flashed the
*firmware* - same word, different objects.

## 3. Get the OTA payload

The OTA payload is a **sandboxed** app - a TrustZone non-secure `.bin`. Fetch a
release, or build your own:

```bash
dotbot fw fetch                        # the pinned releases -> ~/.dotbot/artifacts/<release>-<version>/
dotbot fw build spin                   # or build -> ~/.dotbot/artifacts/dotbot-firmware-local/spin-sandbox-dotbot-v3.bin
```

Sandbox apps include `dotbot`, `move`, `rgbled`, `spin`, `timer`. Artifact
names look like `spin-sandbox-dotbot-v3.bin`. (Bare `.hex` apps are *not* OTA
payloads - those are cabled via [`device flash`](device.md).)

The common demos have short names, so you rarely type a path - see
[Flash by name](#flash-by-name) below.

## 4. Connect

The connection is given as global options *before* the subcommand, or comes
from your dotbot config:

| Option | Meaning |
|---|---|
| `-n`, `--conn`, `--connection` | one string: `mqtts://host:port` (broker) or `/dev/ttyACM0` (serial gateway) |
| `-s`, `--swarm-id` | hex swarm id - **required for MQTT**, ignored for serial |
| `-c`, `--config-path` | swarmit's own `.toml` carrying the same fields, in place of the dotbot config |
| `-b`, `--baudrate` | serial baudrate (default `1000000`) |
| `-d`, `--devices` | restrict to a comma-separated subset of addresses |

See `dotbot swarm --help` for the full list.

```bash
dotbot config init --conn mqtts://argus.paris.inria.fr:8883 --swarm-id 1234
```

This writes a site whose broker is that one and selects it, with your swarm
id, in `~/.dotbot/dotbot.toml`; `dotbot swarm` reads it like the other
`dotbot` commands (pass `--conn` / `--swarm-id` to override). If the broker
needs a login, save it once with `dotbot config login argus.paris.inria.fr`,
or set `DOTBOT_MQTT_USER` / `DOTBOT_MQTT_PASS` for one run. The commands that act on robots
(`flash`, `start`, `stop`, `reset`, `autostart`) first print one line naming the site, broker
and swarm id they use and where each came from.

## 5. Operate the fleet

```bash
dotbot swarm status                                # who's out there + their state
dotbot swarm status -w                             # keep watching
dotbot swarm flash spin -ys                        # flash a bundled demo by name
dotbot swarm stop                                  # back to bootloader (before re-flashing)
dotbot swarm start                                 # (re)start the loaded app
dotbot swarm monitor                               # tail SWARMIT_EVENT_LOG from bots
dotbot swarm message "hello"                       # custom text to the bots
dotbot swarm autostart power-on                    # run the app at every power-on, no gateway needed
```

To replace a running experiment: `stop`, then `flash ... -ys`.

`swarm autostart off|power-on` stores when each robot starts its app by
itself, the same setting `dotbot device flash swarmit-sandbox --autostart`
writes by cable (see [device](device.md)). Only robots in the bootloader take
it, so `stop` first; a robot that takes a new policy restarts into the
bootloader. `dotbot swarm info` shows the policy each robot holds.

### Flash by name

`swarm flash` takes either a bundled app **name** or an explicit `.hex`/`.bin`
**path**. A name resolves to the matching `<app>-sandbox-dotbot-v3.bin` in the
dotbot-firmware set `-f` selects: the pinned release by default (fetched if
missing), `-f local` for your own `dotbot fw build`, or any other value
[`device`](device.md#which-firmware--f) takes. A path is flashed as-is. List
the names with `dotbot swarm flash --list` (they're also summarized at the foot
of `dotbot swarm flash --help`):

| Name | Firmware | What it does |
|---|---|---|
| `remote-control` | `dotbot-sandbox-dotbot-v3.bin` | drive the DotBot from the UI / keyboard / joystick |
| `spin` | `spin-sandbox-dotbot-v3.bin` | the DotBots spin in place |
| `lights` | `rgbled-sandbox-dotbot-v3.bin` | the on-board RGB LED |
| `calibrate` | `calibrate-sandbox-dotbot-v3.bin` | LH2 capture on the robot's own button |

For another board or an app outside this list, pass the full `.bin` path.

### `swarm flash` flags

| Flag | Meaning |
|---|---|
| `--list` | print the bundled-app names and exit |
| `-f`, `--fw-version` | which dotbot-firmware set a bundled name comes from (default: the pinned release) |
| `-y`, `--yes` | flash without the confirmation prompt |
| `-s`, `--start` | start the app once flashed |
| `-t`, `--ota-timeout` | seconds per OTA ACK (default `0.7`) |
| `-r`, `--ota-max-retries` | retries per OTA message (default `10`) |

## 6. LH2 calibration over the air

Capture a Lighthouse-2 calibration from one DotBot without a cable, then push
it to the fleet. Choosing the points, the span overlay and troubleshooting live
in the [LH2 calibration guide](../guides/lh2-calibration.md).

```bash
dotbot swarm flash calibrate -ys          # the app that captures on a button press
dotbot swarm calibrate-lh2 collect        # the field's four corners -> solve -> save
dotbot swarm calibrate-lh2 push <id>      # send it to every robot
```

`collect` asks for the four corners of the site's field in turn, and captures
each when you press the DotBot's button; `--over <area>`, `--square <mm>` and
`--points` choose other points. It solves every station and saves the result
under `~/.dotbot/calibrations/<site>/`. `push` then sends it to every robot -
the whole site shares one calibration. It takes a file path, a `--tag` or an
id prefix, and refuses robots that report another site or run sandbox
firmware older than this `dotbot`. (`collect --push` sends only to the robots
whose captures built it, stopping their app first.) A robot in its app drops a
calibration: `push` refuses a robot you name that is in its app, and a push to
the whole fleet leaves such robots out and lists them, or refuses when none is
left. `dotbot swarm -d <addresses> calibrate-lh2 push <id>` sends to those
robots only.

### Spin calibration (experimental)

The corner method above stays the default and the reference. `collect --spin`
is another way that needs no marks on the floor: each robot spins twice in
place where it stands, and the circles its photodiode traces fix the floor up
to a rotation and an origin; the spin radius sets the scale. The
[LH2 guide](../guides/lh2-calibration.md#spin-calibration-over-several-stations)
walks through it end to end.

```bash
dotbot swarm -d <addresses> calibrate-lh2 collect --spin
dotbot swarm calibrate-lh2 show <id> --next-round 4
dotbot swarm -d <addresses> calibrate-lh2 collect --spin --append <id>
dotbot site init <name> --from-calibration <new id>
dotbot swarm -d <addresses> calibrate-lh2 push <id in the new site> --site <name> --site-changed
```

`collect --spin` reads every robot's device info before it moves anything.
It refuses, with nothing flashed, when a robot gives no device info or is
resetting or programming;
otherwise it flashes the `calibrate-spin` app onto the robots on another app,
from the firmware set their app came from (`-f` picks another set), and waits
until each one reports the new image's digest. It then spins the robots,
solves, saves, and prints the commands that follow, ending with the line that
puts the robots' own app back, such as
`dotbot swarm -d <addresses> flash -y -f <set> remote-control`. When anything
fails after the flash, it prints that line before the error.
Without `-d` it spins every robot of the swarm. `--tag` and `--push` work as
for the corner method; `--points`, `--over` and `--square` do not apply.

Spread the robots about 250 mm apart over the area to calibrate. Each station
needs at least 3 circles that pass the health check (round, and the size of
their peers), and 8 or more hold its frame better; a circle of the wrong size
that keeps the rest from solving is left out and reported as dropped. The
robots define a **field**: the minimum-area rectangle around their spin
centres, grown by what a spinning robot sweeps. The calibration's frame is
aligned to that field, zero at its top-left and +y along the robots' starting
heading (along the field's long side when the robots started facing different
ways), not to the site's anchor, so `dotbot site init` turns it into a site of
its own.

**Several stations** are solved together. A circle two stations both see
**ties** them; a tie needs 2 or more shared circles at least 300 mm apart, and
4 or more over 600 mm are advised. The report lists each station's circles,
residual and rectangle (the area where its fixes are accepted), each tie's
strength, and a predicted error map. A station tied to no other stops the
solve: spin more robots where it and a tied station both see them, or leave
it out with `--drop-station N` (N is the index, channel minus 1).

**Rounds.** `--append <id>` collects another round onto a saved spin
calibration and solves every round together, saving a new file and keeping
the old one. `show <id>` prints a calibration's stations, ties and error map
from the file alone, and `show <id> --next-round N` says where N robots should
spin next to strengthen the weakest ties and the worst predicted error, in
that calibration's frame. A round is appended to the free-mode calibration
itself, never to one made from it by `site init` or `place`; `--append` on
those names the one to use.

**Anchors.** `--anchor ADDRESS=X,Y`, given for two or more robots, says that
robot spins with its pivot on the known site point X,Y mm. The calibration is
then in the site's own frame and needs no `site init`. Spread the anchors
across the site: anchors bunched together leave the far end's yaw loose.

**Placing.** `place <id> --to-calibration <other>` moves a free-mode spin
calibration onto the site and frame of another calibration through a station
both solved, prints the fitted turn, shift and residual, and saves the result
in that site. `--station INDEX` picks the station when they share several.

**Pushing.** A calibration goes to the robots one message per station,
keyed by a 16-bit station mask, so stations on any channels (say 3 and 9) are
pushed as they are, each with its own rectangle. `push --dry-run` prints those
messages and sends nothing.

| Flag (with `--spin`) | Meaning |
|---|---|
| `--spin-radius MM` | Radius of the photodiode's circle, which sets every distance. Default: the site's `spin_radius_mm`, else the robot model's value. |
| `--drop-station N` | Leave station N out of the solve; repeatable. |
| `-f`, `--fw-version` | The dotbot-firmware set `calibrate-spin` is flashed from: a release tag, `latest`, a set built by `dotbot fw build`, or a directory. Default: the set each robot's app came from, else the pinned release. |
| `--append ID` | Collect another round onto this spin calibration (a path, its tag or its id prefix). |
| `--anchor ADDRESS=X,Y` | This robot spins on the known site point X,Y mm; two or more. |

Every distance scales with the radius of the photodiode's circle, 51.4 mm by
default on a DotBot v3, not the 53.5 mm from photodiode to axle midpoint: a
robot spinning in place does not pivot exactly on the axle, since the caster
drags and moves the turning point toward the photodiode (measured on carpet
against a camera registered to floor markers). That depends on the robot and the
floor, so on a different surface measure it once (camera or tape) and pass
`--spin-radius MM`, or set `spin_radius_mm` in the site's
[`site.toml`](../reference/configuration.md#sites); `site init` writes the
calibration's radius there. A single robot whose caster binds differently
fails the peer-size check and is left out.

## Two web servers - don't mix them up

| Command | What it serves | Default port |
|---|---|---|
| `dotbot run controller` | drive/visualize Web UI + REST/WS | `8000` |
| `dotbot swarm serve` | SwarmIT FastAPI orchestration backend | `8001` |

`dotbot swarm` auto-discovers a running `serve` daemon; pass `--no-server` to
skip the probe and run an in-process controller for that one invocation. Use
`serve --local` for a zero-config local backend; `dotbot run controller`
starts one by itself beside an MQTT connection, or reuses the one running.

See `dotbot swarm <command> --help` for every flag.
