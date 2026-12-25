# xl-retry

Retries with exponential backoff and jitter for [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-retry/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-retry/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-retry
xl pkg install
```

## Usage

```xlang
from "std" import println, Result, String
from "github.com/hasirciogluhq/xl-retry" import Retry, defaultOptions

fn fetch(attempt: u32) -> Result<String, String> {
    if attempt < 3 { return Result.Err(String("connection refused")) }
    return Result.Ok(String("hello"))
}

@entry fn main() -> i32 {
    local tries = Retry(defaultOptions())
    while tries.next() {
        switch fetch(tries.attempt) {
            case Result.Ok(body) {
                println("{}", &body)
                return 0
            }
            case Result.Err(e) { println("try {}: {}", tries.attempt, &e) }
        }
    }
    return 1
}
```

`tries.next()` is true at once for the first try and after a wait for each further one, and false when the tries are used up.

When the work is a function of its own, `retry` is the loop:

```xlang
local body = retry(defaultOptions(), fetch)                                     // the first Ok, or the last Err
local once = retryIf(defaultOptions(), fetch, |e: *String| e.equals("busy"))    // stops at any other error
```

Both take plain functions and closures that capture nothing. Use the loop for everything else.

### Options

| Field | Default | Meaning |
|---|---|---|
| `attempts` | `5` | tries in all, the first one included; `0` for no limit |
| `baseMs` | `200` | the wait after the first try |
| `factor` | `2.0` | each wait is this many times the one before |
| `maxMs` | `30000` | no wait is longer |
| `jitter` | `Jitter.Full` | `None`: the full wait; `Equal`: half of it up to all of it; `Full`: nothing up to all of it |

Jitter keeps many clients that failed at the same moment from coming back at the same moment
([Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)).

### Without blocking the thread

`Retry`, `retry` and `retryIf` block the calling thread while they wait. `Backoff` only computes the waits, for a fiber or an event
loop that sleeps its own way:

```xlang
local waits = Backoff(options)
for ms in waits { ... }         // 200, 400, 800, 1600 with Jitter.None
waits.reset()                   // start over after a success
```

`Backoff(options, seed)` gives the same jitter in every run. `sleepMs(ms)` is the blocking sleep the others use.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
