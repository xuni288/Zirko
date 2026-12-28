# AGENTS.md — Zirko Repository Guide

## Repository Scope (Read First)

- **This GitHub repository distributes compiled Windows releases and design documentation only. Application source code is intentionally not published here.**
- Do **not** commit `.cs`, `.csproj`, `.ts`, `.vue`, `.py`, `.mjs`, `.cjs`, `.js` engine files, `.exe`, `.dll`, or release `.zip` archives into git.
  - Binaries belong **only** in GitHub Release assets (`Zirko-<version>-win-x64.zip`, `.zip.sha256`, `-files.sha256`).
  - `.gitignore` uses a strict allowlist (`/*` ignored by default); keep it that way. Before pushing, verify `git ls-files` contains only `.md`, `.svg`, `.png`, `.webp`, `.html`, `.ico`, `LICENSE` and plain license `.txt`/`.md` files inside `third_party/`.
- Keep local-only notes, user configuration directories, and scratch files outside version control. Never commit API keys, tokens, cookies, personal download paths, private gateway domains, or real user chat contents.

## Tracked Layout

```text
README.md                  # Primary Chinese README (GitHub landing page)
README.en.md               # English README mirror
DESIGN.md                  # Stitch 9-section design system spec (source of truth for UI visuals)
LICENSE                    # Zirko binary non-commercial license
THIRD_PARTY_NOTICES.md     # Full third-party notices and modification statements
third_party/               # License/notice text files for bundled third-party assets
docs/
  assets/                  # Adaptive README banners (WebP), design-system duo image, social-preview.png
  brand/                   # Brand sheet, mark.svg, favicon.svg, porcelain icon PNGs
  design/                  # preview.html and preview-dark.html (zero-CDN visual catalogs)
  screenshots/             # Real product screenshots in WebP (isolated demo data only)
```

## Editing Rules

1. **UI and brand changes** must follow `DESIGN.md` (Titanium Porcelain `#F3F5F8` / Titanium Obsidian `#101318`, celadon accent, inverted primary CTA, zero remote fonts/CDNs, no purple AI gradients or neon glow). Keep `preview.html` and `preview-dark.html` consistent with `DESIGN.md` tokens.
2. **Relative links and image dimensions**: every relative `src` / `href` in README files must exist inside the tracked tree. Prefer WebP for screenshots (`1400×880`) and state width/height or `width="100%"` so GitHub layout does not jump.
3. **Model names and privacy in public material**: do not write specific model version identifiers in README prose, screenshots or examples; use neutral labels (e.g. `通用模型`) or clean custom preset names. Scrub both visible text and input `placeholder` values (placeholders do not appear in `innerText`), plus local paths and non-public domains.
4. **Screenshots**: capture from an isolated demo profile (fake key or no key, demo workspace, clean chat titles). Visually inspect the final image after automated checks.
5. **README changes**: keep `README.md` and `README.en.md` in sync, and preserve the verbatim mandatory attribution block for `无限N代（dsh-infinite-gen-n）` (project name, author Minglink, repository URL, forum `https://openorigin.link/`) in both READMEs and release ZIP README.

## Release Process (Maintainers)

- Releases are tagged `vX.Y.Z` (current: `v2.0.0`) as **public non-draft, non-prerelease** GitHub Releases on branch `main`.
- Upload assets via `gh release create` / `gh release upload` (never commit ZIPs to git):
  - `Zirko-<ver>-win-x64.zip`
  - `Zirko-<ver>-win-x64.zip.sha256`
  - `Zirko-<ver>-win-x64-files.sha256`
- After publishing, verify via `gh release view` that assets are present and non-zero size, and re-download the ZIP to confirm SHA-256 matches the `.sha256` asset.
- Optional manual repo setting: GitHub `Settings → General → Social preview` can use `docs/assets/social-preview.png` (1280×640) — GitHub's public REST API does not set social preview images.
