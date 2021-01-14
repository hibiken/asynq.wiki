This page is an in-depth guide to task lifecycle.

Good Understanding in task lifecycle helps you better understand the use of the CLI.

When you enqueue a task, `asynq` manages the task internally to make sure that a handler gets invoked with the task at the specified time. In the process, the task can go through different lifecycle states.

Here's the list of different lifecycle states:

- **Scheduled** : A task is in the *scheduled* state when it's pending to be processed in the future.
- **Pending** : A task is in the *pending* state when it's ready to be processed.
- **Active** : A task is in the *active* state when it's being processed by a worker (i.e. handler is invoked with the task).
- **Retry** : A task is in the *retry* state after a failed attempt to process the task and is pending to be retried in the future.
- **Archived** : A task is in the *Archived* state when it exhausted all of its retry count.

Let's use an example to look at different lifecycle states.

```go
// Task 1 : Schedule to be enqueued 24 hours later.
client.Enqueue(task1, asynq.ProcessIn(24*time.Hour))

// Task 2 : Schedule to be enqueued immediately.
client.Enqueue(task2)
```

In this example, `task1` will stay in the *scheduled* state for the next 24 hours. After 24 hours, it will transition to the *pending* state and then to the *active* state. If the task was processed successfully then the task data is removed from Redis. If the task was *NOT* processed successfully (i.e. handler returned an error OR panicked), then the task will transition to the *retry* state to be retried later.
After some delay, the task will transition to the *pending* state again and then to the *active*. This loop will continues until either the task gets processed successfully OR the task exhausts all of its retry count. In the latter case, the task will transition to the *archived* state.

The only difference between `task2` and `task1` in the example is that `task2` will skip the **scheduled** state and goes directly to the **pending** state. 

The diagram below shows the state transitions. 
```
+-------------+            +--------------+          +--------------+
|             |            |              |          |              |
|  Scheduled  |----------->|   Pending    |--------->|    Active    |--> Success
|             |            |              |          |              |
+-------------+            +--------------+          +--------------+
                                  ^                       |
                                  |                       |
                                  |                       | Failed
                                  |                       |
                                  |                       |
                                  |                       |
                           +------+-------+               |        +--------------+
                           |              |               |        |              |
                           |    Retry     |<--------------+------->|   Archived   |
                           |              |                        |              |
                           +--------------+                        +--------------+


```

