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

#### Step 1 - Update Task Payload
Task payload data type has changed from `map[string]interface{}` to `[]byte` to access arbitrary bytes. Since all previous payload was encoded in JSON format, you need unmarshal your task payloads with the `json` package for tasks created using asynq0.17 or earlier.

Example:
```go
// In v0.17 or earlier version.
func myHandler(ctx context.Context, task *asynq.Task) error {
    // Error check skipped for brevity
    foo, err := task.Payload.GetString("foo")
    baz, err := task.Payload.GetInt("baz")

    // ...
}

// In v0.18.
func myHandler(ctx context.Context, task *asynq.Task) error {
    // Error check skipped for brevity
    var payload map[string]interface{}
    if err := json.Unmarshal(task.Payload(), &payload); err != nil {
        return err
    }
    foo, ok := payload["foo"]
    baz, ok := payload["baz")

   // ...
}
```


#### Step 2 - Update Server and Scheduler
**Note**: The semantics of `Stop` has changed on `Server` to please make sure to update your code if you called `Stop` using the previous versions.
A few methods on `Server` and `Scheduler` have changed.
Previously called `Server.Quiet` is now `Server.Stop`.
Previously called `Server.Stop` is now `Server.Shutdown`.
Previously called `Scheduler.Stop` is now `Scheduler.Shutdown`.