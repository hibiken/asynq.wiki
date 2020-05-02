In this page, I'll explain the design behind the `Handler` interface.  

### Handler Interface

Core of your asynchronous task processing logic lives inside the Handler instance you pass to run a server.  
Handler's responsibility is to take a task and process it while also taking context into account.
It should report any error while processing the task.

Let's take a look at the interface definition:

```go
type Handler interface {
    ProcessTask(context.Context, *Task) error
}
```

It's a simple interface and describes what Handler's responsibility is.

This interface is powerful, you can pass **anything** that implements this simple method.

### Implementing Interface
 
Implementing this handler interface is simple and it can be done in many ways.   

Here's an example of defining your own struct type to process tasks. 
```go
type MyTaskHandler struct {
   // ... fields
}

func (h *MyTaskHandler) ProcessTask(ctx context.Context, t *asynq.Task) error {
   // ... task processing logic
}
```

You can even define a function to satisfy the interface, thanks to the `HandlerFunc` adapter type.

```go
func myHandler(ctx context.Context, t *asynq.Task) error {
    // ... task processing logic
}

// h satisfies Handler
h := asynq.HandlerFunc(myHandler) 
```

In most cases, you'd probably want to examine the `Type` of the given task and process it accordingly.

```go
func (h *MyTaskHandler) ProcessTask(ctx context.Context, t *asynq.Task) error {
   switch t.Type {
   case "type1":
      // process type 1
   case "type2":
      // process type2
   case "typeN":
      // process typeN

   default:
      return fmt.Errorf("received unexpected type: %q", t.Type)
   }
}
```

You can see that a Handler can be composed of many different handlers. This is where `ServeMux` type can be useful.

### Using ServeMux 

You don't have to use `ServeMux` type to implement a Handler, but it can be useful in many cases.  
With `ServeMux`, you can register multiple Handlers. It matches handler by pattern of task type string.

```go
mux := asynq.NewServeMux()
mux.Handle("email:welcome", welcomeEmailHandler)
mux.Handle("email:reminder", reminderEmailHandler)
mux.Handle("email:" defaultEmailHandler)
```

TODO: 



