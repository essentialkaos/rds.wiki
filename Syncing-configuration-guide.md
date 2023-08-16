### Basic cluster architecture

Basically, a RDS cluster must have at least one master node and an infinite number of minion nodes (_usually one or two_). When the user makes some action (_create/destroy/edit…_) on the master node using RDS CLI this action is pushed into RDS Sync master. RDS Sync minions periodically pull master for made actions and apply these actions to their state.

You can use your minion as a standby fail-over (_no read nor write commands_) or use it for reading data. Also, when you use your minion as a standby you could distribute load through a cluster saving data to rdb files only on minion and disable saving data on master.

<p align="center">
<a href="#"><img width="800px" src="https://gh.kaos.st/rds-sync-arch.png"/></a><br/>
<i>Basic RDS cluster architecture</i>
</p>

<p align="center">
<a href="#"><img width="1000px" src="https://gh.kaos.st/rds-sync-sentinel-arch.png"/></a><br/>
<i>RDS cluster architecture with Sentinels</i>
</p>

### Basic cluster configuration

**1. Generate authentication token**

Authentication token used for minions authentication on the master node. You can generate a new token using the next command:

```bash
sudo rds gen-token
```

**2. Add master configuration**

Open file `/etc/rds.knf` on the master node with your favourite editor and go to the `[replication]` section. Update the next properties:

* `role` to `master`;
* `master-ip` to a machine IP address;
* `auth-token` insert previously generated token. 

**3. Add minion configuration**

Open file `/etc/rds.knf` on the minion node with your favourite editor and go to `[replication]` section. Update the next properties:

* `role` to `minion`;
* `master-ip` to master node IP address;
* `auth-token` insert previously generated token.

**4. Start RDS Sync daemon on the master node**

Start daemon using the next command:

```bash
sudo systemctl start rds-sync
```

Open the daemon log file `/opt/rds/log/rds-sync.log` and check it for errors or warnings. If it has some, fix it and try to start the daemon again.

**5. StartRDS Sync daemon on the minion node**

Start daemon using the next command:

```bash
sudo systemctl start rds-sync
```

Open the daemon log file `/opt/rds/log/rds-sync.log` and check it for errors or warnings. If it has some, fix it and try to start the daemon again.

**6. Check the replication status**

Check the replication status on master or minion node using the next CLI command:

```bash
sudo rds replication
```

It will show information about master and all connected minion nodes.