# go-tui-slim

A Go library for Linux programs that ask a person for things on a terminal -
secrets among them. It gives a full-screen interface that redraws only what
changed, a ready-made control panel, questions that work on a terminal or
from a pipe, a terminal that is always given back as it was, and secrets
kept out of swap, core files and Go strings. It uses the standard library and
`golang.org/x/sys` alone.

It is for developers of command-line tools that run as root, take PINs or
passwords, and must not leave a broken terminal or a secret in memory behind.

## How it fits

go-tui-slim is one part of [tpm2-trust](https://github.com/tpm2-trust) and
owned by none of its projects: [kira](https://github.com/tpm2-trust/kira)
uses it for `kira control`, [kira-vault](https://github.com/tpm2-trust/kira-vault)
for its control panel, and [aSSH](https://github.com/tpm2-trust/assh) for
the process lock before a PIN is read. It knows nothing of them: they pass
their own texts, steps and buffers.

## Packages

| Package | What it does |
|---|---|
| `tui` | the full screen: raw keys, the alternate screen, frames redrawn row by row, text measured in terminal cells |
| `panel` | a control panel on it: sections, their steps, each step's detail, the keys; the program supplies the content and runs the steps |
| `prompt` | questions: a line, yes/no, a menu, a password read into a buffer the caller wipes |
| `termguard` | a terminal's settings changed and restored on return and before a signal ends the process |
| `secret` | secrets in memory: the process locked out of swap and not dumpable, locked buffers, wiping |

Status: used by the projects above. Every exported function has a test;
terminal behaviour is tested on a pty. There are no releases or tags yet,
and no backwards compatibility: one API, the current.

## Requirements and install

- Go 1.26 or later, Linux.
- `secret.LockProcess` needs `CAP_IPC_LOCK` or an unlimited `RLIMIT_MEMLOCK`
  (see Security notes).

```
go get github.com/tpm2-trust/go-tui-slim
```

## Quick start

Ask for a name and a PIN, the PIN into locked memory (`prompt`, `secret`):

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/tpm2-trust/go-tui-slim/prompt"
	"github.com/tpm2-trust/go-tui-slim/secret"
)

func main() {
	// First thing: keep the process out of swap and core files.
	if err := secret.LockProcess(); err != nil {
		log.Fatal(err)
	}

	p := prompt.New(os.Stdin, os.Stdout)
	p.SecretBuffer = func() []byte {
		b, err := secret.LockedBuffer(prompt.MaxSecret)
		if err != nil {
			log.Fatal(err)
		}
		return b
	}

	name, err := p.Input("Name", "What the machine is called", "", nil)
	if err != nil {
		log.Fatal(err)
	}
	pin, err := p.Password("PIN", "", nil) // a []byte in the locked buffer
	if err != nil {
		log.Fatal(err)
	}
	defer secret.Wipe(pin)

	fmt.Printf("%s: a PIN of %d bytes\n", name, len(pin))
}
```

A full screen that reads keys (`tui`):

```go
package main

import (
	"log"
	"os"

	"github.com/tpm2-trust/go-tui-slim/tui"
)

func main() {
	t := tui.Open(os.Stdin, os.Stdout)
	if err := t.Enter(); err != nil { // alternate screen, raw keys
		log.Fatal(err)
	}
	defer t.Leave() // given back on a signal too

	cols, _, _ := t.Size()
	s := tui.NewScreen(os.Stdout, tui.Colour(), tui.GlyphsFor(tui.UTF8Locale()))
	s.Draw([]string{tui.Fit("Hello - press any key", cols, "…")}, cols)
	tui.NewReader(t.FD()).Read(-1) // wait for a key
}
```

A control panel: the program is a `panel.Source` (`panel`):

```go
package main

import (
	"log"
	"os"

	"github.com/tpm2-trust/go-tui-slim/panel"
)

// machine is the program's model: what the panel shows and runs.
type machine struct{}

func (machine) Header(loading bool) string { return "My machine" }
func (machine) Checking() bool             { return false }
func (machine) Sections(loading bool) []panel.Section {
	return []panel.Section{{
		Key: "net", Title: "Network",
		Steps: []panel.Step{{Title: "Show addresses", Explain: "Lists the addresses", Command: "ip addr", Runnable: true}},
	}}
}
func (machine) Collect() <-chan func() {
	ch := make(chan func())
	close(ch) // nothing to find out in the background
	return ch
}
func (machine) Run(section, step int) { /* the screen is given back here */ }

func main() {
	if err := panel.Run(machine{}, panel.Config{In: os.Stdin, Help: "arrows, Enter, q"}); err != nil {
		log.Fatal(err)
	}
}
```

Change the terminal and have it given back (`termguard`):

```go
package main

import (
	"log"
	"os"

	"github.com/tpm2-trust/go-tui-slim/termguard"
	"golang.org/x/sys/unix"
)

func main() {
	// Echo off; restored on return and before a signal ends the process.
	restore, err := termguard.Hold{
		Change: func(t *unix.Termios) { t.Lflag &^= unix.ECHO },
		Flush:  true,
	}.Take(int(os.Stdin.Fd()))
	if err != nil {
		log.Fatal(err)
	}
	defer restore()
	// ... read what must not be echoed
}
```

## Security notes

- **A secret is never a Go string.** `Password` returns a `[]byte` - the
  buffer it read into, no copy - and the caller wipes it (`secret.Wipe`).
- Call `secret.LockProcess` first. It needs `CAP_IPC_LOCK` or an unlimited
  `RLIMIT_MEMLOCK` (`LimitMEMLOCK=infinity`, `--ulimit memlock=-1`); under a
  finite limit without the capability it refuses rather than let the Go
  runtime die later. The process is made not dumpable either way.
- `termguard` drops unread input when it gives the terminal back (`Flush`),
  so what was typed for a secret does not reach the shell.

## Documentation

- [docs/PACKAGES.md](docs/PACKAGES.md) - each package in detail: the
  screen's text functions, the panel's layout and `Source`, how prompts read
  on a terminal and from a pipe, the locked memory.
- [docs/TESTING.md](docs/TESTING.md) - running the tests, and the privileged
  one.
- `go doc github.com/tpm2-trust/go-tui-slim/<package>` - the API reference.

## Contributing and testing

`GOWORK=off go test -count=1 ./...`; the rules for changes are in
[AGENTS.md](AGENTS.md), the tests in [docs/TESTING.md](docs/TESTING.md).

## Licence

BSD 3-Clause, see [LICENSE](LICENSE).
