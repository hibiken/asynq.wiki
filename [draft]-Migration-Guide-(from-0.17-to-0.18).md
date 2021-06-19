This is a guide to walk through migration from Asynq v0.17 to v0.18.
There were a few breaking changes introduced in v0.18 and the following steps should be followed to upgrade from v0.17.
There are two sections to this guide:
- Migrate existing tasks and queues in Redis
- Update the application code to be v0.18 compatible

### Migrate Tasks and Queues in Redis
Firstly, since we will be running destructive commands against existing data, please make sure to create a backup using RDB snapshot file (See  [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-back-up-and-restore-your-redis-data-on-ubuntu-14-04) for how to backup your data).

Once you have created a backup, install the new Asynq CLI (`go get -u github.com/hibiken/asynq/tools/asynq`).  
Make sure you are using `0.18.x` version of the CLI by running `asynq version`.  
Once you confirmed your CLI is v0.18, then run the `asynq migrate` command against your redis db (by default it connects to `localhost:6379` and `db=0`, but you can pass these values via flags: Run `asynq --help` for details).

**Note**: If you encounter any error during your `asynq migrate`, please restore your data using the backup and report the error at https://github.com/hibiken/asynq/issues. 

### Update Application Code
TODO: