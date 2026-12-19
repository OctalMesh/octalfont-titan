<!--suppress HtmlDeprecatedAttribute -->
<h1 align="center">Using Octal Titan</h1>

<div align="center">
  <h6>
    <a rel="noopener noreferrer" href="README.md">Documentation</a>
    ·
    <a rel="noopener noreferrer" href="../README.md">Readme</a>
  </h6>
</div>

Octal Titan is released under the [SIL Open Font License 1.1](../OFL.txt): you
may use it in any project, commercial or not, and embed it in documents and apps.

## Pick a way

| I want to                       | Do this                                                                                               |
|---------------------------------|-------------------------------------------------------------------------------------------------------|
| Use it on a website (bundler)   | `npm install @octalmesh/octal-titan` and import it                                                    |
| Use it on a website (no bundler)| Link the CSS from a CDN that mirrors npm (jsDelivr, unpkg)                                            |
| Install it on my computer       | Download `OctalTitan-vX.YYY.zip` from the latest release                                              |
| Build it myself                 | Follow the [Build Guide](https://github.com/octalmesh/octalfont/blob/release/docs/technical/build.md) |

## Website

```sh
npm install @octalmesh/octal-titan
```

```js
import "@octalmesh/octal-titan";           // every subset
import "@octalmesh/octal-titan/latin.css"; // or one script only
```

```css
body {
  font-family: "Octal Titan", ui-monospace, monospace;
}
```

What the package gives you:

| File                        | Loads                                      |
|-----------------------------|--------------------------------------------|
| `index.css`                 | all subsets of the default weight          |
| `latin.css`, `cyrillic.css` | one script                                 |
| `<weight>.css`              | one weight (Titan has only Regular, `400`) |

The generated `@font-face` rules set `font-display: swap`, so text stays visible
while the font loads, and carry a `unicode-range` per subset, so a browser
downloads the Cyrillic file only when a page contains Cyrillic text.

> [!TIP]
> Always end the stack with a generic `monospace`. Titan is monospaced, and the
> fallback keeps the layout close to the real thing while the font loads.

## Desktop

Unzip the release archive and install the files in `fonts/ttf` with your system
font manager. The archive also carries `OFL.txt` and `AUTHORS.txt`; keep them if
you redistribute the font.

## Verify a download

Release archives carry a build-provenance attestation:

```sh
gh attestation verify OctalTitan-vX.YYY.zip --repo octalmesh/octalfont-titan
```

## Good to know

- The font has one weight and no italic: the browser would invent bold and
  oblique styles, so avoid `font-weight: 700` and `font-style: italic` (or set
  `font-synthesis: none`).
- Glyphs in the private use area (`logo.belay`, `logo.commodore`, `logo.seagull`)
  are logos, not text; see [Accessibility](ACCESSIBILITY.md#private-use-logos).

#

<h6 align="center">
  Questions? Open an issue in <a href="https://github.com/octalmesh/octalfont-titan/issues">octalfont-titan</a>
</h6>
