cat << 'EOF' > ~/Downloads/logo.svg
<svg width="80" height="80" viewBox="0 0 36 36" fill="none" xmlns="http://w3.org">
  <polygon points="18,3 33,31 3,31" stroke="#a78bfa" stroke-width="2.2" fill="#1e1b4b" stroke-linejoin="round"/>
  <path d="M9.5 22.5C12.2 18.5 15 16.8 18 16.8C21 16.8 23.8 18.5 26.5 22.5C23.8 26.2 21 27.8 18 27.8C15 27.8 12.2 26.2 9.5 22.5Z" stroke="#e4e4e7" stroke-width="1.8" fill="#09090b"/>
  <circle cx="18" cy="22.3" r="2.7" fill="#a78bfa"/>
</svg>
EOF

cat << 'EOF' > ~/Downloads/README.md
<div align="center">
  <img src="logo.svg" width="84" height="84" alt="APK Sniffer Logo" />
  <h1>APK SNIFFER v3.0</h1>
  <p><strong>Client-Side VR & Android Static Malware Auditor</strong></p>
  <p>
    <img src="https://shields.io" alt="Engine" />
    <img src="https://shields.io" alt="Privacy" />
    <img src="https://shields.io" alt="Target" />
  </p>
</div>

---

## Overview

**APK Sniffer** is a fast, zero-upload static security scanner built to audit Meta Quest VR mods, loaders, spoofers, and standard Android `.apk` packages before installation. All analysis runs locally in the user's browser—files are never uploaded to external servers.

## Core Capabilities

* **Recursive Archive Inspection:** Automatically unpacks and scans nested `.apk`, `.zip`, and `.jar` payloads hidden inside wrappers or installers.
* **Binary Manifest Decoding:** Extracts permissions (`INTERNET`, `RECEIVE_BOOT_COMPLETED`, `REQUEST_INSTALL_PACKAGES`, `RECORD_AUDIO`, etc.) and target package queries directly from compiled UTF-16LE `AndroidManifest.xml` files.
* **Stealer & Webhook Detection:** Scans DEX bytecode, native `.so` libraries, and JS/Shell scripts for Discord webhooks, Telegram bot APIs, clipboard monitors, and Oculus token paths (`com.oculus.ocms`).
* **RAT & Dropper Signatures:** Flags dynamic code loading (`DexClassLoader`), raw sockets (`ServerSocket`), Accessibility service abuse, and Device Admin wipe calls.
* **System Brick / Wiper Prevention:** Detects dangerous root commands (`rm -rf /data`, `dd if=`, `/data/build.prop`, and `ro.oculus.*` property overrides) that can break Horizon OS.
* **One-Click Discord Report:** Generates a formatted, copy-ready audit block with SHA-256 hashes, signer certificates, and a clear risk verdict.

## Verdict Classification

| Verdict Tag | Meaning |
| :--- | :--- |
| **`HIGH RISK - MALWARE/STEALER`** | Detected token-stealer, webhook logger, or RAT signatures combined with network access. Do not install. |
| **`SUSPICIOUS`** | Detected stealer or dynamic dropper signatures inside the archive without explicit `INTERNET` permission. |
| **`CAUTION - BRICK RISK`** | Modifies system partitions or `ro.oculus.*` properties; high risk of breaking Horizon OS or forcing a factory reset. |
| **`CLEAN MOD/INJECTOR`** | Free of malware and webhooks, but uses Root or Frida hooks (carries a ban risk on main Meta accounts). |
| **`CLEAN / SAFE`** | Audited bytecode, native libraries, and manifest with no malicious patterns or dangerous system hooks found. |

## Repository Structure

* `index.html` — Standalone browser-based scanner powered by JSZip and Web Crypto API (ready for GitHub Pages).
* `logo.svg` — Official vector emblem.
* `apk_audit.py` — Command-line Python 3 deep scanner with Base64 payload decoding.
EOF
