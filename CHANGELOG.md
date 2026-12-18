# Changelog

## 1.0.6

- Development and build dependencies moved to fixed releases: `brace-expansion` 5.1.6 (CVE-2026-102277), `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-118764, CVE-2026-140006).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 9).

## 1.0.3

- Reuse the maintained `@stackline/crc-32@1.0.0` alias for development validation. Published runtime remains self-contained.

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes to this independently maintained package are documented
here.

## 1.0.1 - 2026-09-05

- Publish through GitHub Actions with npm trusted publishing and provenance,
  using the exact tarball from a successful CI run after CodeQL passes.
- Reconcile the published tarball with fresh scoped and legacy-key alias
  consumers, registry signatures, provenance, and zero-dependency audits.
- Prevent Cloudflare email obfuscation from rewriting versioned npm commands.
- Refresh the public documentation and make release checks follow the package
  version. Run packed-consumer installs with normal lifecycle behavior.
- Preserve parser behavior, supported entry points, and zero runtime dependencies.

## 1.0.0 - 2026-09-01

- Preserve the callable CommonJS root, valid chunk outputs, `Buffer` and
  `Uint8Array` inputs, and the `IHDR`-first contract from
  `png-chunks-extract@1.0.0`.
- Add a native ESM default and TypeScript 3.9/current declarations.
- Validate every complete chunk envelope before payload allocation or copy.
- Enforce PNG's `2^31 - 1` chunk-length maximum.
- Implement dependency-free IEEE CRC-32 validation for every chunk, including
  zero-length `IEND`.
- Reject non-empty `IEND` and every truncated field deterministically.
- Add browser, differential, malformed, fuzz, stress, packed-consumer, alias,
  license, closure, SBOM, package, and release gates.
