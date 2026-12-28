<!-- ship-request: {"bump": "patch", "reason": "fixes a bug without changing the API"} -->
## Unreleased (fix/strbytesmax-utf8-boundary)

### Fixed

- `Message.StrBytesMax` no longer decodes one rune past `maxNumRunes` when
  checking for valid UTF-8. Previously, invalid or incomplete UTF-8 bytes
  immediately after the limit caused the whole value to be encoded with
  `BinaryEncoder` (base64 by default) instead of logging the valid prefix as
  text (for example, `StrBytesMax("body", []byte("hello\xe2\x82"), 5)` logged
  `"aGVsb"` and now logs `"hello"`). Invalid UTF-8 within the limit is still
  encoded with `BinaryEncoder`.
