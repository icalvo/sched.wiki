# Getting started

First you have to create a configuration file. In that file we will specify the scheduling of your tasks by using **cron syntax**.

Therefore you have to know and understand the cron syntax first. `sched` particularly uses [Cronos](https://github.com/HangfireIO/Cronos) package, so you can head there to [learn about the syntax](https://github.com/HangfireIO/Cronos#cron-format).

Here we use the same syntax but reversed, since in my opinion it is extraordinarily more readable that way. So for example, "Mondays and Tuesdays at 9:30 AM" translates to `MON-TUE * * 09 00`.

## Cron blocks
A configuration file is a simple text file. The most basic thing you can have in it is a **cron block**, which is simply a list of cron lines:

```
* * * 09 00 C:\Utils\TimeRegistration.exe checkin
* * * 18 00 C:\Utils\TimeRegistration.exe checkout
```
This will execute the command line `C:\Utils\TimeRegistration.exe checkin` every day at 9 AM and `C:\Utils\TimeRegistration.exe checkout` at 18 PM.

Let's save this file as `C:\mysched.txt`. Then, you can run this file with `sched`:

```
sched run C:\mysched.txt`
```

This will continuously wait until the next event and then execute it.

## Date intervals
This is great, but it is something you can easily do with other tools like `crontab` or Windows Task Scheduler. What's special about `sched`, then?

In `sched` you can also specify date intervals with a cron block. This cron block will replace any other cron blocks specified earlier in the configuration file.

```
* * * 09 00 C:\Utils\TimeRegistration.exe checkin
* * * 18 00 C:\Utils\TimeRegistration.exe checkout

2022-04-06 2022-04-10
* * * 08 00 C:\Utils\TimeRegistration.exe holiday
```

This configuration file will behave exactly as the former example, except during the interval from April 6th 2022 to April 10th 2022 (inclusive). In this interval, the only thing that will happen is that every day at 8 AM the command line `C:\Utils\TimeRegistration.exe holiday` will be executed.

Some things to have in consideration:
* It is possible to specify an empty cron block (e.g. you can do nothing for an interval of days)
* You do not need an initial cron block, instead you can start directly specifying date intervals.

Date intervals can be specified in several ways:

* `DATE1 DATE2`: From `DATE1` to `DATE2`, both included
* `DATE1`: Only on `DATE1`
* `DATE1 ...`: From `DATE1` on
* `... DATE2`: Until `DATE2`, inclusive
* `...`: Always

**NOTE:** Date interval lines can begin with a dash (e.g. `- ... 2021-06-30`) for backward compatibility reasons. The format without a dash was implemented in version 1.2.0.

## Show command
When your config file grows complex, it will be sometimes difficult to understand which and when the next events will happen. For this, `sched` has the verb `show`, which shows the next N events.

```
sched show 5 C:\schedconfig.txt
```

This will show the next 5 events (date and command that will be executed).

## Command aliases

If you have a complex config file and just a few different commands, you can introduce a line anywhere in the file to specify a command alias:

```
+ chin C:\Utils\TimeRegistration.exe checkin
+ chout C:\Utils\TimeRegistration.exe checkout 

* * * 09 00 chin
* * * 18 00 chout

- 2022-04-06 2022-04-10
* * * 08 00 chein
* * * 15 00 chout
```

## Watch feature
`sched` is watching your configuration file. When it changes, it will reload it.

Therefore, it is recommended to put your file it in a folder managed by some cloud storage app such as Dropbox or OneDrive, because it will enable you to change your schedule remotely.

## Time randomization

(Added in 1.1.0)

`sched` allows you to randomize the execution times of your scheduled tasks. Include a line like the following in your file:

```
R 00:01:30
```

This means that all execution times will be randomized by plus-minus 1 minute and 30 seconds.

Be aware that if you specify here a duration that is higher than than any of the time spans between your scheduled tasks, you could end up changing the order of execution.

In order to get a sense of your randomization configuration, the `show` command allows an option `--random` which will show the next events randomized with whatever you have configured.

```
sched show --random 5 C:\schedconfig.txt
```

## Notifications

(Added in 1.3.0)

You can execute commands when the following events happen:

- **Next event announcement:** after a command has finished, you can execute a command which will take the action ID and the time of the next one.
- **Configuration changed:** when the Sched config file is successfully loaded (at the beginning or when the file changes).
- **Configuration change error:** when the Sched config is changed but it has an error.
- **Command succeeded:** when a command succeeds (exit code 0)
- **Command failed:** when a command fails (exit code non-zero)

To do so, create or edit the file `~/.sched/appsettings.json` and add the `NotificationsOptions` as follows:

```json
{
  //...
  "Sched": {
    //...
    "NotificationsOptions": {
      "NextEvent": "C:\\notify.exe \"Next event: {0}\"",
      "ConfigurationChanged": "C:\\notify.exe \"Configuration changed successfully!\"",
      "ConfigurationChangeError": "C:\\notify.exe \"Configuration is incorrect, please change it! {0}\"",
      "CommandSucceeded": "C:\\notify.exe \"Command succeeded\"",
      "CommandFailed": "C:\\notify.exe \"Command failed\""
    }
  }
}
```

Alternatively, use environment variables, e.g.:

```cmd
    SET Sched_NotificationOptions__ConfigurationChangeError=C:\notify.exe "Configuration is incorrect, please change it! {0}"
```

If you use environment variables, be careful with the underscores, the first is single and the second is double!

The commands shown here are just example; you can execute whatever you want.

Use placeholders (`{0}`, `{1}`), these will be substituted by the data of each event. You can take advantage .NET's [String.Format](https://docs.microsoft.com/en-us/dotnet/api/system.string.format?view=net-6.0) power to format your placeholders.

You do not need to provide a command for all the events, you can omit any of them in the configuration. For example, just remove the `"CommandSucceeded"` property if you don't want to execute an additional command when the action is successfully executed (maybe because the action itself is doing all the notification work).


## Process Timeout

(Added in 1.3.0)

Actions are executed in child processes. You can configure a timeout for these processes, which is 3 minutes by default.

To do so, create or edit the file `~/.sched/appsettings.json` and add the `ProcessTimeout` property as follows:

```json
{
  // ...
  "Sched": {
    // ...
    "ProcessTimeout": "00:04:00"
  }
}
```

Alternatively, use environment variables, e.g.:

```cmd
    SET Sched_ProcessTimeout=00:04:00
```
