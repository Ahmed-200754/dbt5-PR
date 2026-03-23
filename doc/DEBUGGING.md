# Debugging dbt5 with GDB inside Docker

This guide explains how to use the debug Compose override to attach GDB
to a running dbt5 process inside a Docker container.

## Prerequisites

- Docker and Docker Compose v2 installed
- GDB installed on your host machine

## Step 1 — Start in debug mode

Use the debug override file alongside the base compose.yaml:

```bash
# Give yourself 30 seconds to attach GDB before the driver starts
DEBUG_SLEEP=30 docker compose -f compose.yaml -f docker-compose.debug.yml up
```

## Step 2 — Find the container and process

In a second terminal:

```bash
# Get the container ID of the driver
docker ps | grep dbt5-driver

# Find the PID of the dbt5 driver process inside the container
docker exec <container-id> pgrep -l dbt5
```

## Step 3 — Attach GDB

```bash
# Attach GDB to the running process
docker exec -it <container-id> gdb -p <pid>

# In GDB: set a breakpoint and continue
(gdb) break BrokerageHouseMain
(gdb) continue
```

## Build type

The debug override sets CMAKE_BUILD_TYPE=Debug, which compiles dbt5 with
-g -O0 flags, producing full debug symbols and disabling optimizations.
This makes stack traces and variable inspection accurate.

## Returning to normal mode

Simply use compose.yaml without the debug override:

```bash
docker compose -f compose.yaml up
```