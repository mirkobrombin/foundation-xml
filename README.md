# xml

An XML token reader for Foundation programs that reads documents exactly as Go's `encoding/xml`
does in its default strict mode: the same tokens, the same name space resolution and the same
error messages.

- `NewDecoder` takes the document as bytes. `Token` gives the next token: an element's start or
  end, character data with entities replaced and line ends made `\n`, a comment, a processing
  instruction or a directive.
- Element and attribute names carry their name space: the URL a prefix is bound to, or the
  prefix itself when nothing binds it. `xml:` names are in `http://www.w3.org/XML/1998/namespace`.
- `Token.Attribute` gives the value of the last attribute with a local name, the one
  `encoding/xml` stores in a field tagged with that name.
- `Skip` reads to the end of the element whose start was read last.
- A failure ends the stream: `Token` gives the message from then on. `Ended` tells a document that
  ended where it may from one that broke off, and `Depth` counts what is open, the measure
  `encoding/xml` refuses to decode a value past beyond 10000.
- A document that declares an encoding other than UTF-8 is refused. Bytes that are not UTF-8 are
  refused in text and attribute values; a comment, instruction or directive holding them comes
  with `Valid` false. A message that quotes such bytes shows U+FFFD in their place.

## Use

```
dependency xml ^0.1.0 registry foundation
```

```foundation
import std.bytes
import xml

fn rootName(document String) String {
    var reader = xml.NewDecoder(bytes.FromText(document))
    var reading = true
    while reading {
        const next = reader.Token() else {
            return ""
        }
        if next.IsStart() return next.Local
    }
    ""
}
```

## License

MIT OR Apache-2.0.
