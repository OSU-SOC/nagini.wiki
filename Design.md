# Code Structure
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

Next, the root command is called. The `Execute()` function in root registeres the rootCmd and calls `rootCmd.Execute()`, which in turn acts as our actual main function.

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