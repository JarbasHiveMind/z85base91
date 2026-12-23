# AGENTS.md for `z85base91`

A library of three binary-to-text codecs: Base91, Z85B and Z85P. Each has a C
library for `x86_64`, `i386` and `aarch64`, and a Python version.
hivemind-websocket-client uses it. User docs start at `docs/index.md`.

## Map

- `z85base91/__init__.py`: loads the C libraries with `ctypes`.
- `z85base91/b91.py`, `z85b.py`, `z85p.py`: the Python versions.
- `z85base91/lib*-{x86_64,aarch64,i386}.so`: committed builds of `src/`.
- `src/`: C sources and `compile.sh`.
- `test/`: the tests. Do not make a second test folder.
- `z85base91/version.py`: written by the release workflow. Do not edit.
- `z85base91/bench.py`: a benchmark script. It needs modules that are not
  dependencies of this package.

## Set up and test

```bash
uv venv
uv pip install --python .venv/bin/python -e ".[test]"
.venv/bin/python -m pytest test -q
```

## Rules

- The output is a wire format. Keep the output for a given input the same in
  each release. The C and Python versions must give identical bytes. A different
  format needs a different codec name.
- A change to `src/*.c` needs new `.so` files for all three architectures. A
  build must not overwrite them by accident.
- `test/test_b91.py` checks each committed `libbase91-*.so` against the alphabet
  in `src/b91.c`. A library that differs from the source is a bad build. Rebuild it.
- The library has no runtime dependency. Keep it so.
- A regression test fails before the fix and passes after it.
- Work on a branch from `dev`. Open a draft pull request into `dev`.
- Use conventional commits. `feat:` is only for a feature that a user can see.
- Each pull request body starts with the AI disclosure line when an agent wrote it.
