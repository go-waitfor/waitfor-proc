# waitfor-proc

Wait for a local process by executable name with [waitfor v2](https://github.com/go-waitfor/waitfor).

## Installation

Requires Go 1.26 or newer.

```sh
go get github.com/go-waitfor/waitfor-proc/v2
```

When upgrading from v1, use the `/v2` import path for both packages and check
the error from `waitfor.New`. Retry intervals take `time.Duration` values.

## Wait for a process

```go
package main

import (
	"context"
	"log"
	"time"

	"github.com/go-waitfor/waitfor-proc/v2"
	"github.com/go-waitfor/waitfor/v2"
)

func main() {
	runner, err := waitfor.New(proc.Use())
	if err != nil {
		log.Fatal(err)
	}

	err = runner.Test(
		context.Background(),
		[]string{"proc://node"},
		waitfor.WithAttempts(5),
		waitfor.WithInterval(500*time.Millisecond),
		waitfor.WithMaxElapsedTime(30*time.Second),
	)
	if err != nil {
		log.Fatal(err)
	}
}
```

## Readiness and errors

`proc.Use()` registers the `proc` scheme. Each attempt checks the operating
system's process list. The URL host must match the reported executable name
exactly, including any extension such as `proc://node.exe` on Windows.
A match confirms that a process exists. Check a service endpoint separately
if it also needs to accept requests.

Missing processes and process list errors cause the runner to retry within
the configured limits. Use `errors.Is(err, waitfor.ErrWait)` to identify
readiness failures and `errors.Is(err, context.Canceled)` to detect cancellation.

To perform one check directly, call `proc.New(u)` with a parsed `*url.URL`,
check the returned error and call `resource.Test(ctx)`. A nil URL returns an
error wrapping `waitfor.ErrInvalidArgument`.
