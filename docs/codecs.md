# Codecs
<!-- agent-hint
covers: the alphabet, format, output length, calls and errors of each codec
source: z85base91/__init__.py, z85base91/b91.py, z85base91/z85b.py, z85base91/z85p.py, src/
generated: no
verify: XDG_DATA_HOME=$(mktemp -d) XDG_CONFIG_HOME=$(mktemp -d) python3 -c 'import re,sys,json,subprocess as s; t=open(sys.argv[1]).read(); [json.loads(b) for b in re.findall(r"^```json\n(.*?)^```",t,re.S|re.M)]; o=lambda c: s.run([sys.executable,"-c",c],capture_output=True,text=True,check=True).stdout; out=dict(re.findall(r"^```python\n(.*?)^```\n\n```text\n(.*?)^```",t,re.S|re.M)); got={c: "".join(l for l in o(c).splitlines(True) if " - OVOS - " not in l) for c in re.findall(r"^```python\n(.*?)^```",t,re.S|re.M)}; sys.exit(any(got[c]!=w for c,w in out.items()))' docs/codecs.md
see: implementation.md
-->

This page gives the format of each codec and what its calls accept and raise.

## Calls

```python
from z85base91 import B91, Z85B, Z85P

print(B91.encode(b"test"), B91.encode("test"))
print(B91.encode(b"\x00\x01\x02"))
print(Z85B.encode(b"Hello"))
print(Z85P.encode(b"A"))
print(Z85P.encode(b"ABCD"))
```

```text
b'fPNKd' b'fPNKd'
b':CQA'
b'NV0&yq1'
b'\x03k(Z(+'
b'\x00k%^}b'
```

Each class has `encode(data)` and `decode(encoded_data)`. Both accept `bytes` or `str` and return `bytes`. `encode` turns a `str` into UTF-8 first.

## Base91

`B91` uses 91 printable ASCII characters: `A`-`Z`, `a`-`z`, `0`-`9` and ``!#$%&()*+,./:;<=>?@[]^_`{|}~"``. It does not use the space, `-`, `'` or the backslash. The alphabet contains `"`, so a JSON string escapes it.

Each pair of characters holds 13 or 14 bits. The output is between about 1.14 times the input (all zero bytes) and 1.23 times (random bytes).

## Z85B

`Z85B` uses the 85 characters `0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-:+=^!/*?&<>()[]{}@%$#`. It reads 4 bytes as a little-endian number and writes 5 characters, lowest digit first. It cuts the characters that only hold padding. The output is not the same as ZeroMQ Z85.

## Z85P

`Z85P` uses the same characters with big-endian groups. The first byte of the output is the number of padding bytes, 0 to 3, as a raw byte value and not as a character.

## Errors

| Input to `decode` | `B91` | `Z85B` and `Z85P` with the C library |
| :--- | :--- | :--- |
| `str` with a character outside the alphabet | `ValueError` | `ValueError` |
| `bytes` with a character outside the alphabet | `ValueError`, but a zero byte ends the input silently | no error, wrong data |
| `str` form of `Z85P` output | | `ValueError` |

Check `bytes` input yourself before you give it to a Z85 decoder. See [issue 31](https://github.com/JarbasHiveMind/z85base91/issues/31). `Z85P.decode` needs the `bytes` form of its output.

## HiveMind

[hivemind-websocket-client](https://github.com/JarbasHiveMind/hivemind-websocket-client) uses these codecs for the `JSON-B91`, `JSON-Z85B` and `JSON-Z85P` encodings of messages encrypted with a `crypto_key`. A protocol v3 (Noise) session sends binary frames and uses none of them.

---
[Home](index.md) · [Implementation →](implementation.md)
