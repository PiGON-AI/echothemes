# Security

Found something security- or privacy-relevant? Please email
**milo@echotools.dev** instead of opening a public issue. Reports that test
our promises are welcome and will be answered.

What EchoThemes promises, so you know what to test:

- **One kind of download, only when you say yes.** EchoThemes goes online only
  to download Milo's packs from EchoTools' own GitHub, after you press
  Download, and checks every file against a pinned SHA-256 before it plays.
  It has no telemetry or analytics code. Report a problem and Suggest an idea only open your
  browser, and nothing is sent until you press Submit.
- **It writes only its own files**: its own theme and icon files inside its
  extension folder, and its own storage folder. It never writes your color
  customizations, and it changes your color or file icon theme only when you
  pick one.
- **It never reads your code** or the contents of your files. It reads a
  name when you give it a look, the pictures you choose for folders, and the
  videos and music you add, only to play them.
- **Its pages fetch nothing.** The Gallery and Visual ASMR run under a
  security policy that allows nothing from the internet. Visual ASMR may read
  only the folders your videos and music are in.
- **Your own images are checked**: PNG, JPG, WebP or SVG only, up to 2 MB,
  kept with their SHA-256, and placed inside a picture that runs no script.

The complete list of what EchoThemes stores is
[DISCLOSURES.md](DISCLOSURES.md). If that page and the extension ever
disagree, that's a bug, and we'd like to hear about it.
