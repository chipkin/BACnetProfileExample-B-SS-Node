# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 52 tests selected, was 43. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 35 PASS, 17 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.3.0] - 2026-12-09

### Added

- **DeviceCommunicationControl (DM-DCC-B), an extra B-SS does not require.**
  `main.ts` section 4 checks the optional password (empty = none required;
  the lengths, then every byte, as B-ASC-Node's `PasswordAccepted`) and
  accepts enable and disable-initiation; the service is enabled and the
  callback registered. The README, PICS and VeriBACnet project files mark it
  "not required by B-SS".
- **`--dcc-password <string>`** sets that password at start-up (default empty:
  no password required). `--help` lists it, and the start-up says when a
  password is set.
- **`tests/dcc_test.py`** (copied from the C++ edition): a wrong or missing
  password is refused with `password-failure`, the deprecated `disable` with
  `service-request-denied`; disable-initiation and enable with the right
  password are accepted and the sensor keeps answering. Run by
  `run_wire_tests.py`; `configuration_test.py` now expects `--dcc-password` in
  `--help`.

### Changed

- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- **Links to the stack documentation on bacnetstack.com:** the profile and BIBB
  pages, the Node.js package, building the examples and presets, the
  new-device checklist, serving property values, the property callbacks, the
  Network Port and the `BACnetStack_Tick()` lifecycle. The README's "What is
  BACnet?" now points to the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **README:** the intro and `main.ts` describe how this edition reaches the
  stack (its npm package, a native Node addon) on their own terms, not as a
  difference from the C++ edition. The Versions line names one stack version.
  The command that checked which addon was built is gone, and the options
  table says this port has no `--xml`.
- **Shorter comments in `main.ts`:** the property callback section explains the
  `errorCode` argument and the stack's fallback in a few lines and links the
  tutorial; the section headers say what each section does; the run loop is
  explained without comparing it to the C++ one. History notes are gone.
- **Plain words instead of undefined terms** ("Simulation", "BACnet Surface",
  "Failure Mode", "Peer", "Profile Function"); the README defines the Wire Tests.
- **TUTORIAL.md** lists what the Network Port and `Reliability` need you to
  serve.
- **`tests/discovery_test.py`** describes its three named Network Port reads
  instead of citing issue numbers, in its comments and check messages.
- **TODO.md** no longer has a section about an internal test tool, and names a
  stack issue without a link the reader cannot open. AGENTS.md no longer names
  an old version and branch of the C++ edition.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`).
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- `GetPropertyUnsignedInteger` no longer has a branch for the Network Port's
  `APDU_Length`: the stack answers it for a BACnet/IP port and never asks.
- `ReturnCharacterString` cuts a too-long string to `maxElementCount - 1`
  bytes: the stack refuses a string that fills its whole buffer.
- `main.ts` and TUTORIAL.md said a missed `Object_Name` reads back as
  `"undefined"` and a missed `Present_Value` as `value-not-initialized`; with
  this stack they read back as `"Object <type>,<instance>"` and
  `read-access-denied`.
- README: the stack addon is built in the submodule's
  `adapters/node/addon/build/Release/`, not `projects/npm/build/Release/`.
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.2.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

### Changed

- **Updated to CAS BACnet Stack 6.x `1e7dffe2b`.** The README and PICS name the
  new version. In this stack a router's BACnet/IP port no longer acts on its own
  broadcast looped back by the host (cas-bacnet-stack#4604); this sensor is not a
  router, and still hears its own start-up I-Am, which is harmless.
- **A BACnet client on the same computer still hears the device's I-Am and
  I-Have** (`common/CASExampleHelper.ts`). This stack version leaves the address of a
  broadcast it chooses itself, such as the I-Am that answers a Who-Is, to the
  application, and the example sends it to the local subnet broadcast address.
  That reaches only the device's own UDP port, so the example also sends the same
  frame as a unicast to the last client that wrote to it from another UDP port.
- **README:** the profile example table is the same in every example. The five
  blocked examples (B-ACC, B-AACC, B-AS, B-ACCR, B-DAP) name the stack issue they
  wait on, and B-LSC is no longer marked in progress.

## [1.2.0] - 2026-10-27

Built on CAS BACnet Stack 6.x (`69b6249f`, npm package 6.1.2).

### Added

- **`--deviceName <text>`** sets the Device's Object_Name at start-up, like
  `--deviceID` sets its instance (ASHRAE 135-2024 cl. 12.1.1.3, 12.1.1.4).
  Object_Name must be unique on the internetwork, so two units could not share
  the compile-time name. The default is unchanged (`Chipkin Example B-SS`). A name
  must be 1..255 bytes with no control characters, otherwise the example warns and
  keeps the default. The name is not writable over the network. Documented in the
  README, PICS and TUTORIAL.
- **Wire Test** `tests/configuration_test.py` checks `--deviceID` and `--deviceName`
  over Who-Is, ReadProperty and Who-Has, and that `--help` lists exactly the
  options the example reads.

### Changed

- **Updated to CAS BACnet Stack 6.x `69b6249f`.** No change to `main.ts`.
- **Wire Tests default to this example's own port, 47823.** Runs that pass `--port`
  are unchanged.
- **PICS** now cites the CAS BACnet Stack's property profiles for the
  objects-and-properties tables.

### Fixed

- **PICS: Database_Revision is 5**, not 0. The stack adds one per object created at
  start-up (cl. 12.11): the Device and its four objects.

### Compatibility

- **The addon is built to `submodules/cas-bacnet-stack/projects/npm/build/Release/`**
  (the stack moved its `binding.gyp`). The build commands are unchanged.
- Requires Node.js 24.21 or a later 24.x, and a C++17 toolchain for node-gyp
  (Visual Studio 2022 or 2026 Build Tools on Windows).

## [1.1.0] - 2026-10-16

Built on CAS BACnet Stack 6.x (`64b2cfac`, 6.0.23, npm package 6.1.2). This is the
first tagged release; it includes everything from the earlier 1.0.x development
builds.

The sensor performs the B-SS Profile Function (ANSI/ASHRAE 135-2024 Annex L.4.5,
"Ability to provide values for any of its BACnet objects upon request") with live
readings and a failure mode. The BACnet surface is DS-RP-B, DM-DDB-B and DM-DOB-B
over five objects, matching the C++ example 1.3.0.

### Added

- **First Node.js B-SS (Smart Sensor) example** for the CAS BACnet Stack, ported
  from the C++ example. It has a Device (instance 389001), Analog Input 1, Binary
  Input 1, Multi-State Input 1 and Network Port 1; ReadProperty, Who-Is / I-Am and
  Who-Has / I-Have; an unsolicited I-Am at start-up; options `--help`, `--version`,
  `--deviceID` and `--port`; and interactive keys. The device is read-only:
  WriteProperty is rejected.
- **Sensor simulation.** Once a second Analog Input 1 moves 0.5 C between 18.0 and
  26.0, Binary Input 1 toggles every 3 s and Multi-State Input 1 steps 1, 2, 3
  every 4 s. The up/down keys nudge Analog Input 1.
- **Analog Input 1 `Reliability`** reads `no-fault-detected`, or `open-loop` while
  a simulated sensor wire is broken, and the FAULT bit of `Status_Flags` follows
  (cl. 12.2.7, 12.2.9). The TUTORIAL explains how to report a sensor fault from
  real hardware.
- **Wire Tests** under `tests/` (discovery, sensing, failure modes), run against
  `node dist/main.js`.
- **npm workspace build.** `npm install` compiles the stack's production addon from
  the submodule and `npm run build` compiles the TypeScript to `dist/`;
  `npm start` runs it.
- README, TUTORIAL and PICS (`docs/PICS.md`).

### Changed

- **Protocol_Revision 30** and **segmentation supported** (`segmented-both`,
  `Max_Segments_Accepted` 16, `APDU_Segment_Timeout` 5000 ms), from the stack.
- **The Device is named "Chipkin Example B-SS"** (was "Rainbow") so examples on
  the same network can be told apart.
- **Releases are source only.** The stack addon (`*.node`) is never published.
- `common/` 3.0.0 (see `common/CHANGELOG.md`): console RX/TX lines, broadcast
  handling, the version banner, and CLI parsing that warns instead of exiting.

### Fixed

- **`Application_Software_Version` and `Firmware_Revision` were stale.** The first
  now follows the example's version, the second is built from the running stack's
  version.

### Compatibility

- **Node.js 24.21 or later 24.x is required** (was 18.20.8 or later), following the
  stack package. `tsx` is no longer used; run the compiled output.
