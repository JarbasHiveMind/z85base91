# z85base91 documentation
<!-- agent-hint
covers: the reading order of the docs and the choice of codec
source: z85base91/__init__.py, z85base91/b91.py, z85base91/z85b.py, z85base91/z85p.py, src/
generated: no
verify: XDG_DATA_HOME=$(mktemp -d) XDG_CONFIG_HOME=$(mktemp -d) python3 -c 'import re,sys,json,subprocess as s; t=open(sys.argv[1]).read(); [json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)]; o=lambda c: s.run([sys.executable,"-c",c],capture_output=True,text=True,check=True).stdout; out=dict(re.findall(r"^```python\n(.*?)^```\n\n```text\n(.*?)^```",t,re.S|re.M)); got={c: "".join(l for l in o(c).splitlines(True) if " - OVOS - " not in l) for c in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)}; sys.exit(any(got[c]!=w for c,w in out.items()))' docs/index.md
see: codecs.md
-->

Send long binary data through a text channel with less overhead than Base64.

For random data, Base91 output is about 1.23 times the input, against 1.33 for Base64.

## Quickstart

```bash
uv pip install --prerelease=allow z85base91
```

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

## Which codec

| Codec | Output for `n` bytes | Text safe | Use it when |
| :--- | :--- | :--- | :--- |
| `B91` | about 1.14 to 1.23 × `n` for long inputs | yes, contains `"` | You need the shortest output. |
| `Z85B` | `n` + `n`/4, rounded up | yes | You need the Z85 characters and no padding. |
| `Z85P` | 1 + 5 × (`n`/4 rounded up) | no, first byte is binary | A peer expects this format. |

## Pages

| Page | What you get there |
| :--- | :--- |
| [Codecs](codecs.md) | Formats, calls and errors |
| [Implementation](implementation.md) | C libraries, fallback, build and limits |
