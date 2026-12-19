<!--suppress HtmlDeprecatedAttribute -->
<h1 align="center">Security Policy</h1>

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
    <a rel="noopener noreferrer" href="SUPPORT.md">Support</a>
    ·
    <a rel="noopener noreferrer" href="ACCESSIBILITY.md">Accessibility</a>
    ·
    <a rel="noopener noreferrer" href="https://github.com/octalmesh/octalfont/blob/release/docs/RELEASING.md">Releasing</a>
    ·
    <a rel="noopener noreferrer" href="../OFL.txt">License OFL</a>
  </h6>
</div>

## Reporting a Vulnerability

If you discover a security vulnerability, **do not open a public issue,
discussion, or pull request**.
Instead, report it privately:

- Email: <security@octalmesh.com> *(preferred)*
- Or contact a core organization [maintainer](https://github.com/nykonhrytsyshyn)
  directly

### Please include as much of the following information as possible:

- Description of the issue
- Affected component(s) or file(s)
- Repository and file paths involved
- Steps or conditions required to reproduce the issue
- Potential impact
- Suggested mitigation, if available

Incomplete reports are still welcome, but detailed reports allow faster and more
accurate triage.

### Security reports are accepted in:

- English
- Ukrainian
- Russian

## Response Timeline

We aim to follow this process:

- **Acknowledgement:** within 48 hours
- **Initial assessment:** within 5 business days
- **Fix & disclosure:** as soon as reasonably possible

Timelines may vary depending on severity and complexity.

## Scope

This policy applies to:

- The font files and sources in this repository (a malformed font that crashes or
  exploits a renderer is a security issue)
- The workflows and configuration in this repository
- Build artifacts published on GitHub Releases
- The `@octalmesh/octal-titan` package on npm

Font design issues (glyph shapes, metrics, missing glyphs) are not security
issues; please use the issue tracker. Vulnerabilities in the build tool or in the
shared workflows belong to the
[OctalFont security policy](https://github.com/octalmesh/octalfont/blob/release/docs/SECURITY.md).
Third-party services, renderers and dependencies follow their own security
policies.

#

<h6 align="center">Security research helps keep Octal Titan reliable and boring -
exactly how security should be</h6>
