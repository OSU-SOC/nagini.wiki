# Code Structure
### Main Entrypoint
nagini is laid out in a fairly simple manner. First, all `init` functions are called. Namely, these only exist in cmd/root.go and all other cmd/* files.

The top of the program is ran out of `main.go`, which is the entrypoint. All it does is call the root command to handle command-line input with `cmd.Execute()`:

```golang
package main

import (
	cmd "github.com/OSU-SOC/nagini/cmd"
)

func main() {
	cmd.Execute()
}

```
### cmd Files
Next, the root command is called. The `Execute()` function in root registers the rootCmd and calls `rootCmd.Execute()`, which in turn acts as our actual main function. This uses the `cobra` library in Go, and all subcommands are generated with the `cobra` generator. For more information on how to use this, checkout the [Cobra Github Page](https://github.com/spf13/cobra).

```golang
func Execute() {
	cobra.CheckErr(rootCmd.Execute())
}
```

`rootCmd` is a global variable which has registrations of all subcommands on runtime before main() is ran, with the use of init(). First, root.go's init() function is called, which registers all command line flags and arguments. Next, all subcommands init() functions are called, from things like run.go and parallel.go. At the minimum all the init functions do is register each command or subcommand to their parent command.

For example, take this code snippet from `run.go`, which all it does is edit the root command to know that `run` exists. Without this, `run` would not be a valid sub-command and thus `nagini run` would not be executable.

```golang
func init() {
	rootCmd.AddCommand(runCmd)
}
```

Next, all PreRun functions are ran. For example, the `rootCmd` has a PersistentPreRun, which means it will run for every sub command.
```golang
PersistentPreRun: func(cmd *cobra.Command, args []string) {
		// set up logger based on verbosity
		if verbose == true {
			debugLog = log.New(os.Stderr, "", log.LstdFlags)
		} else {
			debugLog = log.New(io.Discard, "", 0)
		}

	},
```

While PreRuns are ran only for that command and no children or related commands.

Next, the actual logic of the function is ran. Using `nagini run` as an example, there is `cmd/run.go:runCmd.Run()` which is a function that is actually ran.

This parses args and verifies their validity:
```golang
... := parseRunParams(cmd, args[0], args[1:])
```

Prints all variables that were read:

```golang
cmd.Printf("Zeek Log Directory:\t%s\n", logDir)
...
cmd.Printf("Threads:\t\t%d\n", threads)
```

Asks for confirmation:

```golang
if !noConfirm && !lib.WaitForConfirm(cmd) {
    // if start is no, do not continue
    return
}
```

Then parses logs using the main logic Function. 

```golang
lib.ParseLogs(cmd,
    func(logFile string, outputFile string, curTime time.Time, wgDate *sync.WaitGroup, taskBar *pb.ProgressBar) {
        runCommand(targetCommand, targetCommandArgs, logFile, outputFile, curTime, wgDate, taskBar)
    },
    debugLog, startTime, endTime, logType, resolvedLogDir, resolvedOutDir, threads, singleFile, writeStdout,
)


This is `lib.ParseLogs()`. Almost all functions exist to change the parameters that are entered in to this function. See the below section on `lib.ParseLogs()` for more information on how it works.
```

### lib Files
In general, all logic for nagini lives in lib/. The general structure as it exists as of writing this (6/15/2021) is as follows:
* `lib/config.go`: General configuration management, cmd arg and param parsing, YAML reading (with Viper), useful Structs declared, etc.
* `lib/const.go`: Useful constants declared that are used many times. Things like custom time formatting syntax is declared here.
* `lib/files.go`: Anything that reads or writes files exists here. For example, file concatination, log file reading, the actual logic function (ParseLogs!) making directories or files, etc.
* `lib/interface.go`: Anything useful we want to reuse that works as a cmd-interface for the program. Things includes things like progress bars, confirmation prompts, etc.

# Global Config

Global configurations are read from both `/etc/nagini/config.yaml`, and `~/.config/nagini/config.yaml`, in that order. It first reads flags from /etc, and then if a local config exists in ~/.config per user it will override those configurations.

Those configurations are used as the default inputs for all flags that are used. For example, in `cmd/root.go:init()` the following line is called:

```golang
// default zeek dir
rootCmd.PersistentFlags().StringVarP(&logDir, "logdir", "i",
	globalConfig.GetString("zeek_log_dir"),
	"Zeek log directory",
)

```
As can be seen above, the config ingested from the config.yaml files are read into cobra as the default values. As such, if they are not specified it will use the globalConfig, but if they are specified they will be overridden.

We can summarize the order in which configuration values are applied, and if there are conflict are overridden. A later number will apply last, meaning it takes priority (3. has priority over 2.)

1. `/etc/config/nagini/config.yaml`
2. `~/.config/nagini/config.yaml`
3. runtime .yaml files (for `play` subcommand, not implemented at the time of this writing 6/15/2021)
3. Command line args

# ParseLogs() function - General Parallel log file logic
The main logic of nagini exists in the `lib/files.go:ParseLogs()` function. It works as follows:
1. Establish start and end times, by the hour. 
2. Create an iterator of time to go through every hour of that date range. Call this iterator `curTime`. This will go through individual files.
3. Create an iterator of time to go through every day of that date range. Call this iterator `curDate`. This will know which directory to enter when going through zeek logs. Basically, we need something along the lines of `curDate/type:curTime.log`
4. For every hour, find all log files of that hour. Because of how zeek works, there occasionally may be several logs files of the same hour.
5. For each log file of that hour, queue of a log parse of that log and add it to the pool for that hour, and run the filter command that is specified.
6. Complete this loop for every log file.
7. For every day, wait on all hours for that day. When the entire day is finished, concat all files in to a single file.
8. Do this for every day.
8. Wait for every day to finish.
9. If --concat or singleFile is set, read all finished days into a single in-order file.

## Parallel Go-Routine Sync-Wait groups
nagini uitlizes sync.WaitGroups to wait for goRoutines to finish before continuing certain tasks. These essentially work as a counter to say how many routines are still running. Each time we start a routine, we increase the counter. And every time one is finish, we decrease the counter. We can wait on these groups to stall until the counter reaches zero.

In general, we have the following structure of go routines:
![nagini](https://user-images.githubusercontent.com/23021675/122138011-b8bf6080-cdfa-11eb-8b86-03252d961b9e.png)