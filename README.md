# phosphor-hwmon

Exposes generic hwmon entries as DBus objects. More information can be found at
[Sensor Architecture](https://github.com/openbmc/docs/blob/master/architecture/sensor-architecture.md)

## To Build

To build this package, do the following steps:

1. meson setup build
2. ninja -C build

To clean the repository run `rm -rf build`.

## D-Bus bus names

To enable the use of Linux features like cgroups prioritization and udev/systemd
control, one instance of phosphor-hwmon is intended to be run per hwmon sysfs
class instance.

This requires an algorithm for selecting a stable, well-known D-Bus busname.

The algorithm is `<PREFIX>-<ID>.Hwmon<N>` where PREFIX is a meson configurable
prefix (`BUSNAME_PREFIX=xyz.openbmc_project` by default), ID is either a
`std::hash` of the `/sys/devices` path backing the hwmon class instance or
provided suffix value from the command line, and N is the implemented

## Configuration File Path Selection

The `start_hwmon.sh` script determines which path to use when looking up hwmon
configuration files. This path selection is controlled by three mutually
exclusive meson build options.

### Flow

1. **udev triggers start_hwmon.sh** with device information:
   - `DEVPATH` (via `%p`) - e.g., `/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
   - `OF_FULLNAME` (via `%E{OF_FULLNAME}`) - e.g., `/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68`

2. **start_hwmon.sh selects a path** based on the meson build options (see below)

3. **Path escaping for config file and systemd service:**
   - Colons replaced with double-dash: `:` → `--` (for bitbake compatibility)
   - This colon-escaped path is used for the config file lookup
   - Then systemd-escape is applied ONLY for the systemd service unit name

4. **The configuration file must exist:**
   - Path: `/etc/default/obmc/hwmon/<path-with-colons-replaced>.conf`
   - The service has `ConditionFileNotEmpty=/etc/default/obmc/hwmon/%I.conf`
   - If the config file doesn't exist or is empty, the service won't start

5. **The systemd service is started** as a template instance:
   - The colon-escaped path is then systemd-escaped for the service name
   - Service: `xyz.openbmc_project.Hwmon@<systemd-escaped-path>.service`
   - The `%I` template parameter in the service file expands back to the colon-escaped path

**Example flow (default behavior with OF_FULLNAME):**
- udev `OF_FULLNAME`: `/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68`
- Selected path: `/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68`
- After colon replacement: `/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68` (no colons in this example)
- **Required config:** `/etc/default/obmc/hwmon/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68.conf`
- After systemd-escape (for service name only): `ahb-apb\x401e780000-bus\x401e78a000-i2c\x40200-power\x2dsupply\x4068`
- Service started: `xyz.openbmc_project.Hwmon@ahb-apb\x401e780000-bus\x401e78a000-i2c\x40200-power\x2dsupply\x4068.service`

**Example flow (default behavior with DEVPATH, no OF_FULLNAME):**
- udev `DEVPATH`: `/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- Selected path: `/sys/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- After colon replacement: `/sys/devices/platform/ahb/1e780000.apb/1e780000.apb--bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- **Required config:** `/etc/default/obmc/hwmon/devices/platform/ahb/1e780000.apb/1e780000.apb--bus@1e78a000/1e78a200.i2c/i2c-3/3-0068.conf`
- After systemd-escape (for service name only): `sys-devices-platform-ahb-1e780000.apb-1e780000.apb--bus\x401e78a000-1e78a200.i2c-i2c\x2d3-3\x2d0068`
- Service started: `xyz.openbmc_project.Hwmon@sys-devices-platform-ahb-1e780000.apb-1e780000.apb--bus\x401e78a000-1e78a200.i2c-i2c\x2d3-3\x2d0068.service`

### Default Behavior (No Meson Options)

By default, with no meson options set:

1. If the `OF_FULLNAME` environment variable exists, it is used
2. Otherwise, the full `/sys/devices` path (from `%p`) is used

### Meson Build Options

Three mutually exclusive options control the path selection behavior:

#### `use-bus-device`

Forces use of bus device identifiers instead of full device paths or OF paths.

**Behavior:**
- Extracts the bus device ID from `/sys/devices` path
- Format: `<bustype>,<device>` (e.g., `i2c,3-0068`)
- Currently supports I2C devices; other bus types fall back to full devpath

**Example:**
- udev `DEVPATH`: `/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- Extracted bus device: `i2c,3-0068`
- After colon replacement: `i2c,3-0068` (no colons to replace)
- **Required config:** `/etc/default/obmc/hwmon/i2c,3-0068.conf`
- After systemd-escape (for service name): `i2c\x2c3\x2d0068` (comma→`\x2c`, hyphen→`\x2d`)
- Service started: `xyz.openbmc_project.Hwmon@i2c\x2c3\x2d0068.service`

#### `always-use-devpath`

Forces use of `/sys/devices` paths for all devices, ignoring OF paths.

**Behavior:**
- Always uses full `/sys/devices` path
- Ignores `OF_FULLNAME` even when present

**Example:**
- udev `OF_FULLNAME`: `/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68` (ignored)
- udev `DEVPATH`: `/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- Selected path: `/sys/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- After colon replacement: `/sys/devices/platform/ahb/1e780000.apb/1e780000.apb--bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- **Required config:** `/etc/default/obmc/hwmon/devices/platform/ahb/1e780000.apb/1e780000.apb--bus@1e78a000/1e78a200.i2c/i2c-3/3-0068.conf`
- After systemd-escape (for service name): `sys-devices-platform-ahb-1e780000.apb-1e780000.apb--bus\x401e78a000-1e78a200.i2c-i2c\x2d3-3\x2d0068`
- Service started: `xyz.openbmc_project.Hwmon@sys-devices-platform-ahb-1e780000.apb-1e780000.apb--bus\x401e78a000-1e78a200.i2c-i2c\x2d3-3\x2d0068.service`

#### `override-with-devpath`

Selectively uses `/sys/devices` paths for specific device names, while using OF
paths for others.

**Behavior:**
- Uses `OF_FULLNAME` by default when present
- For devices in the override list, uses `/sys/devices` path instead
- Device name is extracted from the last component of the OF path

**Example with override list:** `['power-supply@68']`
- udev `OF_FULLNAME`: `/ahb/apb@1e780000/bus@1e78a000/i2c@200/power-supply@68`
- Device name: `power-supply@68` (matches override list)
- udev `DEVPATH`: `/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- Selected path: `/sys/devices/platform/ahb/1e780000.apb/1e780000.apb:bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- After colon replacement: `/sys/devices/platform/ahb/1e780000.apb/1e780000.apb--bus@1e78a000/1e78a200.i2c/i2c-3/3-0068`
- **Required config:** `/etc/default/obmc/hwmon/devices/platform/ahb/1e780000.apb/1e780000.apb--bus@1e78a000/1e78a200.i2c/i2c-3/3-0068.conf`
- (service name same as `always-use-devpath` example above)