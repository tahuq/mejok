# mejok

mejok exists because organizer guard on calendar files kept going wrong in our scripts.

Organizer guard checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about organizer guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/mejok/releases) and [wiki](https://github.com/tahuq/mejok/wiki)

## The problem

What goes wrong in practice: UID collisions make clients merge unrelated events; and separately, all-day events use DATE values, not midnight date-times.

## Quick start

```sh
npx mejok sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.
- VTIMEZONE blocks can disagree with the current IANA rules.

## Setup

```sh
npm install github:tahuq/mejok
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

UID collisions make clients merge unrelated events. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. VTIMEZONE blocks can disagree with the current IANA rules. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[OK] mejok event=1 UID collisions make clients merge unrelated events
[FIXABLE] mejok event=2 all-day events use DATE values, not midnight date-times
[WARN] mejok event=3 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] mejok event=4 lines longer than 75 octets must be folded
[OK] mejok event=5 VTIMEZONE blocks can disagree with the current IANA rules
[OK] mejok event=6 recurrence rules with time zones expand differently across D
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mejok only handles organizer guard for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
