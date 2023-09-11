#### I've never used RDS before and don't understand what to do there. What should I do?

The best way to get started with RDS is to create your first instance:

1. Create an instance using the `sudo rds create` command;
2. Start your instance with the command `sudo rds start <id>`, where `<id>` is your instance ID;
3. Check the list of all instances using the `sudo rds list` command;
4. Stop your instance with the command `sudo rds stop <id>`;
5. Destroy your instance with `sudo rds destroy <id>`.

You can see a list of all available commands and arguments by running `sudo rds --help`. You can also see detailed help for an individual command by running `sudo rds help <command>`.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### RDS is asking me about replication, what is that?

RDS supports replication. By default, RDS clusters have 1 master and 1 minion (there can be as many minions as you like). The utility asks you about type of instance to put on the minion.

- **S** (_standby_) - an instance with the same settings as the master instance, but it doesn't synchronise with the master instance;
- **R** (_replica_) - a full replica of the instance on the master node, with data synchronised with the master instance.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### I selected the wrong replication type, how do I change it?

Use the command `sudo rds edit <id>`. One of the questions will be which replication type to use.

Remember that changing the replication type from `replica` to `standby` will remove all data from instances on minions.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### Why am I being asked for a password?

The password is used for destructive commands (_like deleting an instance_), and for viewing private information about the instance.

For most commands, authorization is done by username and ownership of the instance. If you know the password to someone else's instance, you can perform destructive commands on it.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### I lost my instance password, what should I do?

If you have a superuser password (_generated during configuration_), use it with the command `sudo rds edit <id>`. If you don't have this password, ask your DevOps engineer or system administrator (_or the person who installed and configured RDS_) to change your password (_you can use this new password to change it to your own_).

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### Are there any nuances of creating instances?

Yes, there are some.

- If you need to create an instance to store session keys or queues that doesn't need to save data to disk, use the `--disable-saves` option when creating it.
- If you need an instance with authorisation support, use the `--secure` switch, you will be asked for the authorisation password.
- If you want to add some tags to your instance, use the `--tags` option when creating the instance.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### I have an instance with hundreds of gigabytes of data that I don't need, should I stop it before deleting it?

No. Delete it immediately. Stopping the instance will start a saving process that you don't need. Deletion of a running instance will immediately send a `KILL` signal to it. As a result, this instance will be deleted in a few seconds.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### I want to deploy a new version of the service that may corrupt my data. Is there a way to back up my data?

Yep. You can use the `sudo rds backup-create <id>' command to create a snapshot (_up to 10_) of the current instance data. If something goes wrong, you can restore your data with `sudo rds backup-restore <id>'.

<a href="#"><img src="https://gh.kaos.st/separator.svg"/></a>

#### How can I view a list of just my instances?

The `list` command supports the ability to filter output. Here are some examples.

- `sudo rds list my` - shows your instances;
- `sudo rds list my active` - shows your active instances;
- `sudo rds list j.doe saving` - shows instances of user `j.doe` that are currently saving data to disk.

Further examples and a list of all available filters can be viewed by running the command `sudo rds help list`.

#### User `bob` has dozens of instances, how do I transfer them to user `john`?

Firstly, you need a superuser password. Next, you can combine two features - the `batch-edit` command and the raw output of the `list` command.

```bash
sudo rds batch-edit $(sudo rds list bob)
```
In this example, the `list` command returns the IDs of bob's instances to the `batch-edit` input. Using `batch-edit` you can change owner to `john`.
