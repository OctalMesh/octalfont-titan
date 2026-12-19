<!--suppress HtmlDeprecatedAttribute -->
<h1 align="center">Accessibility</h1>

<div align="center">
  <h6>
    <a rel="noopener noreferrer" href="README.md">Documentation</a>
    ·
    <a rel="noopener noreferrer" href="../README.md">Readme</a>
    ·
    <a rel="noopener noreferrer" href="CODE_OF_CONDUCT.md">Code of Conduct</a>
    ·
    <a rel="noopener noreferrer" href="CONTRIBUTING.md">Contributing</a>
    ·
    <a rel="noopener noreferrer" href="SECURITY.md">Security Policy</a>
    ·
    <a rel="noopener noreferrer" href="SUPPORT.md">Support</a>
    ·
    <a rel="noopener noreferrer" href="https://github.com/octalmesh/octalfont/blob/release/docs/ACCESSIBILITY.md">OctalFont Accessibility</a>
    ·
    <a rel="noopener noreferrer" href="../OFL.txt">License OFL</a>
  </h6>
</div>

A typeface cannot make a page accessible on its own, but it can make reading
easier or harder. This page says what Octal Titan does for readers, where it
falls short and how to use it so that it helps. The accessibility of the build
tool and the documentation is described in
[OctalFont](https://github.com/octalmesh/octalfont/blob/release/docs/ACCESSIBILITY.md).

## What Helps Readers

| Area                          | Details                                                                                                              |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Look-alike characters**     | `0` carries an inner mark, `I` has slabs and `l` has a foot, so `0 O`, `I l` and `1` are drawn apart (see the glyph table) |
| **Monospaced rhythm**         | Every glyph has the same advance (850 of 1000 units); columns, tables and code line up                               |
| **Generous x-height**         | x-height is 560 against a cap height of 700 (80 %), so lowercase stays readable at modest sizes                      |
| **Latin and Cyrillic**        | Covers `GF_Latin_Core` and `GF_Cyrillic_Plus`, about 50 languages, with composed accents                              |
| **Text stays visible**        | The web package uses `font-display: swap`; nothing is hidden while the font loads                                    |
| **Self-hosted, small files**  | WOFF2 split by script, no third-party requests; users on slow or private connections load only what a page needs     |
| **Open license**              | The OFL lets readers, schools and tools substitute, modify or embed the font; a user style sheet can always override it |

## Known Limitations

- **Display face.** Titan is built from straight strokes and sharp corners. It
  suits headings, interface labels, code and short text. For long continuous
  reading, prefer a text face; this is a design judgment, not the result of a
  readability study.
- **One weight, no italic.** There is no bold or italic for emphasis; do not
  rely on synthesized styles, and do not use weight alone to convey meaning.
- **Private-use logos.** <span id="private-use-logos"></span>The glyphs
  `logo.belay`, `logo.commodore` and `logo.seagull` (U+E000 to U+E002) are
  pictures. Screen readers cannot name them; give them a text alternative or an
  `aria-label`.
- **No formal testing.** The font has not been tested with readers who have
  dyslexia or low vision, and it has not been audited against any standard.

## Using the Font Accessibly

- Size text in `rem` or `em` so users can enlarge it, and test with 200 % zoom.
- Leave room for user text-spacing overrides (WCAG 1.4.12): no fixed heights and
  no clipped overflow around text set in Titan.
- Check contrast of the colors you choose (WCAG 1.4.3). The strokes are bold,
  but light gray on white still fails.
- Keep the generic `monospace` fallback so a failed font load changes the look,
  not the readability.
- Respect the user's choice: do not force the font with `!important`.

## Reporting Accessibility Issues

If a glyph is ambiguous, a script reads badly at small sizes, or the web package
causes a barrier, please tell us:

- [Open an issue](https://github.com/octalmesh/octalfont-titan/issues) with the
  text, size, browser or app, and operating system
- Or email <contact@octalmesh.com>

#

<h6 align="center">
  Accessibility is a big priority for the Octal families.<br />
  If you have ideas or feedback, please reach out.
</h6>
