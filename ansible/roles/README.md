# Available roles

## EPICS Modules

### m_areadetector
The AreaDetector image processing framework
(modules Core, SimDetector and PVADriver).

### m_base
EPICS Base C++ and PVXS.

### m_busy
The Busy record (a dependency of AreaDetector).

### m_opcua
OPC UA Device Support and the open62541 low-level driver.

### m_reccaster
The reccaster module of [RecSync](https://github.com/ChannelFinder/recsync):
linked into an IOC, it uploads the IOC's records (with their info tags and
some environment variables) to a recceiver (`recceiver` role), which feeds
them into ChannelFinder. The EPICS module is the `client/` directory of the
recsync release (see `subdir` below); the demo IOC is not built.

### m_p4p
Python wrapper for PVAccess (PVXS-based) and PVA Gateway.

### m_pvaPy
Python wrapper for PVAccess (based on the classical PVA stack).

### m_seq
State Notation language compiler and Sequencer.

### m_stream
StreamDevice Device Support.

## Phoebus and Services

### phoebus
Control System Studio / Phoebus.

### phoebus_alarm
Phoebus alarm server as a systemd service.
It is built by the `phoebus` role, which is therefore always run
with this role; Kafka comes from the `kafka` role (a dependency).
The alarm configuration name (`alarm_config_name`, default `Accelerator`)
and Kafka address (`alarm_kafka_server`) are role defaults; the `phoebus`
role uses the same variable names for the client preferences, so setting
them once in a setup file configures client and server consistently.

### phoebus_alarm_logger
Phoebus alarm logger as a systemd service: stores the alarm system's
messages in Elasticsearch (`elasticsearch` role, a dependency) and serves
them to the Phoebus "Alarm Log" table through its REST API
(`alarm_logger_url`, default `http://localhost:9000`, shared with the
`phoebus` role's client preferences like the alarm server's settings).
Built by the `phoebus` role and pulls in `phoebus_alarm` (alarm server, Kafka).

