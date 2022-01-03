## BackupPolicyInfo
**Default Permission Level:** Server Operator  
**Arguments:** *`<world name>`*  
Returns information about the currently active backup policy for the given world.

## BackupWorld
**Default Permission Level:** Moderator  
**Arguments:** *`<world name>`*  
Creates a new backup for the given world. If a backup policy for the world already exists, the backup will be created in accordance with that policy. If no backup policy for the world exists, a new NoLimitPolicy is created and assigned to the world.

## CancelSchedule
**Default Permission Level:** Moderator  
**Arguments:** *`<schedule name>`*  
Cancels a schedule with a given name.

## DelayAction
**Default Permission Level:** Moderator  
**Arguments:** *`<delay duration>`*  
Adds a delay into a series of actions. The delay duration is specified as a string with the format `#h#m#s`. The `#` may be replaced by any number and represent the number of hours, minutes, and seconds that the delay should last. For example, the command `Delay 5h10m30s` would add a delay of 5 hours, 10 minutes, and 30 seconds before the next action is executed. Hour, minute, and second values may be omitted if irrelevant, so durations such as `10h`, `1m30s`, `1h10s`, and `20s` are all valid.

This action is primarily used for adding delays in task action sequences. Running the action by itself has no effect but will still create a thread for the duration of the delay, so should this should be avoided.

## DisablePVP
**Default Permission Level:** Moderator  
**Arguments:** *none*  
Disables the pvp flag in the `server.properties` file. Requires a server restart to take effect.

## EnablePVP
**Default Permission Level:** Moderator  
**Arguments:** *none*  
Enables the pvp flag in the `server.properties` file. Requires a server restart to take effect.

## GetPermissionLevel
**Default Permission Level:** Everyone  
**Arguments:** *none*  
Returns the permission level of the user who runs the action.

## GrantUserPermission
**Default Permission Level:** Server Operator  
**Arguments:** *`<player> <action>`*  
Grants the player the ability to use the specified action, regardless of the actions required permission level or the player's current permission level.

## ListActions
**Default Permission Level:** Everyone  
**Arguments:** *none*  
Lists all available actions. These are filtered based on the user's permissions level, so actions which the user does not have permission to use will not be visible.

## ListBackupPolicies
**Default Permission Level:** Server Operator  
**Arguments:** *none*  
Lists all backup policies for each world.

## ListBackups
**Default Permission Level:** Moderator  
**Arguments:** *`<world name>`*  
Lists all backups available for a given world.

## ListSchedules
**Default Permission Level:** Moderator  
**Arguments:** *none*  
Lists all currently active schedule IDs.

## ListTasks
**Default Permission Level:** Everyone  
**Arguments:** *none*  
Lists all available tasks. These are filtered based on the user's permissions level, so tasks which the user does not have permission to use will not be visible.

## ListWorlds
**Default Permission Level:** Moderator  
**Arguments:** *none*  
Lists all currently existing worlds. These worlds are any directory in the server's directory which contain a level.dat file.

## NewPassword
**Default Permission Level:** Everyone  
**Arguments:** *none*  
Generates a new password for the user to use for the remote management client.

## RestoreBackup
**Default Permission Level:** Server Operator  
**Arguments:** *`<world name> <backup number>`*  
Restores a backup for a given world. The world name is provided as the first argument, and the backup number as the second. The backup number can be obtained by first using the ListBackups action for the same world.

## RevokeUserPermission
**Default Permission Level:** Server Operator  
**Arguments:** *`<player> <action>`*  
Revokes a permission granted to a player by the GrantUserPermission action. They will no longer have the permission override for the action, but can still use the action normally if their permissions level is high enough.

## SaveServer
**Default Permission Level:** Moderator  
**Arguments:** *none*  
Saves the currently active world using the save-all command.

## Schedule
**Default Permission Level:** Moderator  
**Arguments:** *`[<schedule name>] <time> <action>`*  
Schedules an action to occur in the future. The scheduled action can be optionally provided with an ID as the first argument. If no ID is provided a random string is generated and assigned as the ID. The second argument is the time that the action should be executed. The third argument is the full action string that should be executed.

