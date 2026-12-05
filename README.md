# Story 1 · Preview

Password-gated static preview for GitHub Pages.

- The original HTML is not stored in this repository.
- `story.enc` contains only AES-256-GCM ciphertext (Base64-encoded).
- The password is not stored in this repository.
- The browser derives the decryption key locally with PBKDF2 and decrypts the page only after the visitor enters the password.
- `noindex` metadata discourages search indexing; `robots.txt` asks AI crawlers not to access the site and blocks crawlers from the encrypted payload.

This is an unlisted, password-gated preview, not private hosting. The encrypted payload is publicly downloadable; anyone who knows the password can view and copy the story after unlocking it. The original plaintext is not published in the repository.
