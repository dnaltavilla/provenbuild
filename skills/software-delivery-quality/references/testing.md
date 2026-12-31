# Static analysis, reliable tests and performance

## Static analysis
Run the tools already in the project. They have different purposes:

| Tool | What it does |
|---|---|
| Formatter in check mode | Checks only the appearance of the code |
| Linter | Reports possible errors and bad habits |
| Type checker | Finds values used in the wrong way |
| Security scanner | Looks for known dangerous patterns |

Passing them does not show that the program works. Fix the reports or explain why they do not apply; do not switch off a rule to silence it.

## Reliable tests
A test that sometimes passes and sometimes does not hides the real bugs, because people get used to ignoring it.

- **Clock:** provide the date and time yourself. Also test midnight, daylight saving changes and different time zones, if they matter.
- **Waiting:** wait for the condition, with a time limit, not for a fixed number of seconds.
- **Network and services:** in unit tests use controlled stand-ins, including errors and slowness. Keep at least one separate test with the real service, because the stand-in repeats what you imagine.
- **Randomness:** fix the seed and write it in the result, so that an error can be repeated.
- **Independence:** every test prepares and cleans up its own data, and also passes alone or in a different order.
- **Unstable test:** look for the cause, which can be a real concurrency bug. Running it again until it passes is not a fix; if it has to be suspended, it appears in the report.

## Data transformations
For imports, conversions and exports:
- compare with expected results checked by hand, starting from real files made anonymous;
- check the round trip: exporting and importing again gives the same data, or the losses are expected and declared;
- count the items read, written and discarded, with the reason for discarding them;
- test accents, different alphabets, empty fields, duplicates, dates and numbers in local formats;
- repeat the conversion: same input, same result.

## Performance
Measure when the change concerns startup, lists, searches, video, network or continuous background work, and before an important version.

**What to measure**, choosing what the user perceives:
- startup time;
- time between the command and the visible result;
- processor and memory, at rest and in use;
- memory after prolonged use, to find out whether it keeps growing;
- behaviour with a lot of data and with quick commands in sequence.

**How to measure:**
1. The same machine, the same data and the same settings for the old version and the new one.
2. Several repetitions: report the typical value and the worst one, because occasional freezes disappear in the average.
3. The final program and data of realistic size. If the user's computer is less powerful, take that into account.
4. Compare with the previous version and with the goals of the project, not with universal values. Without an earlier measurement, this one becomes the reference.

If a value gets noticeably worse, find the cause or tell the user before delivery. Keep the measurements in the project.
