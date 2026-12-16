# Docker Redis with Sentinel

Run a Redis 3 master, replicas, and Sentinel monitors with Docker Compose to demonstrate high availability and master failover.

## Introduction

This project defines a Redis replication topology with a master, one or more replicas, and Redis Sentinel. Sentinel monitors the service named `mymaster` and can promote a replica when it determines that the master is unavailable.

This is a Sentinel-managed master/replica setup, not a sharded Redis Cluster. Compose defines the services in [`docker-compose.yml`](docker-compose.yml), while the custom Sentinel image and configuration are in [`sentinel/`](sentinel).

## Key Features

- Uses the `redis:3` image for the master and replicas.
- Configures replicas to follow the `redis-master` host.
- Builds Sentinel from a local Dockerfile and renders its configuration from environment variables.
- Supports scaling the `slave` and `sentinel` Compose services.
- Includes a shell test that pauses and unpauses containers to exercise failover.
- Includes a Python client example that discovers Sentinel's current master and replicas.

> [!WARNING]
> The project uses the legacy `redis:3` image and older Compose syntax. This configuration is for demonstration and testing; it is not a production-ready Redis deployment.

> [!CAUTION]
> [`test.sh`](test.sh) pauses and unpauses Redis containers. Run it only against this disposable test stack. If interrupted, a container may remain paused; use `docker unpause <container>` to restore it.

## Architecture and Execution Flow

```mermaid
flowchart TD
    A[Docker Compose] --> B[Redis master]
    A --> C[Redis replicas]
    A --> D[Sentinel monitors]
    C -->|Replicate from master| B
    D -->|Monitor mymaster| B
    D -->|Promote a replica after failure| C
    E[Python Sentinel client] --> D
    E -->|Read and write keys| B
    F[Failover test script] -->|Pause and resume containers| A
```

Compose starts one instance of each service by default. The project README's scaling workflow requests two replicas and three Sentinel instances. The Sentinel container substitutes environment values into `sentinel.conf` before launching Redis in Sentinel mode.

## Installation and Setup

### Prerequisites

- Docker Engine
- Docker Compose with support for `docker-compose up --scale`
- Network access to pull the `redis:3` image
- Python 2 and the `redis` Python package to run `check_cluster.py`

No Python dependency manifest is included. The Python client script uses Python 2 `print` syntax and imports `redis.sentinel`.

> [!WARNING]
> If you are using Windows, execute the following command before "git clone" to disable changing the line endings of script files into DOS format.

### Start the Topology

From the project directory, build Sentinel and start the master, two replicas, and three Sentinels:

```bash
docker-compose -p dockerredis up -d --build --scale slave=2 --scale sentinel=3
docker-compose -p dockerredis ps
```

The result should be like:

```
                Name                              Command               State           Ports
------------------------------------------------------------------------------------------------------
redisclusterdockercompose_master_1     docker-entrypoint.sh redis ...   Up      0.0.0.0:4000->6379/tcp
redisclusterdockercompose_sentinel_1   sentinel-entrypoint.sh           Up      26379/tcp, 6379/tcp
redisclusterdockercompose_sentinel_2   sentinel-entrypoint.sh           Up      26379/tcp, 6379/tcp
redisclusterdockercompose_sentinel_3   sentinel-entrypoint.sh           Up      26379/tcp, 6379/tcp
redisclusterdockercompose_slave_1      docker-entrypoint.sh redis ...   Up      6379/tcp
redisclusterdockercompose_slave_2      docker-entrypoint.sh redis ...   Up      6379/tcp
------------------------------------------------------------------------------------------------------ 
```

The explicit project name is used because [`test.sh`](test.sh) refers to container names such as `dockerredis_master_1` and `dockerredis_sentinel_1`. Legacy Compose versions typically use this underscore naming scheme; newer Compose versions may use hyphens, so check the actual names before running the test script.

> [!NOTE]
> The Redis master port mapping is commented out in `docker-compose.yml`, and the Sentinel port is exposed in its image but not published to the host. The services are intended to communicate on the Compose network.

## Docker Compose template of Redis cluster

The template defines the topology of the Redis cluster

```
master:
  image: redis:3
  ports:
    - "4000:6379"
slave:
  image: redis:3
  command: redis-server --slaveof redis-master 6379
  links:
    - master:redis-master
sentinel:
  build: sentinel
  environment:
    - SENTINEL_DOWN_AFTER=5000
    - SENTINEL_FAILOVER=5000
  links:
    - master:redis-master
    - slave

```

### Check the Sentinel-Reported Master

```bash
docker exec dockerredis_sentinel_1 redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
```

### Run the Failover Demonstration

```bash
bash test.sh
```

