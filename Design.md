# Code Structure
nagini is laid out in a fairly simple manner. The top of the program is ran out of `main.go`, which is the entrypoint. All it does is call the root command to handle command-line input with `cmd.Execute()`:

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