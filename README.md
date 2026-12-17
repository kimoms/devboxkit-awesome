# DevBox Kit — 74 Browser-Local Developer Tools

[![Website](https://img.shields.io/badge/Website-devboxkit.dev-2563eb?style=flat-square)](https://devboxkit.dev)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Client--Side-16a34a?style=flat-square)](https://devboxkit.dev)
[![Offline](https://img.shields.io/badge/PWA-Offline%20Ready-7c3aed?style=flat-square)](https://devboxkit.dev)

**[DevBox Kit](https://devboxkit.dev)** is a fast, privacy-first developer toolbox where all **74 utilities run 100% locally in your browser** — zero server uploads, zero backend APIs, zero tracking cookies, and full offline PWA support.

Available in **7 languages**: [English](https://devboxkit.dev/) · [日本語](https://devboxkit.dev/ja/) · [Español](https://devboxkit.dev/es/) · [Deutsch](https://devboxkit.dev/de/) · [Français](https://devboxkit.dev/fr/) · [Português](https://devboxkit.dev/pt/) · [한국어](https://devboxkit.dev/ko/)

---

## Highlights

- **JSON & Codegen**: [Semantic JSON Diff](https://devboxkit.dev/tools/json-diff/), [JSON → TypeScript / Zod / Go / Rust / Pydantic](https://devboxkit.dev/tools/json-to-zod/), JSON Formatter & Tree Viewer, YAML / TOML / CSV converters
- **DevOps & Networking**: [Cron Parser (Local + UTC)](https://devboxkit.dev/tools/cron-parser/), [IPv4 CIDR / Subnet Calculator](https://devboxkit.dev/tools/cidr-calculator/), Linux Chmod Calculator, HTTP Status Lookup, cURL → Fetch / Python / Go / PHP, `.env` Secret Masker
- **Crypto & Security**: [JWT Decoder & Local HS256 Signer](https://devboxkit.dev/tools/jwt/), Bcrypt Hasher, WebCrypto CSPRNG Password/Key Generator, Self-Signed X.509 Certificate Generator
- **Files & Media**: Local XLSX, PDF, ZIP/TAR inspector, QR Code Encoder/Decoder, [Dummy Image & QR Generator](https://devboxkit.dev/ja/tools/image-generate/)
- **Built for Speed**: Astro 5 SSG + Tailwind v4 on Cloudflare Workers Static Assets (~1.2 kB gzipped homepage JS), lazy-loaded browser libraries (`pdf-lib`, `fflate`, `bcryptjs`, `jsqr`), `Cmd/Ctrl + K` command palette, dark mode, and offline PWA caching.

## Verify Zero Uploads

Open your browser's **DevTools → Network** tab before pasting any JWT, `.env`, or JSON payload on **[devboxkit.dev](https://devboxkit.dev)** — you will see zero outgoing API requests.
