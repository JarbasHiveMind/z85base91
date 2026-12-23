# Implementation
<!-- agent-hint
covers: how the library loads C code, how to build and test it, and its limits
source: z85base91/__init__.py, z85base91/b91.py, z85base91/z85b.py, z85base91/z85p.py, src/, src/compile.sh
generated: no
verify: XDG_DATA_HOME=$(mktemp -d) XDG_CONFIG_HOME=$(mktemp -d) python3 -c 'import re,sys,json,subprocess as s; t=open(sys.argv[1]).read(); [json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)]; o=lambda c: s.run([sys.executable,"-c",c],capture_output=True,text=True,check=True).stdout; out=dict(re.findall(r"^```python\n(.*?)^```\n\n```text\n(.*?)^```",t,re.S|re.M)); got={c: "".join(l for l in o(c).splitlines(True) if " - OVOS - " not in l) for c in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)}; sys.exit(any(got[c]!=w for c,w in out.items()))' docs/implementation.md
see: index.md
-->

This page is for a person who deploys or changes the library.

## C libraries and fallback

At import, each class loads its shared library with `ctypes`. The package has libraries for `x86_64`, `i386` (also `i686`) and `aarch64`, built for Linux. It has no library for 32-bit ARM, macOS or Windows. When a library does not load, the class is the Python version, and the import logs a warning:

```text
Z85P C library not available: ... Falling back to pure Python implementation.
```

The import calls `logging.basicConfig(level=logging.WARNING)`.

To see which version runs:

```python
from z85base91 import B91

print("C" if hasattr(B91, "lib") else "Python")
```

The two versions give the same `encode` output for the same input. Their `decode` calls differ on bad input and on the `str` form of `Z85P` output, as [Codecs](codecs.md#errors) shows.

Releases 0.0.4 to 0.0.6a8 have another `B91` alphabet in the `aarch64` and `i386` libraries. A peer with release 0.0.7a1 or later cannot decode all of that output. `hivemind-bus-client` accepts release 0.0.5, so install this package with `--prerelease=allow`.

## Speed and memory

With the C library, `B91.decode` gives its input bytes to C as they are. Every other call first builds a `ctypes` array from the input, one element for each byte. That step takes part of the time that the C code saves. Choose a codec for its output length or format, not for its speed.

The C paths of `B91` and `Z85P` do not free the result buffers that C allocates. A long-running process grows with each call ([issue 32](https://github.com/JarbasHiveMind/z85base91/issues/32)).

The script `z85base91/bench.py` takes its Python codecs from `hivemind_bus_client.encodings`. `hivemind-bus-client` 0.6.0a1 and later do not have that module, so the script stops at import. Release 0.4.4 has the module, but it gives back the classes of this package. The script then cannot compare C with Python ([issue 33](https://github.com/JarbasHiveMind/z85base91/issues/33)).

## Build the C libraries

The sources are `src/b91.c`, `src/z85b.c` and `src/z85p.c`. The package holds the built `.so` files, so an install compiles nothing. `src/compile.sh` builds them with `gcc` and cross compilers. Run it in `src/` and copy the Linux libraries for the three architectures into `z85base91/`. The script also has `armhf`, Windows and macOS build commands. The package does not load those files.

## Tests

```bash
git clone https://github.com/JarbasHiveMind/z85base91
cd z85base91
uv venv
uv pip install --python .venv/bin/python -e ".[test]"
.venv/bin/python -m pytest test -q
```

One test reads each committed Base91 library and checks that it has the alphabet of `src/b91.c`. Another compares the loaded Base91 C library with the Python code.

---
[← Codecs](codecs.md) · [Home](index.md)
