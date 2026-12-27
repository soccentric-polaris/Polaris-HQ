# Polaris-HQ

## Overview

Polaris-HQ is the fleet-management control plane for Polaris devices. It has a Python API, a Python agent gateway and a TypeScript web application, backed by PostgreSQL with Docker Compose infrastructure.

## How it fits

![How Polaris-HQ fits in](docs/diagrams/system.drawio.svg)

It is intended for remote device management. No matching client of its agent protocol was confirmed in the other repositories, so it is unconnected in the diagram.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