The test script pauses the original master, checks Sentinel state, resumes that container, pauses one replica, and then resumes it. It expects two replicas and three Sentinel containers with the hard-coded `dockerredis_*` names.

> [!WARNING]
> The script waits for 60 seconds at each stage and does not guarantee cleanup if it is interrupted. Verify the container state afterward and unpause any container left paused.

### Run the Python Client Example

[`check_cluster.py`](check_cluster.py) repeatedly discovers the current master and replicas through Sentinel, writes a key to the discovered master, and reads it through the replica client. The file contains fixed Sentinel IP addresses from a particular Docker network; update those addresses to match the running containers before use.

## Project Structure

| Path | Description |
|---|---|
| [`docker-compose.yml`](docker-compose.yml) | Defines the Redis master, replica, and Sentinel services |
| [`sentinel/Dockerfile`](sentinel/Dockerfile) | Builds a Sentinel image based on `redis:3` and sets default configuration variables |
| [`sentinel/sentinel.conf`](sentinel/sentinel.conf) | Sentinel monitor, quorum, down-after, synchronization, and failover settings |
| [`sentinel/sentinel-entrypoint.sh`](sentinel/sentinel-entrypoint.sh) | Replaces configuration placeholders and starts Redis in Sentinel mode |
| [`test.sh`](test.sh) | Simulates failover by pausing and unpausing named containers |
| [`check_cluster.py`](check_cluster.py) | Python 2 example client for Sentinel discovery and Redis reads/writes |
| [`LICENSE`](LICENSE) | GNU General Public License, version 3 |

<details>
<summary>Sentinel configuration values</summary>

| Setting | Default or Compose value | Purpose |
|---|---|---|
| `SENTINEL_QUORUM` | `2` from the Sentinel Dockerfile | Number of Sentinels required to agree that the master is down |
| `SENTINEL_DOWN_AFTER` | `5000` in Compose; otherwise `30000` from the Dockerfile | Milliseconds before Sentinel considers the master down |
| `SENTINEL_FAILOVER` | `5000` in Compose; otherwise `180000` from the Dockerfile | Sentinel failover timeout in milliseconds |
| `sentinel parallel-syncs` | `1` in `sentinel.conf` | Number of replicas reconfigured to use the new master at a time |
| Monitored service | `mymaster` at `redis-master:6379` | Sentinel's named Redis master target |

</details>

## Core Functionality and Usage

| Component / Service | Behavior |
|---|---|
| `master` Compose service | Runs Redis using `redis:3` |
| `slave` Compose service | Runs `redis-server --slaveof redis-master 6379` |
| `sentinel` Compose service | Builds from `sentinel/` and reads the rendered Sentinel configuration |
| `sentinel-entrypoint.sh` | Substitutes the three `SENTINEL_*` variables and execs `redis-server` in Sentinel mode |
| `test.sh` | Exercises failover by pausing the master and one replica |
| `check_cluster.py` | Uses `Sentinel.discover_master`, `discover_slaves`, `master_for`, and `slave_for` |

Sentinel's key monitor directives are:

```text
sentinel monitor mymaster redis-master 6379 $SENTINEL_QUORUM
sentinel down-after-milliseconds mymaster $SENTINEL_DOWN_AFTER
sentinel parallel-syncs mymaster 1
sentinel failover-timeout mymaster $SENTINEL_FAILOVER
```

The `sentinel-entrypoint.sh` script replaces the placeholders before passing the file to `redis-server --sentinel`.

## Troubleshooting and FAQ

<details>
<summary>The failover test cannot find containers</summary>

Check `docker-compose ps` and `docker ps -a` for actual container names. `test.sh` expects the `dockerredis_*` underscore names; Compose implementations with a different naming convention may require adapting the test script or using a compatible Compose version.

</details>

<details>
<summary>The Python example cannot connect to Sentinel</summary>

The Sentinel client addresses are hard-coded in `check_cluster.py`. Inspect the current Sentinel container addresses and update the script's Sentinel list to match. The Python file also requires Python 2-compatible Redis client dependencies.

</details>

<details>
<summary>The master is not published on the host</summary>

The port mapping under the `master` service is commented out in `docker-compose.yml`. Redis remains reachable to peer services on the Compose network but is not exposed through that mapping to the host.

</details>

<details>
<summary>A Redis container remains paused</summary>

List the test containers and resume any paused container:

```bash
docker ps -a
docker unpause <container>
```

</details>

## Contributing

Keep the Compose topology, Sentinel configuration variables, and test assumptions aligned. Avoid committing environment-specific container IP addresses, and test changes with disposable containers before using them elsewhere.

## License

This project includes the [GNU General Public License, version 3](LICENSE).
