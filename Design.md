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