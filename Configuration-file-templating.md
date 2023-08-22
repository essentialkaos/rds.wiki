### Variables

* `{{.ID}}` — Instance ID (_Int_)
* `{{.Port}}` — Instance port (_Int_)
* `{{.MetaFile}}` — Path to meta file (_String_)
* `{{.ConfigFile}}` — Path to configuration file (_String_)
* `{{.PidFile}}` — Path to PID file (_String_)
* `{{.LogDir}}` — Path to directory with logs (_String_)
* `{{.LogFile}}` — Path to log file (_String_)
* `{{.DataDir}}` — Path to directory with data (_String_)
* `{{.IsSaveDisabled}}` — Disabled saves flag (_Boolean_)
* `{{.IsReplica}}` — Replica instance flag (_Boolean_)
* `{{.IsSecure}}` — Secure instance flag (_Boolean_)
* `{{.MasterHost}}` — Redis master host (_String_)
* `{{.MasterPort}}` — Redis master port (_Int_)
* `{{.AdminPasswordHash}}` — Password hash for `admin` user (used for RDS) (_String_)
* `{{.SyncPasswordHash}}` — Password hash for `sync` user (used for syncing with replica) (_String_)
* `{{.SentinelPasswordHash}}` — Password hash for `sentinel` user (used for syncing by Sentinel) (_String_)
* `{{.ServicePasswordHash}}` — Password hash for `default` user for secure instances (_String_)
* `{{.Redis.String}}` — Redis version (_String_)
* `{{.Redis.Major}}` — Redis major version (_Int_)
* `{{.Redis.Minor}}` — Redis minor version (_Int_)
* `{{.Redis.Patch}}` — Redis patch (_Int_)
* `{{.RDS.HasReplication}}` — RDS replication flag (_Boolean_)
* `{{.RDS.IsMaster}}` — RDS node master flag (_Boolean_)
* `{{.RDS.IsMinion}}` — RDS  node minion flag (_Boolean_)
* `{{.RDS.IsSentinel}}` — RDS node sentinel flag (_Boolean_)
* `{{.RDS.IsFailoverStandby}}` — RDS failover method 'standby' flag (_Boolean_)
* `{{.RDS.IsFailoverSentinel}}` — RDS failover method 'sentinel' flag (_Boolean_)

### Functions

* `{{.RedisVersionLess "A.B.C"}}` — Redis version is less than given version (_Boolean_)
* `{{.RedisVersionGreater "A.B.C"}}` — Redis version is greater than given version (_Boolean_)
* `{{.RedisVersionEquals "A.B.C"}}` — Redis version is equal to given version (_Boolean_)
* `{{.HasTag "TAG"}}` — Tag check (_Boolean_)
* `{{.Storage "key"}}` — Value from instance custom data storage (_String_)

More info about templating syntax can be found [here](https://pkg.go.dev/text/template#section-documentation).
