# JWT Decoder

**Decode JSON Web Token header, payload and expiry locally in your browser.**

[![Live](https://img.shields.io/badge/Live-jwt-decoder-0F766E?style=for-the-badge)](https://sarfaraz-ahmad-sa.github.io/jwt-decoder/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

JWTs are used for authentication and API authorization. This decoder Base64URL-decodes the header and payload into readable JSON and shows when the token expires. It does **not** verify the signature.

## Features

- Decode header and payload JSON
- Human-readable ISO and local expiry time
- Shows issued-at and not-before times when present
- Clear errors for malformed tokens
- 100% local — tokens never leave your device

## Live demo

**https://sarfaraz-ahmad-sa.github.io/jwt-decoder/**

## How to use

Paste a JWT (three dot-separated parts) into the box. The header and payload appear instantly. Signature verification is not performed.

## Privacy

- Runs entirely in your browser — nothing is uploaded to any server.
- No signup, no tracking scripts, no cookies.
- Works offline after the first load.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No build step, no dependencies.

## Run locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Related tools

- [SEEF Tools hub — 123 free browser tools](https://sarfaraz-ahmad-sa.github.io/seef-tools/)
- [OpenReportOps](https://github.com/sarfaraz-ahmad-sa/OpenReportOps) — reporting analysis toolkit with an MCP server
- [sql-server-health-kit](https://github.com/sarfaraz-ahmad-sa/sql-server-health-kit) · [mysql-health-kit](https://github.com/sarfaraz-ahmad-sa/mysql-health-kit)
- [env-doctor](https://github.com/sarfaraz-ahmad-sa/env-doctor) · [laravel-production-checklist](https://github.com/sarfaraz-ahmad-sa/laravel-production-checklist)

## License

[MIT](LICENSE) © Sarfaraz Ahmad
