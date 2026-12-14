# varn-demo-pkg

Template package for [Varn](https://github.com/varn-lang/varn). It shows the current project layout: a flat `vn.toml`, a `lib.vn` entry point, tests under `tests/` and tasks.

## Use it

Click **Use this template** on GitHub, or add it as a dependency:

```sh
vn pkg add demo carlos-burelo/varn-demo-pkg
```

```vn
import { greet, calculateMetrics } from "demo"

print(greet("Ana"))
print(calculateMetrics([2, 4, 6]).avg) // 4.0
```

## API

| Function | Description |
|---|---|
| `greet(name)` | Returns a greeting. |
| `writeDemoLog(filename, message)` | Appends a timestamped line; returns whether the file exists. Needs `fs.write`. |
| `readDemoLog(filename)` | Returns the file contents, or `"Log no existe"`. Needs `fs.read`. |
| `calculateMetrics(data)` | Returns `{ count, sum, avg }` for an `int[]`. |

## Develop

```sh
vn task check   # type-check and lint
vn test         # run tests/
vn fmt --check
```

Licensed under Apache-2.0.
