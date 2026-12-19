<!--suppress HtmlDeprecatedAttribute -->
<h1 align="center">Contributing</h1>

<div align="center">
  <h6>
    <a rel="noopener noreferrer" href="README.md">Documentation</a>
    ·
    <a rel="noopener noreferrer" href="../README.md">Readme</a>
    ·
    <a rel="noopener noreferrer" href="CODE_OF_CONDUCT.md">Code of Conduct</a>
    ·
    <a rel="noopener noreferrer" href="SECURITY.md">Security Policy</a>
    ·
    <a rel="noopener noreferrer" href="SUPPORT.md">Support</a>
    ·
    <a rel="noopener noreferrer" href="ACCESSIBILITY.md">Accessibility</a>
    ·
    <a rel="noopener noreferrer" href="https://github.com/octalmesh/octalfont/blob/release/docs/RELEASING.md">Releasing</a>
    ·
    <a rel="noopener noreferrer" href="../OFL.txt">License OFL</a>
  </h6>
</div>

Thank you for your interest in **Octal Titan**.

This repository is maintained and developed by the OctalMesh design team.
Octal Titan is a curated typeface. Core design decisions, including glyph
shapes, metrics, proportions, and stylistic direction are managed internally
to preserve consistency and long-term vision.

The build tool and the rules shared by all Octal families live in
[OctalFont](https://github.com/octalmesh/octalfont); this page covers what is
specific to this font.

## Code of Conduct

All contributors are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).<br />
Please be respectful, constructive, and professional in all interactions.

## Getting Started

With [Git](https://git-scm.com) and [uv](https://docs.astral.sh/uv/getting-started/installation/) installed
(on macOS and Linux the compiler also needs cairo):

```sh
git clone https://github.com/octalmesh/octalfont-titan
cd octalfont-titan
uv venv --python 3.12
uv pip install -r requirements.txt       # the pinned version of the build tool
uv run octalfont check --missing         # legal files, metrics, glyph coverage
uv run octalfont build                   # sources/ -> fonts/
```

The [Build Guide](https://github.com/octalmesh/octalfont/blob/release/docs/technical/build.md)
describes every command.

## How to Contribute

You can contribute in the following ways:

### 🐞 Reporting Bugs

Bug reports help improve quality and reliability of the font.

When opening an issue, please include:

- A clear and descriptive title
- Steps to reproduce the issue (if applicable)
- Expected and actual behavior
- Environment details (OS, application, browser, font version)
- Screenshots, font samples, or specimen images when relevant, with the code
  points of the glyphs concerned

Please search existing issues before opening a new one.<br />
Well-documented reports help us act faster and more accurately.

### 💡 Suggesting Improvements

Suggestions are welcome, especially when they improve quality or usability.

Please provide:

- A clear description of the problem or limitation
- Why the change would be beneficial
- Context or examples where the issue appears

Note that suggestions related to design direction may be discussed but are
not guaranteed to be accepted.

### 🔧 Submitting Pull Requests

1. Fork the repository
2. Create a new branch from the default branch
3. Make your changes, following existing style and conventions
4. Commit with clear, meaningful messages
5. Push your branch and open a pull request

Pull requests related to the font design itself (drawings in `sources/ai` and
`sources/svg`, metrics, spacing) may be closed without review unless explicitly
requested by the OctalMesh team.

Pull requests related to documentation, translations, workflows or configuration
may be considered if they:

- Are clearly scoped
- Follow existing project structure and conventions
- Do not alter the visual or stylistic output of the font

Please ensure that:

- `uv run octalfont check` has no `FAIL` and `uv run octalfont build` succeeds
- `sources/` is regenerated and committed (`uv run octalfont sources`); CI fails
  when the generated files are stale
- A **changeset** is included: run `uv run octalfont release add` (or
  `uv run octalfont release add --empty` for docs and CI-only changes). Do not
  edit `version` in `sources/font.yaml` or `CHANGELOG.md` by hand, see
  [RELEASING.md](https://github.com/octalmesh/octalfont/blob/release/docs/RELEASING.md)
- The pull request title follows `type(scope): summary`, for example
  `docs(usage): explain the Cyrillic subset` (types: `feat`, `fix`, `docs`,
  `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`)
- Changes are focused and not overly broad
- Related issues are referenced where relevant (`Closes #123`)

## What we *do not* accept

At this time, we do not accept:

- Pull requests introducing new glyphs, font styles, or design changes
- Stylistic redesigns or alternative interpretations of the typeface
- Automated, bulk-generated, or speculative modifications

This policy helps keep the font cohesive, intentional, and maintainable over
time.

## Review Process

- Maintainers may request changes or clarification
- Reviews focus on correctness, clarity, and maintainability
- Approval does not guarantee immediate merge

All decisions are made in the interest of long-term project quality and design
consistency.

## Licensing

- The font files and their sources in this repository are licensed under the SIL
  Open Font License (OFL), see [OFL.txt](../OFL.txt)
- The build tool is a separate project, licensed under the MIT License in
  [OctalFont](https://github.com/octalmesh/octalfont)

By contributing, you agree that your contribution will be licensed under the
same license applicable to the part of the project you are contributing to.

#

<h6 align="center">
  Thank you for helping improve Octal Titan ❤️<br />
  Even the strictest typography benefits from precise feedback.
</h6>