### phoebus_olog
Olog electronic logbook service (REST API) as a systemd service:
built with Maven (`maven` role) from its release tar, log entries
stored in Elasticsearch (`elasticsearch` role), attachments in MongoDB
(`mongodb` role), both dependencies.
Plain HTTP at `olog_url` (default `http://localhost:4180/Olog`, shared with
the `phoebus` role's client preferences like the alarm system's settings),
HTTPS with Olog's self-signed certificate on port 4181. Built-in accounts `user`/`userPass` and
`admin`/`adminPass`. When enabled, the `phoebus` role configures the Phoebus
logbook to use Olog (default logbook `operations`).
Follows `phoebus_services_phoebus_olog` of
[ansible-phoebus](https://github.com/ControlSystemStudio/ansible-phoebus).

### phoebus_olog_webclient
Olog web client, built from its release tar with Node.js (installed by the role) and served as a
systemd service at `olog_webclient_url` (default `http://localhost:3000`,
shared with the `phoebus_olog` and `phoebus` roles; linked on the
Training-VM homepage).
Pulls in `phoebus_olog`. Follows `phoebus_services_phoebus_olog_webclient`
of [ansible-phoebus](https://github.com/ControlSystemStudio/ansible-phoebus),
but builds once at install time instead of at every service start.

### phoebus_save_restore
Phoebus save-and-restore service as a systemd service: stores
configurations and snapshots in Elasticsearch (`elasticsearch` role, a
dependency) and serves the Phoebus "Save & Restore" application through its
REST API (`save_restore_url`, default `http://localhost:8081/save-restore`,
shared with the `phoebus` role's client preferences like the alarm
settings). Built by the `phoebus` role.
Takes snapshots and restores through CA/PVA with the EPICS defaults; other
EPICS settings go into `save_restore_epics_env` (`EPICS_*` environment
variables), as the service does not read the client's `preferences.ini`.
Reading needs no login; creating and changing needs one of the built-in demo
users (`user`/`userPass`, `admin`/`adminPass`).

### channelfinder
[ChannelFinder](https://github.com/ChannelFinder/ChannelFinderService)
directory service as a systemd service, built from its source release with
Maven (`maven` role), storing its directory in Elasticsearch
(`elasticsearch` role, a dependency).
REST API and admin web page on `channelfinder_url` (default
`http://localhost:8080/ChannelFinder`, shared with the `phoebus` role's
client preferences), HTTPS on port 8443; demo accounts `admin`/`adminPass`
and `user`/`userPass`. When the `archiver_appliance` role is enabled,
channels with an `archive` property are added to the archiver.
The service also runs an EPICS PVA RPC server (`cfService:query`).

### recceiver
[RecSync](https://github.com/ChannelFinder/recsync) recceiver (the
Python/Twisted server of the same recsync release as `m_reccaster`) as a
systemd service, in a virtualenv under `/opt/epics-tools/services/recceiver`.
It announces itself to the IOCs on the VM (`recceiver_addrlist`, default
`127.255.255.255:5049`, the loopback broadcast address), collects the
records of the IOCs built with reccaster and pushes them, with properties
like `iocName`, `recordType`, `pvStatus` and the `archive` info tag, into
ChannelFinder (`channelfinder` role, a dependency).

### archiver_appliance
Minimal install of the EPICS Archiver Appliance.

## Other Clients

### oac_tree
High-level sequencer for automation, operation and control.

## Bluesky Modules

### bluesky
Containerized training setup of Bluesky.

## System Level Roles

### catrust
Enterprise CA certificate install
(needed behind deep packet inspection firewalls).

## Internal Modules
Low-level stuff and dependencies of the above.

### m_asyn
The ASYN Driver framework.

### m_autosave
The AutoSaveRestore (EPICS Process Database persistence) module.

### m_calc
The CALC (array and string calculation) module.

### m_iocstats
The iocStats (IOC health and resource monitoring) module.

### m_sscan
The SSCAN (multi-dimensional scan record) module.

### kafka
Apache Kafka message broker (single node, KRaft mode, localhost only)
as a systemd service - the transport of the Phoebus alarm system.

### elasticsearch
Elasticsearch (single node, localhost only, security disabled)
as a systemd service - the storage of the Phoebus alarm logger and
save-and-restore service.
Follows `phoebus_services_elasticsearch` of
[ansible-phoebus](https://github.com/ControlSystemStudio/ansible-phoebus):
everything under `/opt/epics-tools/services/elasticsearch` (`release/`
with its `config/`, `data/`, `logs/`, `run/`), owned by the service account.
Also the storage of Olog's log entries.

### mongodb
MongoDB (single node, localhost only, no authentication)
as a systemd service - the attachment storage of Olog.
Installed from MongoDB's generic release archive (Ubuntu builds on the
Debian family, RHEL builds on the Red Hat family), everything under
`/opt/epics-tools/services/mongodb`.

### docker
Installation of Docker or Podman to run containers.

### initial_setup
One-off role called at the first run in a freshly provisioned VM.

### java
Java SDK needed for Phoebus and Services.

### maven
Apache Maven to build Phoebus and the ChannelFinder service.

# Writing architecture-independent roles

The playbook supports both `x86_64` and `aarch64` (ARM64) targets.
Never hard-code an architecture name in a role.
`playbook.yml` loads `vars/arch/{{ ansible_facts['architecture'] }}.yml`
(falling back to `vars/arch/default.yml`, which makes the run fail fast on an
unsupported architecture) and thereby provides:

- `arch.epics_host_arch`: `EPICS_HOST_ARCH` / the `linux-<arch>` subdirectory
  EPICS builds into, e.g. `linux-x86_64`, `linux-aarch64`.
- `arch.deb`: dpkg architecture name for apt sources lines (`amd64`, `arm64`).
- `arch.rpm`: rpm architecture name for dnf repository paths (`x86_64`, `aarch64`).
- `arch.multiarch_tuple`: Debian multiarch library directory under `/usr/lib`
  (`x86_64-linux-gnu`, `aarch64-linux-gnu`).
- `arch.java`: architecture token used by the Adoptium/Temurin release assets
  (`x64`, `aarch64`).
- `arch.elasticsearch`: architecture token used by the Elasticsearch release
  archives (`x86_64`, `aarch64`).
- `arch.mongodb`: architecture token used by the MongoDB release archives
  (`x86_64`, `aarch64`).
- `arch.nodejs`: architecture token used by the Node.js release archives
  (`x64`, `arm64`).
- `is_x86_64` / `is_aarch64`: booleans, for gating a task that genuinely only
  applies to one architecture.

Adding another architecture means adding one `vars/arch/<name>.yml` file.

Some upstream artifacts are only published for x86_64. Where that happens the
task is gated on `is_x86_64` with a comment explaining the consequence — see
`m_opcua` (the UaExpert binary) and `oac_tree` (the Raven repo, which serves
only the cosmetic `adwaita-qt6`).

# Adding EPICS modules

m_base provides a task file to install one or more EPICS modules.

## Parameters

- `epics_modules_to_build`: A list of dictionaries, where each dictionary represents an EPICS module to be built.

### Module Configuration Dictionary

Each dictionary in `epics_modules_to_build` should have the following keys:

- `id`: Short name of the module (used for directory naming and internal references).
- `name`: Full name of the module (used in task descriptions).
- `version`: Version string of the module.
- `url`: URL to download the source tarball.
- `release_var`: The variable name to be used in `RELEASE.local` (e.g., `EPICS_BASE`, `ASYN`).
- `release_sortkey`: A two-digit string used to order fragments in `RELEASE.local`.
- `add_to_path`: (Optional) Boolean, if true, the module's `bin` directory will be added to the system `PATH`.
- `required_debs`: (Optional) List of Debian packages required for building.
- `required_rpms`: (Optional) List of RPM packages required for building.
- `enable_repos`: (Optional) List of repositories to enable when installing RPMs.
- `pre_hook`: (Optional) Name of task file to run before the build. Must be in `/tasks/` directory.
- `post_hook`: (Optional) Name of task file to run after the build. Must be in `/tasks/` directory.
- `args`: (Optional) Additional arguments to pass to `make`.
- `exclude`: (Optional) List of patterns to exclude when extracting the tarball.
- `subdir`: (Optional) Subdirectory of the unpacked source tree that is the
  module's EPICS top (where it is configured and built, and what `RELEASE.local`
  points to), e.g. `client` for recsync's reccaster module.

## Usage Example

In a high-level role `m_example`:

`vars/main.yml`:
```yaml
example_version: "1.0.0"
m_example_modules:
  - id: example
    name: "Example Module"
    version: "{{ example_version }}"
    url: "https://example.com/example-{{ example_version }}.tar.gz"
    release_var: "EXAMPLE"
    release_sortkey: "10"
    pre_hook: "{{ playbook_dir }}/roles/m_example/tasks/example_prep.yml"
```

`tasks/main.yml`:
```yaml
- name: Install Example Module
  include_tasks: {{ epics_build_module_task }}
  vars:
    epics_modules_to_build: "{{ m_example_modules }}"
```
