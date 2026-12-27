# UOR-MNIST

Draw a digit and the page reads it. One file, no server, no network requests after it opens.

- The reader is written in LexLean and uses whole numbers only.
- Its network reads 99.42% of the 10,000 MNIST test images (58 wrong), measured once.
- Lean's kernel proved 17 theorems about the model. Accuracy is measured, not proved.
- The starter and the drawing page are handwritten JavaScript.

## The name in the link

A link ending in `#blake3:…` names the exact app. The page starts the app only if its bytes have that name. This finds a damaged or swapped app. It cannot show that the page doing the check is honest, because whoever serves the page could change it.

Tested in Chromium 156 on Windows. An earlier copy, before a small change to the starter, was also tested in Firefox 142 and WebKit 26. Not tested on a phone.

## Licences and credits

Built on the work of the [UOR Foundation](https://github.com/UOR-Foundation), which publishes [LexLean](https://github.com/UOR-Foundation/lexlean) and Prism.

MIT or Apache-2.0. The page styles use tokens from [hologram-brand-kit](https://github.com/Hologram-Technologies/hologram-brand-kit) (MPL-2.0) and component anatomy after shadcn/ui (MIT).
