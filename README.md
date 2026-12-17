# tumig

Need overlap summary for cron schedules without pulling in a framework? tumig does that one job in plain TypeScript.

tumig: compact cron utility for overlap summary (typescript)


## Links

- [Releases](https://github.com/fehoz/tumig/releases) and [wiki](https://github.com/fehoz/tumig/wiki)

## Install

```sh
npm install github:fehoz/tumig
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tumig input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, quiet hours spanning midnight need wrap-around logic. Second, daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Some implementations accept seconds as a sixth field and others reject it.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides.

## Example report

```
tumig: expression 1: fix - quiet hours spanning midnight need wrap-around logic
tumig: expression 2: warn - daylight-saving transitions can skip or repeat a scheduled h
tumig: expression 3: warn - @reboot and other macros are not portable across schedulers
tumig: expression 4: fix - some implementations accept seconds as a sixth field and oth
tumig: expression 5: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
tumig: expression 6: fix - time zones must be explicit or the host clock decides
tumig: expression 7: ok - quiet hours spanning midnight need wrap-around logic
tumig: expression 8: ok - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
