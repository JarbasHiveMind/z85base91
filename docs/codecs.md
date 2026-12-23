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

assert B91.encode("test") == B91.encode(b"test")
assert B91.decode(">OwJh>Io0Tv!lE") == b"Hello World"
assert len(Z85B.encode(b"Hello")) == 7    # 5 bytes + 2
assert Z85P.encode(b"") == b"\x00"
assert Z85P.encode(b"A")[0] == 3          # 3 padding bytes
assert len(Z85P.encode(b"ABCD")) == 6     # 1 + 5
```

Each class has `encode` and `decode`. Both take the data as the first argument. They accept `bytes` or `str` and return `bytes`. `encode` turns a `str` into UTF-8 first.

## Base91

`B91` uses 91 printable ASCII characters. They are `A`-`Z`, `a`-`z`, `0`-`9` and these symbols:

```text
!#$%&()*+,./:;<=>?@[]^_`{|}~"
```

The alphabet does not have the space, `-`, `'` or the backslash. It contains `"`, so a JSON string escapes it.

Each pair of characters holds 13 or 14 bits. For long inputs, the output is between about 1.14 and 1.23 times the input. An input where every byte has the value 0 gives about 1.14, and random bytes give about 1.23.

## Z85B

`Z85B` uses the 85 characters `0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-:+=^!/*?&<>()[]{}@%$#`. It reads 4 bytes as a little-endian number and writes 5 characters, lowest digit first. It cuts the characters that only hold padding. The output is not the same as ZeroMQ Z85.

## Z85P

`Z85P` uses the same characters with big-endian groups. The first byte of the output is the number of padding bytes, 0 to 3, as a raw byte value and not as a character.

## Errors

| Input to `decode` | C library | Python version |
| :--- | :--- | :--- |
| `B91`: a character outside the alphabet | `ValueError` | `ValueError` |
| `B91`: a zero byte or zero character | no error, the input ends there | `ValueError` |
| `Z85B`: `str` with a character outside the alphabet | `ValueError` | removes whitespace, then `ValueError` |
| `Z85B`: `bytes` with a character outside the alphabet | no error, `b''` or wrong data | removes whitespace, then `ValueError` |
| `Z85P`: `str` form of a valid output | `ValueError` | no error, correct data |
| `Z85P`: `str` with a character outside the alphabet after the first character | `ValueError` | `ValueError` or `KeyError` |
| `Z85P`: `bytes` with a character outside the alphabet after the first byte | no error, wrong data | `KeyError` |
| `Z85P`: `bytes` with a wrong length other than zero, or with a first byte above 4 | no error, `b''` | `ValueError` |
| `Z85P`: `str` of alphabet characters only, not empty | no error, `b''` | `ValueError` |
| `Z85P`: empty input | no error, `b''` | no error, `b''` |
| `Z85B`, and `Z85P` as `bytes`: a group of five valid characters with a value above 4294967295, such as `#####` | no error, wrong data | `struct.error` |

The first byte of `Z85P` output is not in the alphabet. With the C library, `Z85P.decode` raises `ValueError` for a `str` that has a character outside the alphabet in any position, the first one included. It thus takes the output only as `bytes`.

Check untrusted input yourself before you give it to a decoder. See [issue 31](https://github.com/JarbasHiveMind/z85base91/issues/31).

## HiveMind

The `hivemind-bus-client` package ([hivemind-websocket-client](https://github.com/JarbasHiveMind/hivemind-websocket-client)) depends on this package. It uses the codecs for the `JSON-B91`, `JSON-Z85B` and `JSON-Z85P` encodings of messages that a `crypto_key` encrypts. A protocol v3 (Noise) session sends binary frames and uses none of them.

## Origin

The codecs come from the `encodings` module of hivemind-websocket-client.

The Python `Z85B` code in `z85base91/z85b.py` is a derivative work of [a gist](https://gist.github.com/minrk/6357188?permalink_comment_id=2366506#gistcomment-2366506). Brian Granger and Min Ragan-Kelley hold its copyright. Its terms are those of the New BSD License.

---
[Home](index.md) · [Implementation →](implementation.md)
