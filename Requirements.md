### System

Currently, we provide packages only for EL based distros (RHEL, CentOS, Alma, Rocky…), but it might work with no problems on other Linux systems.

#### Memory

RDS itself requires a very small amount of memory for work, so 512 MB it's quite enough for minimal installation (_for example, for testing purposes_).

You can use swap memory, but notice that swap is not "extra" memory, it's special mechanism which can give you some time before [OOM killer](https://www.oracle.com/technical-resources/articles/it-infrastructure/dev-oom-killer.html) will come to the game. Use it with caution.

#### CPU

RDS uses a very small amount of CPU while working and test installation can work with 1 CPU with 1 core with no problems.

#### Disk

Main directory (`/opt/rds` _by default_) file system must be at least twice bigger the sum of your physical and swap memory. For example, if you have 64 GB of physical memory and 32 GB of swap memory you must have more than 128 GB of space (`(64 + 32) * 2`). We recommend adding some extra space if you want to create backups or store logs for a long time. In this example, 160 GB is a good choice.

#### Network

You must have some private network if you plan to use replication. You must not connect RDS nodes over the public internet.

### Redis

RDS supports the next versions of Redis and Sentinel:

* `6.0.x`
* `6.2.x`
* `7.0.x` ← **ʀᴇᴄᴏᴍᴍᴇɴᴅᴇᴅ**
* `7.2.x`

RDS packages do not have Redis as a dependency, so you can install it from any source (_package, sources, prebuilt binaries…_).

[ESSENTIAL KAOS YUM/DNF Repository](https://pkgs.kaos.st) provides pinned (_pinned to a specific version, for example, 7.0.x_) and unpinned versions of the Redis package:

* `redis`
* `redis60`
* `redis62`
* `redis70` ← **ʀᴇᴄᴏᴍᴍᴇɴᴅᴇᴅ**
* `redis72`

### Containers

RDS does not support container engines like Docker and Podman and must not be used in containers. We highly recommend to use hardware or virtual servers for RDS installation.