# freeDiameter

freeDiameter is an implementation of the Diameter protocol.

Diameter is a protocol designed to carry Authentication, Authorization and
Accounting (AAA) payloads. It is an evolution of the RADIUS protocol.

Diameter is an extensible protocol. RFC 6733 specifies the Diameter base
protocol, superseding RFC 3588. Other documents define support for specific
applications, such as Network Access Servers (RFC 4005) and EAP (RFC 4072).

## Components

- **libfdproto** provides functions for manipulating Diameter messages and
  dictionaries. Other projects can reuse it to parse or manipulate Diameter
  messages.
- **libfdcore** contains the core framework. It establishes connections with
  other Diameter peers, performs base protocol tasks such as watchdogs and basic
  routing, and loads extensions.
- **freeDiameterd** parses the command line and initializes the framework for
  Diameter servers and agents. Diameter clients can instead link libfdcore
  directly with a Diameter-aware client application.
- **Extensions** augment the framework with Diameter server applications,
  advanced routing, peer management and other features.

## Build and test

Install the prerequisites listed in [INSTALL](INSTALL), then build and run the
local tests from a separate directory:

```sh
git clone https://github.com/freeDiameter/freeDiameter.git
cd freeDiameter
mkdir test.quickstart
cd test.quickstart
cmake .. -DBUILD_MULTI_PEER_TESTS=ON -DBUILD_TEST_APP=ON
cmake --build .
ctest --output-on-failure
```

The multi-peer test harness requires Python 3.6 or newer. This build does not
create a deployment configuration; see the
[getting-started guide](doc/getting-started.md) before running the daemon.

## Documentation and contributions

Start with the [documentation index](doc/README.md). See [INSTALL](INSTALL) for
build instructions, and [contrib/README](contrib/README) for the status of
contributed material. Contributions are welcome; see
[CONTRIBUTING.md](CONTRIBUTING.md).

## History and license

freeDiameter was previously known as the "waaad" project (WIDE AAA Daemon).
It is not related to the "freediameter" project from Sun on SourceForge.

Author: Sebastien Decugis.

See [LICENSE](LICENSE) for legal information on this software.
