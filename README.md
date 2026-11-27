# Cultiva Client

Client-side application for **Cultiva** intelligent gardens. It runs on a Linux
host (a Raspberry Pi 5 or any amd64/arm64 machine) connected by USB to a
microcontroller with sensors and actuators. The client:

- Reads sensor data from the microcontroller and stores it in a local SQLite
  database.
- Switches actuators (irrigation, heating, lighting, UV lighting, shading) on
  and off, either automatically or on remote command.
- Takes periodic photos of the garden with a webcam.
- Sends a daily supervision request to the Cultiva servers, which reply with a
  health assessment, advice, actuator commands and optimal ranges for each
  variable.
- Keeps a socket.io connection to the servers so the garden can be monitored and
  controlled remotely.

The interface is available in English and Spanish and follows the system locale.

---

## Installation with the built .deb file

Prebuilt Debian packages are available for **amd64** and **arm64** (Raspberry
Pi) on the
[Releases page](https://github.com/Vanadium-Milk/cultiva-client/releases):

- `cultiva_v1.0.0-beta_amd64.deb`
- `cultiva_v1.0.0-beta_arm64.deb`

Download the one that matches your architecture and install it:

```sh
sudo apt install ./cultiva_v1.0.0-beta_arm64.deb
```

Using `apt` (rather than `dpkg -i`) pulls in the dependencies automatically:
`systemd`, `curl`, `libssl3`, `libgcc-s1`, `libc6` and `zlib1g`.

The package installs:

| Path                                  | Purpose                                    |
| ------------------------------------- | ------------------------------------------ |
| `/usr/bin/cultiva`                    | Background service (the garden controller) |
| `/usr/bin/cultiva-cli`                | Setup and maintenance tool                 |
| `/etc/systemd/system/cultiva.service` | systemd unit for the service               |

The post-install script creates `/etc/cultiva/` (configuration) and
`/var/lib/cultiva/captures/` (data and photos).

After installing, run the setup described in [Usage](#usage-with-the-cli).

---

## Usage with the CLI

All commands need root privileges.

```text
usage: cultiva-cli <configure | compile>
```

### `sudo cultiva-cli configure`

Interactive setup wizard. It walks you through:

1. **Server mode.** Choose between the official Cultiva servers (recommended;
   needs an account on [proyectocultiva.org](https://www.proyectocultiva.org))
   or standalone mode (expert). With the official servers you can register a new
   account or log in to an existing one. The session token is encrypted with
   `systemd-creds` and stored in `/etc/cultiva/jwt.cred`.

   > **Standalone mode is not implemented yet.** The wizard lets you pick it,
   > but the service always connects to the official servers regardless of this
   > setting. Standalone mode, where the device acts as its own server, is the
   > next planned feature (see [Planned features](#planned-features)).

2. **Sensors.** Select the sensors attached to your microcontroller.
3. **Actuators.** Select the actuators attached, then select which of them use
   inverted logic (on when the signal is low, as with many relay modules).
4. **Arduino CLI.** Installs or updates
   [`arduino-cli`](https://arduino.github.io/arduino-cli/) and the `arduino:avr`
   core.
5. **Board detection.** Detects the connected board's serial port and FQBN
   (fully qualified board name, e.g. `arduino:avr:uno`). If detection fails, you
   type the port (e.g. `/dev/ttyACM0`) and the FQBN yourself, and the matching
   core is installed.
6. **Saving.** Writes `/etc/cultiva/settings.toml` and creates the readings
   database.
7. **Firmware (optional).** Compiles the firmware and uploads it to the board
   (see below).

If a configuration already exists, the wizard asks before overwriting it.

### `sudo cultiva-cli compile`

Downloads the latest firmware from the
[cultiva-microcontroller](https://github.com/Vanadium-Milk/cultiva-microcontroller)
repository, installs the libraries it needs, compiles it for your board and
sensor/actuator selection, and uploads it. Run this again whenever you change
your hardware or want to update the firmware.

> **Note:** the message at the end of `configure` mentions
> `sudo cultiva compile`. The correct command is `sudo cultiva-cli compile`.

### Privacy and the official service

The official service is currently free to use and isn't bound by any terms of
service or usage agreement. It doesn't collect your garden data:

- **Everything stays on your device.** Readings, photos, context, assessments
  and ranges are stored only on the host, under `/etc/cultiva/` and
  `/var/lib/cultiva/`.
- **Remote requests are relayed, not stored.** When you use the mobile app, the
  server passes data between the app and your device without keeping a copy.
- **Account details only.** The server stores just what it needs for your
  account: your email, user name and a hashed password.
- **Supervision is processed, not stored.** Once a day, the last 20 readings,
  your garden context, the current actuator state and one photo are sent to the
  server for evaluation. The server forwards them to the Anthropic API (Claude)
  entirely anonymously, which generates the assessment, and keeps no copy.
  Moving photo assessment to fine-tuned models is a long-term goal (see
  [Fine-tuned models for photo assessment](#fine-tuned-models-for-photo-assessment-long-term)).

### Starting the service

```sh
sudo systemctl enable --now cultiva.service
```

Follow the logs with:

```sh
journalctl -u cultiva.service -f
```

The service restarts automatically on failure (after 120 s).

### Mobile app

There is a mobile app for monitoring and controlling the garden remotely: live
readings, photos, health assessments, manual and automatic actuator control, and
editing the garden's context. It is **not on the Play Store yet**. Its source
code and build instructions are in its own repository:
[Cultiva-mobile](https://github.com/Vanadium-Milk/Cultiva-mobile).

The app talks to the client through the official servers. Once standalone mode
is implemented, using the app with a standalone device will require setting up
your own tunnelling or port forwarding.

---

## Configuration through TOML files (Optional)

The CLI generates all configuration, but the files are plain TOML and can be
edited by hand. Restart the service after editing
(`sudo systemctl restart cultiva.service`). If you change sensors or actuators,
also run `sudo cultiva-cli compile` so the firmware matches.

### `/etc/cultiva/settings.toml`

Main configuration, written by `cultiva-cli configure`.

```toml
[network]
# true: official servers
# false: standalone (not implemented yet, ignored)
online = true

[physical_interface]
sensors   = ["DHT11", "SoilHygrometer", "Luminometer", "Co2"]
actuators = ["Irrigator", "Heater", "Lighting"]
inverted  = ["Irrigator"]     # actuators with inverted (active-low) logic

[board]
name = "arduino:avr:uno"      # FQBN
port = "/dev/ttyACM0"         # serial port
```

Accepted values:

- **sensors**: `DHT11`, `Thermometer`, `Hygrometer`, `SoilHygrometer`,
  `Luminometer`, `Co2`, `PH`
- **actuators** / **inverted**: `Irrigator`, `Heater`, `Lighting`, `UV`,
  `Shading`

> **Note:** list sensors in the same order the firmware reports them. The client
> reads the comma-separated values from the board in the order given in
> `sensors`.

### `/etc/cultiva/context.toml`

Free-form key/value information about the garden (plant species, growth stage,
location, etc.), sent to the supervision service with each evaluation. It is
normally set from the mobile app, but you can write it by hand:

```toml
plant = "Tomato"
stage = "Flowering"
location = "Indoor, south-facing window"
```

All values must be strings.

### `/var/lib/cultiva/ranges.toml` (generated)

Optimal ranges returned by the most recent supervision. The service writes this
file, and it is overwritten on each evaluation. Automatic actuator control uses
these ranges (see [Architecture](#detailed-architecture-and-inner-workings)).

```toml
[temperature]
min = 18.0
max = 27.0

[soil_humidity]
min = 40.0
max = 70.0

[air_humidity]
min = 50.0
max = 70.0

[luminosity]
min = 30.0
max = 80.0

[co2]
min = 400.0
max = 1000.0
```

### Environment variables

| Variable   | Default                           | Purpose                                                                                                              |
| ---------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `REST_URL` | `https://api.proyectocultiva.org` | Base URL for the REST API and the socket.io server                                                                   |
| `JWT`      | set by the systemd unit           | Path to a file containing the auth token. Set it to a plaintext file when running outside systemd during development |

---

## Available microcontroller support

The firmware lives in a separate repository:
**[cultiva-microcontroller](https://github.com/Vanadium-Milk/cultiva-microcontroller)**.

Currently supported boards:

| Board       | FQBN              |
| ----------- | ----------------- |
| Arduino Uno | `arduino:avr:uno` |

Each supported board has its own directory there, named after its FQBN
(`vendor/architecture/board`, e.g. `arduino/avr/uno/`). Each directory contains
the sketch and a `dependencies.txt` listing the Arduino libraries it needs. If
the configured board has no matching directory, `cultiva-cli compile` reports
that the board is unsupported.

Sensors and actuators the client supports:

| Sensors                                                                               | Actuators              |
| ------------------------------------------------------------------------------------- | ---------------------- |
| DHT11 (temperature + air humidity)                                                    | Irrigator              |
| Soil hygrometer (generic resistance-based probe, analog)                              | Heater                 |
| Luminometer (generic resistance-based light sensor, e.g. a photoresistor/LDR, analog) | Artificial lighting    |
| CO₂ / air quality (Sensirion SCD30, I²C)                                              | Artificial UV lighting |
| pH _(selectable, readings not yet parsed)_                                            | Controlled shading     |
| Standalone thermometer / hygrometer _(selectable, readings not yet parsed)_           |                        |

### Help wanted: porting to more boards

Your board isn't supported? Contributions are very welcome. Adding a board means
adding a sketch to
[cultiva-microcontroller](https://github.com/Vanadium-Milk/cultiva-microcontroller)
under the board's FQBN path, implementing the
[serial protocol](#serial-protocol) below. The boards listed under
[Planned features](#planned-features) come first, but ports for other boards,
such as ESP32, SAMD/MKR or RP2040, are welcome too. You can also open an issue
on this repository to request support for your hardware.

---

## Planned features

### Standalone mode (next up)

Standalone mode will let you run Cultiva without the official servers:

- **Local REST API:** the host device will expose REST endpoints of its own, so
  the mobile app and your own tools can connect to it directly.
- **Bring your own LLM:** supervision will run against an LLM provider of your
  choice, or a local LLM running on your own hardware, instead of the Cultiva
  supervision service.

The setup wizard already offers this option, but it has no effect yet (see
[Usage](#usage-with-the-cli)).

### Automatic data cleanup

Photos and readings currently pile up forever in `/var/lib/cultiva/`. A
configuration option is planned to wipe old photos and readings automatically
after a retention period you choose, so the host's storage doesn't fill up.

### More Arduino boards

Only the Arduino Uno is supported today. Firmware ports are planned for the most
common boards:

| Board               | FQBN                            |
| ------------------- | ------------------------------- |
| Arduino Mega 2560   | `arduino:avr:mega`              |
| Arduino Nano        | `arduino:avr:nano`              |
| Arduino Leonardo    | `arduino:avr:leonardo`          |
| Arduino Uno R4 WiFi | `arduino:renesas_uno:unor4wifi` |

Help with any of these is welcome. See
[Available microcontroller support](#available-microcontroller-support).

### Fine-tuned models for photo assessment (long term)

Photo assessments currently rely on a general-purpose generative LLM. In the
long run, the plan is to replace it with fine-tuned machine learning models
trained specifically to assess plant health from photos. Whether and when this
happens depends on the results of the project's ongoing research.

---

## Compiling

### Requirements

- Rust toolchain with **edition 2024** support (Rust 1.85 or newer)
- `pkg-config`, `libssl-dev`, `libudev-dev`, `clang`/`libclang` (needed by the
  camera and serial crates)

On Debian/Ubuntu:

```sh
sudo apt install build-essential pkg-config libssl-dev libudev-dev libclang-dev
```

### Native build

```sh
cargo build --release
```

This builds both workspace binaries:

| Cargo output                    | Installed as  | Role     |
| ------------------------------- | ------------- | -------- |
| `target/release/cultiva-client` | `cultiva`     | Service  |
| `target/release/cli`            | `cultiva-cli` | CLI tool |

### Cross-compiling for Raspberry Pi 5 (aarch64)

The workspace is set up for [`cross`](https://github.com/cross-rs/cross) with a
custom Docker image (`dockerfiles/raspberry_pi5.dockerfile`):

```sh
cargo install cross
cross build --target aarch64-unknown-linux-gnu --release
```

The binaries end up in `target/aarch64-unknown-linux-gnu/release/`.

### Building the .deb package

The package layout is in `cultiva_1.0.0_all/`. Copy the binaries in under their
installed names, set the architecture, and build:

```sh
mkdir -p cultiva_1.0.0_all/usr/bin
cp target/release/cultiva-client cultiva_1.0.0_all/usr/bin/cultiva
cp target/release/cli            cultiva_1.0.0_all/usr/bin/cultiva-cli
# Set "Architecture:" in cultiva_1.0.0_all/DEBIAN/control
# (amd64 / arm64) to match the binaries, then:
dpkg-deb --root-owner-group --build cultiva_1.0.0_all \
  cultiva_v1.0.0-beta_amd64.deb
```

### Running in development

The service reads its token from the file named by `JWT`, which systemd normally
provides. To run it outside systemd, put your token in a plaintext file:

```sh
sudo JWT=/path/to/token.txt REST_URL=http://localhost:3000 \
  ./target/debug/cultiva-client
```

Several tests touch real hardware (serial port, camera, board detection) or
system paths under `/etc/cultiva` and `/var/lib/cultiva`, so run them
selectively on a configured machine.

---

## Detailed architecture and inner workings

### Workspace layout

```text
cultiva-client/
├── src/                    # `cultiva` service binary
│   ├── main.rs             # entry point: locale, root check, start tasks
│   ├── service.rs          # task orchestration, socket.io handlers, ranges
│   └── service/
│       ├── serial.rs       # BoardControl: serial protocol, actuator state
│       ├── capture.rs      # webcam capture (nokhwa) and image storage
│       ├── socket_io.rs    # socket.io helpers: auth, responses, keep-alive
│       └── supervision.rs  # supervision request, assessment, ranges
├── cli/                    # `cultiva-cli` binary
│   └── src/
│       ├── main.rs         # argument parsing
│       ├── setup.rs        # setup wizard, login, firmware build
│       └── setup/
│           ├── arduino_cli.rs   # arduino-cli install, board detection, upload
│           └── save_settings.rs # writes settings.toml
├── common/                 # library shared by both binaries
│   └── src/
│       ├── settings.rs     # Settings model, enums, firmware bitflags
│       ├── db_client.rs    # SQLite readings storage
│       ├── rest_client.rs  # REST calls (register, login, supervision)
│       ├── credentials.rs  # JWT storage via systemd-creds
│       ├── context.rs      # garden context (context.toml)
│       ├── state_handling.rs # ActivationState model
│       └── locales.rs      # system locale detection
├── locales/                # en.yml, es.yml translations (rust-i18n)
├── dockerfiles/            # cross-compilation image for Raspberry Pi 5
└── cultiva_1.0.0_all/      # Debian package skeleton (control, systemd unit)
```

### Files on the host

| Path                                        | Content                                                  |
| ------------------------------------------- | -------------------------------------------------------- |
| `/etc/cultiva/settings.toml`                | Main configuration                                       |
| `/etc/cultiva/context.toml`                 | Garden context                                           |
| `/etc/cultiva/jwt.cred`                     | Auth token, encrypted with `systemd-creds`               |
| `/var/lib/cultiva/readings.db3`             | SQLite database of sensor readings                       |
| `/var/lib/cultiva/captures/<unix-ts>.jpg`   | Webcam photos (864×486 JPEG)                             |
| `/var/lib/cultiva/assessment.json`          | Latest health assessment (`health`, `message`, `advice`) |
| `/var/lib/cultiva/ranges.toml`              | Latest optimal variable ranges                           |
| `/var/lib/cultiva/cultiva-microcontroller/` | Firmware sources cloned by `compile`                     |

### Service lifecycle

When `cultiva` starts, it loads `settings.toml` and opens the serial port at
**9600 baud**. If the port can't be opened, the service keeps running with
microcontroller features disabled. It then runs these tasks concurrently:

| Task                 | Schedule                                     | Description                                                                  |
| -------------------- | -------------------------------------------- | ---------------------------------------------------------------------------- |
| **Sensor polling**   | Every 30 min (retries every 10 s on failure) | Requests readings, applies range-based control, stores the reading in SQLite |
| **Supervision**      | Daily at 12:00 local time (cron)             | Sends data to the supervision service and applies the returned commands      |
| **Camera capture**   | Every 3 h (retries every 1 min on failure)   | Saves a frame from the first camera                                          |
| **socket.io client** | Persistent, reconnects automatically         | Handles remote requests; pings the server every 3 min                        |

A single `BoardControl` shared behind an `Arc<Mutex<…>>` owns the serial port,
the current actuator state and the per-actuator auto mode flags.

### Serial protocol

Communication with the microcontroller uses single ASCII characters:

- **Read sensors.** The client sends `0`. The board replies with comma-separated
  values, each followed by a comma (e.g. `24.0,61.0,512,300,`). The DHT11
  reports two values (temperature, air humidity). The client checks that the
  number of values matches the configured sensors.
- **Set actuators.** The client computes `1 + bitmask` of active actuators and
  sends it as one uppercase base-33 digit (`1`–`9`, `A`–`W`). The board echoes
  the same character back as confirmation; a missing or different echo is logged
  as a warning.

Bit values (used for actuator commands and for the compile-time flags):

| Bit | Sensor (`-DSENSORS`) | Actuator (`-DACTUATORS`, `-DINVERT`) |
| --- | -------------------- | ------------------------------------ |
| 16  | DHT11                | Irrigator                            |
| 8   | Soil hygrometer      | Heater                               |
| 4   | Luminometer          | Lighting                             |
| 2   | CO₂                  | UV                                   |
| 1   | pH                   | Shading                              |

These flags are passed to `arduino-cli compile` as `build.extra_flags`, so one
sketch per board covers every hardware combination.

### Control modes

Each configured actuator has an **activation state** (on/off) and an **auto
mode** flag (enabled by default). Actuators that aren't configured stay `None`
and are ignored by every command.

- **Range-based control.** After each sensor reading, actuators in auto mode are
  adjusted against `ranges.toml`. The heater follows temperature, the irrigator
  follows soil humidity and lighting follows luminosity. An actuator turns on
  below `min`, off above `max`, and is left as-is inside the range.
- **Supervision.** Once a day, the client sends the last 20 readings, the garden
  context, the current activation state and a base64 photo to
  `POST /supervision`. The response carries an activation command (applied
  immediately), a health status, a message, advice (saved to `assessment.json`)
  and new ranges (saved to `ranges.toml`).
- **Remote commands.** The mobile app can set activation states or toggle auto
  mode per actuator through socket.io.

### socket.io interface

The client connects to `REST_URL` and authenticates by emitting `authenticate`
with `Bearer <token>` when the server asks. It listens for these events:

| Event               | Arguments                       | Action                                                                     |
| ------------------- | ------------------------------- | -------------------------------------------------------------------------- |
| `query`             | `id`, `amount`                  | Returns the last `amount` readings                                         |
| `command`           | `id`, `mode`, `ActivationState` | `mode = "auto"` sets auto modes; otherwise sets activation                 |
| `activation`        | `id`, `mode`                    | Returns the current auto modes or activation state                         |
| `capture`           | `id`                            | Takes a photo and returns its bytes (falls back to the latest saved photo) |
| `context`           | `id`, string flag or object     | A string reads the context; an object replaces it                          |
| `assessment`        | `id`                            | Returns the latest assessment                                              |
| `success` / `error` | message                         | Logged                                                                     |

Every reply is emitted as a `response` event with the shape
`{ "id": …, "data": …, "success": bool }`.

The initial connection makes up to 4 attempts, waiting 5, 10, 15 and 20 s after
each failure, which covers the service starting before the network is ready.
(The log message reads "retry N out of 5", but only 4 attempts are made.) If it
still fails, online features are disabled until the next service restart.

### Credentials

During setup, the login token is encrypted with
`systemd-creds encrypt --name CULTIVAJWT` into `/etc/cultiva/jwt.cred`. The
systemd unit decrypts it at start (`LoadCredentialEncrypted`) and exposes its
path via the `JWT` environment variable, so the token is never stored in
plaintext on disk.

---

## Contributing

Contributions of any size are welcome: bug reports, translations, board ports
and code.

- **Issues first.** For bugs, include your board, OS/architecture and the
  relevant output of `journalctl -u cultiva.service`. For larger features, open
  an issue to discuss the approach before writing code.
- **Branches and PRs.** Fork the repository, create a branch from `main` with a
  descriptive name, and open a pull request. Keep each PR focused on one change.
- **Code style.** Run `cargo fmt` and `cargo clippy --workspace` before
  submitting, and make sure `cargo build --workspace` succeeds.
- **Translations.** All user-facing text goes through `rust-i18n`. Add new
  strings to both `locales/en.yml` and `locales/es.yml` rather than hard-coding
  them. New languages are welcome: add a file under `locales/` and list it in
  `available-locales` in every crate's `Cargo.toml`.
- **Commit messages.** Follow the existing style: a short title, then a list of
  changes, one per line, each starting with `-`.
- **Hardware support.** Firmware and new board ports go to
  [cultiva-microcontroller](https://github.com/Vanadium-Milk/cultiva-microcontroller).
  If a port changes the serial protocol, open a matching PR here.
- **Testing.** Many tests need real hardware or root access. In your PR, say
  which tests you ran and on what hardware.

## License

This project is licensed under the GNU General Public License v3.0. See
[LICENSE](LICENSE).

## Credits

The Arduino Uno firmware is built with these open-source Arduino libraries.
`cultiva-cli compile` installs them automatically through `arduino-cli`. Thanks
to their authors and maintainers:

| Library                                                                | Author              | Used for                                                     | License      |
| ---------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------ | ------------ |
| [DHT sensor library](https://github.com/adafruit/DHT-sensor-library)   | Adafruit Industries | Reading the DHT11 temperature and humidity sensor            | MIT          |
| [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor) | Adafruit Industries | Sensor abstraction layer required by the DHT library         | Apache 2.0   |
| [Sensirion I2C SCD30](https://github.com/Sensirion/arduino-i2c-scd30)  | Sensirion AG        | Reading the SCD30 CO₂ sensor                                 | BSD 3-Clause |
| [Sensirion Core](https://github.com/Sensirion/arduino-core)            | Sensirion AG        | Shared I²C communication layer required by the SCD30 library | BSD 3-Clause |

The firmware also relies on the
[Arduino core](https://github.com/arduino/ArduinoCore-avr) and its bundled
`Wire` library (LGPL 2.1) by the Arduino team.
