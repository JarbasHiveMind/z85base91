# z85base91
<!-- agent-hint
covers: what the library is, how to install it and one example
source: z85base91/__init__.py, z85base91/b91.py, z85base91/z85b.py, z85base91/z85p.py, src/
generated: no
verify: XDG_DATA_HOME=$(mktemp -d) XDG_CONFIG_HOME=$(mktemp -d) python3 -c 'import re,sys,json,subprocess as s; t=open(sys.argv[1]).read(); [json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)]; o=lambda c: s.run([sys.executable,"-c",c],capture_output=True,text=True,check=True).stdout; out=dict(re.findall(r"^```python\n(.*?)^```\n\n```text\n(.*?)^```",t,re.S|re.M)); got={c: "".join(l for l in o(c).splitlines(True) if " - OVOS - " not in l) for c in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)}; sys.exit(any(got[c]!=w for c,w in out.items()))' README.md
see: docs/index.md
-->

Encode bytes as Base91, Z85B or Z85P. For long inputs, each output is shorter than Base64 output. The codecs run in C where a library for the machine is in the package, and in Python elsewhere.

## Install

```bash
uv pip install --prerelease=allow z85base91
```

The package needs Python 3.10 or later and has no dependencies.

## Quickstart

```python
from z85base91 import B91, Z85B, Z85P

data = b"Hello, World!"
for codec in (B91, Z85B, Z85P):
    encoded = codec.encode(data)
    print(codec.__name__, encoded)
    assert codec.decode(encoded) == data
```

```text
B91 b'>OwJh>}AQ;r@@Y?F'
Z85B b'NV0&yj5f0s8pDnwx0'
Z85P b'\x03nm=QNz.92jz/PV8aPIGx'
```

The output of `Z85P` starts with a byte that is not printable. Read [Codecs](docs/codecs.md) before you choose one.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Overview](docs/index.md) | Which codec to use |
| [Codecs](docs/codecs.md) | Alphabets, formats, output length, calls and errors |
| [Implementation](docs/implementation.md) | C libraries, Python fallback, build, tests and limits |

## License

Apache 2.0.