To schedule an hourly action, the time argument should be prefixed with an H and have the format `Hmm:ss` where `mm` is the minutes part of the hour and `ss` is the seconds part of the minute when the action should occur. For example, `H30:00` schedules an action to occur at every half-hour.  
To schedule a daily task, the time argument should be prefixed with a D and have the format `Dhh:mm:ss` where `hh` is the hours part of the day, and `mm` and `ss` are as above. For example, `D17:30:00` schedules an action to occur every day at 5:30pm server time.  
Actions schedules as daily or hourly will repeat until manually cancelled.

If the time is specified without the D or H prefix, it is assumed to be a one-time action and may be formatted in two ways.  
The first way is using the day format `hh:mm:ss` with optional decimal points following the seconds. Times specified this way will assume that they are to be run on the current day, or the immediate following day if the given time has already passed in the current day.  
The second way is using the a precise date matching the [ISO local date time format](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#ISO_LOCAL_DATE_TIME). If the given date-time has already passed then the schedule is not created and the action is not executed.

Note that a user may schedule actions for which they do not have permissions. This is because permission checking is done when an action is to be executed. This means that although they can schedule an action they do not have permission for, the action will fail when the schedule attempts to execute it due to lack of permissions. This will likely be fixed to be more intuitive in the future.

## ScheduleInfo
**Default Permission Level:** Server Operator  
**Arguments:** *`<schedule ID>`*  
Returns information about the schedule. This includes the user who created the schedule, it's execution time/type, and the action it will execute. To see a list of active schedule IDs that can be queried using this action, use the `ListSchedules` action.

## SendCommand
**Default Permission Level:** Server Operator  
**Arguments:** *`<server command>`*  
Sends a command to the server process as if it were typed in the server console normally.

## SetBackupPolicy
**Default Permission Level:** Server Operator  
**Arguments:** *`<world name> <policy name> <policy arguments>`*  
Sets the backup policy for a given world. For a list of available policies and their required arguments, see the [Backup Policies](https://github.com/caleb98/mcsm/wiki/Backup-Policies) page.

## SetPermissionLevel
**Default Permission Level:** Server Operator  
**Arguments:** *`<player> <permission level>`*  
Sets the MCSM permission level of a player. This is completely independent of the standard minecraft server permissions levels.

## SetProperty
**Default Permission Level:** Server Owner  
**Arguments:** *`<property> <value>`*  
Sets the value of a flag in the server.properties file. The change is applied immediately and the file is updated, however a server restart is still required for changes to take effect (same as editing the file in an editor.)

## SetSeed
**Default Permission Level:** Server Operator  
**Arguments:** *`<seed>`*  
Sets the seed as specified in the server.properties file. This is basically just shorthand for `SetProperty seed <value>`. This will not apply until the server is restarted, and will of course have no effect if the currently selected world already exists. This action is primarily for use when you want to generate a new world with a different seed.

## SetWorld
**Default Permission Level:** Server Operator  
**Arguments:** *`<world name>`*  
Sets the currently active world as specified by the *level-name* value in the server.properties file. Requires a server restart for the world to be updated. If the given world name does not already exist, then a new world is generated using the currently set seed in the server.properties file. When creating a new world using MCSM, you should use the SetSeed action as well as the SetWorld action before restarting the server. Otherwise, the new world will be identical in generation to the currently existing world, as it will use the same seed.

## StartServer
**Default Permission Level:** Server Operator  
**Arguments:** *none*  
Starts the minecraft server process.

## StopServer
**Default Permission Level:** Server Operator  
**Arguments:** *none*  
Stops the minecraft server process by sending the `stop` command.

## Task
**Default Permission Level:** Everyone  
**Arguments:** *`<task name> <task arguments>`*  
Executes a task with the given arguments. For more information on tasks, see the [Tasks](https://github.com/caleb98/mcsm/wiki/Tasks) page. Although this action can be used by everyone, each task has its own permission requirements based on the actions the task executes (or the manually provided permissions level.)

## WaitFor
**Default Permission Level:** Moderator  
**Arguments:** *`<event>`*  
Blocks execution of a task's action sequence until a given event occurs. 