# Introduction
Tasks are series' of actions executed in order, similar to a function in programming. They can be used to bundle frequently used actions into specialized *tasks* to save time. Tasks are specified in the `mcsm_tasks` file found in the `mcsm_data` folder. The format for defining tasks is relatively straightforward. Here is an example of a task that can be used to restart the server process.

```
RestartServer:
    SaveServer
    StopServer
    WaitFor ServerStopped
    StartServer    
```

The task name here is `RestartServer` and is specified on a line with no tab and a colon at the end of the task name. Each action is then given beneath on a new line indented one time. For this task, we first save the server using the `SaveServer` action. We then send the *stop* command to the server process using the `StopServer` action. Stopping the server may take some time while the chunks are unloaded and network connections are closed, so we then need to wait for server to finish closing completely. This is done using the `WaitFor` action to block the task's execution until the specified event - in this case, the `SeverStopped` event - to occur. Once the event is fired, we know the server has fully closed and can then restart the server process using the `StartServer` action.

## Using a Task
Tasks are "called" using the `Task` action. To use the RestartServer task defined above, we would simply issue the action `Task RestartServer`. Since calling a task is an action itself, this also means that we can have tasks which call other tasks.

```
SendMessages:
    Task SendMessageA
    Task SendMessageB
    Task SendMessageC

SendMessageA:
    SendCommand say Hello from task A!

SendMessageB:
    SendCommand say Hello from task B!

SendMessageC:
    SendCommand say Hello from task C!
```

We can send all of our messages by issuing the `Task SendMessages` action. It's worth noting here that all tasks are run in their own, independent threads. So, when calling sub-tasks in this way, the order of their internal action execution is not guaranteed. The output could potentially send, say, message C, then A, then B, or another sequence depending on which threads are executed first. (Future updates will improve this system and allow specifying whether a task should block or run asynchronously.)

Recursive task calls are not supported due to the way task permissions are determined. Do not create them! They will cause a stack overflow exception.

## Task Arguments
Arguments may be specified in a task definition using the format `$0`, `$1`, ... `$n`.

```
SayHello:
    SendCommand say Hello, $0!
```

Running `Task SayHello BlockKing` would cause the server to print "Hello, BlockKing!" in the chat. When executing a task, the number of arguments is assumed to be the highest number preceeded by a $ in the task definition. If an incorrect number of arguments is provided when calling the task, none of the task's actions will be executed.

## Task Permissions
The task action itself is available to users of all permission levels by default. However, each individual task is also assigned a permission level. Calling the task action is possible for all users, but execution of the task will only occur if the user has the permissions required for that *specific* task. By default, task permission are calculated as the highest permission level of all actions in the task. If one of the task's actions is to call another task, the permissions of the actions of that task are taken into account (this will continue as long as the tasks call other tasks - it's permissions all the way down!) Naturally, this also prevents recursive task definitions since the permissions calculation is done recursively. There are currently no plans to change this, but we'll see.

A task's permission level may be overridden by supplying the permission level name following the colon in the task name.

```
PrintMOTD: NO_PERMISSIONS
    SendCommand say 50% discount at DiamondMan's store today! Stop by and grab your enchanted books :)
```

In the example above, the SendCommand action normally requires a permission level of SERVER_OPERATOR since it can be used to issue any command to the minecraft server process. However, for the purposed of this task, it is simply printing a message of the day. We may want any users to be able to check the message of the day, so we expose this task by overriding its permission to the NO_PERMISSIONS level. 