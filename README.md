# bidama-sabi

sabi (錆): rust — Rust source from blue data: items as a tree, one renderer (escaping, indentation, identifier checks)

sabi (錆): a blue bidama: rust — Rust source from blue data

## Use

In a project's Bluefile:

```
source("bidama-sabi", "github:pleme-io/bidama-sabi", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("sabi", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/sabi/sabi.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/sabi` with its history.
