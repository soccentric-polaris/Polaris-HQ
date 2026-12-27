# Getting started with Polaris-HQ

## Prerequisites

Docker, python3 and Node.js (`make doctor` checks them).

## Build

```bash
make doctor
make build   # Docker images
```

## Run

```bash
make install
make run     # database, migrations, API, gateway and web
make seed EMAIL=you@example.com
make stop
```

## Test

```bash
make test
make lint
```

## Troubleshooting

- Use `make logs` to inspect background services.
