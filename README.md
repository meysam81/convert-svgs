<h1 align="center">convert-svgs</h1>

<p align="center">
  <strong>Every site needs the same PNGs: favicon sizes, apple-touch-icon, Android icons, Open Graph and Twitter images. convert-svgs writes them all from your SVGs in one command, so a new logo is not an afternoon in an image editor.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/convert-svgs/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/convert-svgs/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/convert-svgs/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/convert-svgs?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/convert-svgs?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/convert-svgs"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://www.npmjs.com/package/convert-svgs"><img alt="npm version" src="https://img.shields.io/npm/v/convert-svgs?label=npm&logo=npm&style=flat-square"></a>
  <a href="https://www.npmjs.com/package/convert-svgs"><img alt="npm downloads per month" src="https://img.shields.io/npm/dm/convert-svgs?label=downloads&logo=npm&style=flat-square"></a>
</p>

Name your logo `favicon.svg` and your share images `og-image.svg` and `twitter-image.svg`.
convert-svgs finds SVGs by these conventional names and writes the PNG sizes browsers, phones and
social networks ask for, next to the SVG. Run it again when the logo changes.

## Quick start

```bash
npx convert-svgs ./public --verbose
```

Output for a folder holding `favicon.svg`, `og-image.svg` and `twitter-image.svg` (paths
shortened):

```text
Found 3 SVG file(s)
Created: /path/to/public/favicon-16x16.png (16x16)
Created: /path/to/public/favicon-32x32.png (32x32)
Created: /path/to/public/favicon-48x48.png (48x48)
Created: /path/to/public/favicon-64x64.png (64x64)
Created: /path/to/public/favicon-128x128.png (128x128)
Created: /path/to/public/favicon-256x256.png (256x256)
Created: /path/to/public/og-image.png (1200x630)
Created: /path/to/public/twitter-image.png (1200x600)
Generating 5 image(s) from fallbacks
Created: /path/to/public/favicon-16x16.png (16x16) [from favicon.svg]
Created: /path/to/public/favicon-32x32.png (32x32) [from favicon.svg]
Created: /path/to/public/apple-touch-icon.png (180x180) [from favicon.svg]
Created: /path/to/public/android-chrome-192x192.png (192x192) [from favicon.svg]
Created: /path/to/public/android-chrome-512x512.png (512x512) [from favicon.svg]
Conversion complete!
```

Without `--verbose` it prints nothing when it succeeds. Existing PNGs with the same names are
overwritten.

## Auto-detected files

File names are matched case-insensitively, in the directory you give and every folder below it.
Each PNG is written beside its SVG.

| Your SVG                     | PNGs written                                                              |
| ---------------------------- | ------------------------------------------------------------------------- |
| `favicon.svg`                | `favicon-16x16.png`, `-32x32`, `-48x48`, `-64x64`, `-128x128`, `-256x256` |
| `favicon-16x16.svg`          | `favicon-16x16.png` (16x16)                                               |
| `favicon-32x32.svg`          | `favicon-32x32.png` (32x32)                                               |
| `apple-touch-icon.svg`       | `apple-touch-icon.png` (180x180)                                          |
| `android-chrome-192x192.svg` | `android-chrome-192x192.png` (192x192)                                    |
| `android-chrome-512x512.svg` | `android-chrome-512x512.png` (512x512)                                    |
| `og-image.svg`               | `og-image.png` (1200x630)                                                 |
| `twitter-image.svg`          | `twitter-image.png` (1200x600)                                            |
| any other `.svg`             | a `.png` with the same name                                               |

Things to know:

- **Fallback from `favicon.svg`.** If the directory you passed holds a `favicon.svg`,
  `favicon-16x16`, `favicon-32x32`, `apple-touch-icon`, `android-chrome-192x192` and
  `android-chrome-512x512` are generated from it unless you provide their own SVG. The fallback
  only looks in the directory you passed, not in subfolders. `og-image` and `twitter-image` have
  no fallback.
- **Aspect ratio is kept.** The image is fitted inside the target size and the rest is
  transparent, so a square SVG named `og-image.svg` becomes a 1200x630 PNG with empty sides.
- **Other SVGs are rendered at 300 dpi**, not at their declared size: a 100 px wide SVG becomes a
  417 px wide PNG.

## CLI

```bash
convert-svgs [directory] [options]
```

| Option          | Meaning                                                                      |
| --------------- | ---------------------------------------------------------------------------- |
| `directory`     | Folder to scan. Defaults to the current directory.                           |
| `--depth=<n>`   | How many folder levels below `directory` to scan. Default: unlimited (`-1`). |
| `--verbose`     | Print each file written.                                                     |
| `-h, --help`    | Show help.                                                                   |
| `-v, --version` | Show the version.                                                            |

Write `--depth=1` with the equals sign: `--depth 1` is read as a directory named `1`. There is no
config file and no other option.

## Programmatic API

The package is ESM only: `import` works, while `require("convert-svgs")` throws
`ERR_PACKAGE_PATH_NOT_EXPORTED` (from CommonJS, use `await import("convert-svgs")`).

```javascript
import convert from "convert-svgs";

var svgFiles = await convert("./public", { depth: 2, verbose: true });
```

`convert(directory, { depth, verbose })` returns a promise for the list of SVG files it found, and
rejects if the directory does not exist. TypeScript types are included.

## Install

`npx` needs no install. To keep the command around:

```bash
npm install -g convert-svgs
```

Requires Node.js 18 or later (sharp, the image library it uses, needs 18.17). sharp ships native
binaries, which npm installs for your platform as part of the package, so there is nothing to
compile and no system libvips to set up. Do not install with optional dependencies turned off.

## Contributing and security

[CONTRIBUTING.md](CONTRIBUTING.md) covers the code and tests. Please report vulnerabilities
privately, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE).

---

If convert-svgs saved you a round trip through an image editor, a
[star](https://github.com/meysam81/convert-svgs) helps other people find it.
