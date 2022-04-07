This page describes Asynq's task aggregation feature.

## Overview

Task aggregation allows you to enqueue multiple tasks successively, and have them passed to the `Handler` together rather than individually.
The feature allows you to batch multiple successive operations into one, in order to save on costs, optimize caching, or batch notifications, for example.

## How it works

In order to use the task aggregation feature, you need to enqueue the tasks in the same queue with the common **group key**.
Tasks enqueued with the same `(queue, groupKey)` pairs are aggregated into one task by **`GroupAggregator`** that you provide and the aggregated task will be passed to the handler.

When creating an aggregated task, Asynq will wait for more tasks until a configurable **grace period**. The grapce period is renewed whenever you enqueue a new task with the same `(queue, groupKey)`.

The grace period has configurable upper bound: you can set a **maximum aggregation delay**, after which Asynq will aggregate the tasks regardless of the remaining grace period.

You can also set a **maximum number of tasks** that can be aggregated together. If that number is reached, Asynq will aggregate the tasks immediately.

## Quick Example

On the client side, use `Queue` and `Group` option to enqueue the task in the same group.
```go
// Enqueue three tasks to the same group.
client.Enqueue(task1, asynq.Queue("notifications"), asynq.Group("user1:email"))
client.Enqueue(task2, asynq.Queue("notifications"), asynq.Group("user1:email"))
client.Enqueue(task3, asynq.Queue("notifications"), asynq.Group("user1:email"))
```

On the server side, provide `GroupAggregator` to enable task aggregation feature.
You can optionally configure `GroupGracePeriod`, `GroupMaxDelay`, and `GroupMaxSize` to customize the aggregation policy.
```go
// This function is used to aggregate multiple tasks into one.
func aggregate(groupKey string, tasks []*asynq.Task) *asynq.Task {
    // ... Your logic to aggregate the given tasks and return the aggregated task.
    // ... Use NewTask(typename, payload, opts...) to create a new task and set options if needed.
    // ... (Note) Queue option will be ignored and the aggregated task will always be enqueued to the same queue the group belonged.
}

srv := asynq.NewServer(
           redisConnOpt,
           asynq.Config{
               GroupAggregator:  asynq.GroupAggregatorFunc(aggregate),
               GroupMaxDelay:    10 * time.Minute,
               GroupGracePeriod: 2 * time.Minute,
               GroupMaxSize:     20,
           },
       )
```

## Tutorial
TODO: Add detailed example with a tutorial.