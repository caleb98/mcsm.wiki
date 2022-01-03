## BackupPolicyInfo
**Arguments:** *`<world name>`*  
Returns information about the currently active backup policy for the given world.

## BackupWorld
**Arguments:** *`<world name>`*  
Creates a new backup for the given world. If a backup policy for the world already exists, the backup will be created in accordance with that policy. If no backup policy for the world exists, a new NoLimitPolicy is created and assigned to the world.

## CancelSchedule
**Arguments:** *`<schedule name>`*  
Cancels a schedule with a given name.

## DelayAction
**Arguments:** *`<delay duration>`*  
Adds a delay into a series of actions. The delay duration is specified as a string with the format `#h#m#s`. The `#` may be replaced by any number and represent the number of hours, minutes, and seconds that the delay should last. For example, the command `Delay 5h10m30s` would add a delay of 5 hours, 10 minutes, and 30 seconds before the next action is executed. Hour, minute, and second values may be omitted if irrelevant, so durations such as `10h`, `1m30s`, `1h10s`, and `20s` are all valid.

This action is primarily used for adding delays in task action sequences. Running the action by itself has no effect but will still create a thread for the duration of the delay, so should this should be avoided.

## DisablePVP
**Arguments:** *none*  
Disables the pvp flag in the `server.properties` file. Requires a server restart to take effect.

## EnablePVP
**Arguments:** *none*  
Enables the pvp flag in the `server.properties` file. Requires a server restart to take effect.

## GetPermissionLevel
**Arguments:** *none*
Returns the permission level of the user who runs the action.

## ListActions
**Arguments:** *none*
Lists all available actions. These are filtered based on the user's permissions level, so actions which the user does not have permission to use will not be visible.

## ListBackupPolicies
**Arguments:** *none*  
Lists all backup policies for each world.

## ListBackups
**Arguments:** *`<world name>`*  
Lists all backups available for a given world.

## ListSchedules
**Arguments:** *none*  
Lists all currently active schedules.

## ListTasks
**Arguments:** *none*  
Lists all available tasks. These are filtered based on the user's permissions level, so tasks which the user does not have permission to use will not be visible.
