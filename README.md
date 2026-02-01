# myChef | IAM Utility Suite

Lightweight, browser-based IAM/SSO toolkit. Open [iam-utility.html](iam-utility.html) in a browser and start using the tools—everything runs locally.

## Why myChef?

Working with SAML, JWT, certificates, and OAuth flows is part of daily life for identity engineers. While online tools like jwt.io and SAML decoders are helpful, they often require uploading sensitive data. Collaborating across teams on authentication flows—testing DPoP tokens, validating PKCE pairs, verifying certificates—usually means sharing scripts or Postman configurations. **myChef** was built to solve this: a simple, self-contained, shareable local tool that handles the common authentication formats without leaving your browser.

Inspired by [CyberChef](https://gchq.github.io/CyberChef/), this tool brings the same philosophy of easy data manipulation—but focused entirely on identity and authentication workflows.

## Tools

- **Base64 Tools** — Encode/decode Base64 with auto SAML/JWT detection and formatting.
- **DPoP Generator** — Create DPoP JWTs with generated keys and custom claims.
- **JWT Inspector** — Decode JWT header/payload and show validity (iat/exp/nbf).
- **SAML Inspector** — Parse SAML XML, show issuer/attributes/status, and detect expiry.
- **Auth Code Builder** — Build OAuth 2.0 auth URLs with optional PKCE.
- **PKCE Generator** — Generate code verifier/challenge pairs.
- **Password Gen** — Create strong passwords with configurable character sets.
- **Cert Analyzer** — Parse X.509 PEM certs with fingerprints and metadata.
- **Unix Time Converter** — Convert timestamps ↔ readable dates.

## Features

- **Local-only** — No data leaves your browser.
- **Dark Mode** — Toggle anytime.
- **Copy-to-Clipboard** — One-click copy for outputs.
- **Fast** — Instant parsing and formatting.
- **Responsive** — Works on desktop and mobile.

## Screenshots
![alt text](image-3.png)
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
## Built With

Developed with [GitHub Copilot](https://github.com/features/copilot) — assisting in code generation, refinement, and implementation of cryptographic functions and parsing logic.
- **Copy-to-Clipboard** — One-click copy for outputs.
