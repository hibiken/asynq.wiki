This page explains how to configure `asynq` background processing to suite your needs.

## Priority Queues

By default, `Background` will create a single queue named "default" to process all your tasks.

If you need to assign a priority to each task, you can create multiple queues with different priority level.

Example:
```go
bg := asynq.NewBackground(redis, &asynq.Config{
    Concurrency: 10,
    Queues: map[string]uint{
        "critical": 6,
        "default":  3,
        "low":      1,
    },
})
```
This will create a `Background` instance with three queues: **critical**, **default**, and **low**. 
The number associated with the queue name is the priority level for the queue.

With this above configuration:
- tasks in **critical** queue will be processed **60%** of the time
- tasks in **default** queue will be processed **30%** of the time
- tasks in **low** queue will be processed **10%** of the time

Now that we have multiple queues with different priority level, we can specify which queue to use when we schedule a task.

Example:
```go
client := asynq.NewClient(redis)
task := asynq.NewTask("send_notification", map[string]interface{}{"user_id": 42})

// Specify a task to use "critical" queue using `asynq.Queue` option.
err := client.Schedule(task, time.Now(), asynq.Queue("critical"))

// By default, task will be enqueued to "default" queue.
err = client.Schedule(task, time.Now())
```





## Custom Retry

## Automatic Failover