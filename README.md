# Password Generator

Client-side password generator. Single HTML file, zero dependencies, zero build steps.

**Live demo:** https://michaeltoxicus.github.io/password-generator/

## What it does
- Generates 1–200 passwords, length 4–40.
- Charsets: uppercase, lowercase, digits, custom special characters.
- Live entropy estimate for the current settings.
- Copy one / copy all via the Clipboard API, only on explicit click.

## Run locally
Open `index.html` in any modern browser. No server required.

## Entropy model
`H = L × log2(N)` bits per password, where `L` is length and `N` is the size of the
**deduplicated** charset. The estimate assumes uniform, independent character
selection; uniformity is ensured by rejection sampling (see below).
Note: the generator guarantees at least one character from each selected class
and shuffles positions. This policy constraint makes the displayed value an
upper-bound estimate; actual entropy is marginally lower.

## Why Web Crypto instead of Math.random
`Math.random` (V8: xorshift128+) is a fast PRNG whose internal state can be
recovered from a few outputs, making future "random" passwords predictable.
`crypto.getRandomValues` draws from the OS CSPRNG. Mapping to the charset uses
rejection sampling: values in the uneven tail of the 32-bit range are discarded
and redrawn, eliminating modulo bias.

## What it deliberately does NOT do
- **No network.** CSP `connect-src 'none'` makes the browser block any fetch/XHR/WebSocket.
- **No storage.** No localStorage, sessionStorage, IndexedDB or cookies; passwords exist only in the DOM until cleared.
- **No silent clipboard access.** Clipboard writes happen only on user click.

## Content Security Policy
Delivered via `<meta>`: `default-src 'none'`; `script-src 'unsafe-inline'`;
`style-src 'unsafe-inline'`; `img-src 'self' data:`; `connect-src 'none'`;
`base-uri 'none'`; `form-action 'none'`.
Trade-off: `'unsafe-inline'` is required by the single-file design; a hash-based
policy is a possible hardening step.

## License
MIT