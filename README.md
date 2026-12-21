# rattle-cron

Pure-Rattle **5-field & 6-field Cron expression parser** and leap-year-aware UTC schedule calculator for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`), powered by [`rattle-time`](https://github.com/PraxisGrove/rattle-time).

## Features

- **5-Field, 6-Field (Seconds), & `@` Nicknames** — Parses standard `min hour dom month dow`, second-resolution `sec min hour dom month dow`, and `@yearly`, `@annually`, `@monthly`, `@weekly`, `@daily`, `@midnight`, `@hourly`.
- **Full Field Syntax** — Supports `*`, `?`, ranges (`a-b`), stepped wildcards (`*/step`), stepped ranges (`a-b/step`), comma lists (`1,15,30`), case-insensitive month names (`JAN`–`DEC`), and weekday names (`SUN`–`SAT`, with both `0` and `7` normalized to Sunday).
- **Bitset Field-Jumping Next-Occurrence Search (`next_after`, `upcoming`)** — Evaluates Vixie Cron `dom`/`dow` union vs intersection semantics and jumps directly across non-matching months/days/hours/minutes in microseconds, handling leap years (including century boundaries like `2100`) accurately.

## Bazel Usage

```python
bazel_dep(name = "rattle_cron", version = "0.1.0")
git_override(
    module_name = "rattle_cron",
    remote = "https://github.com/PraxisGrove/rattle-cron.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
