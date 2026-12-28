# UOR-MNIST

Draw a digit and the page reads it. One file, no server, no network requests after it opens.

## Key stats

| | |
|---|---|
| Accuracy | 99.42% of the 10,000 MNIST test images (58 wrong), measured once from raw pixels |
| Network | 11,720 weights of 4 bits, in a 6,422-byte file |
| Arithmetic | whole numbers only |
| Whole app | one file of about 165 KB, no server, no further requests |
| Speed | about 15 ms a digit in WebAssembly, on one Windows PC |
| Proofs | Lean's kernel proved 17 theorems about the model |

- The reader is written in LexLean. The starter and the drawing page are handwritten JavaScript.
- Accuracy and speed are measured, not proved.

## The name in the link

A link ending in `#blake3:…` names the exact app. The page starts the app only if its bytes have that name. This finds a damaged or swapped app. It cannot show that the page doing the check is honest, because whoever serves the page could change it.

Tested in Chromium 156 on Windows. An earlier copy, before a small change to the starter, was also tested in Firefox 142 and WebKit 26. Not tested on a phone.

## Licences and credits

Built on the work of the [UOR Foundation](https://github.com/UOR-Foundation), which publishes [LexLean](https://github.com/UOR-Foundation/lexlean) and Prism.

MIT or Apache-2.0. The page styles use tokens from [hologram-brand-kit](https://github.com/Hologram-Technologies/hologram-brand-kit) (MPL-2.0) and component anatomy after shadcn/ui (MIT).
