# FarjamPix Updates

This **public** repository hosts release metadata and downloadable update packages for FarjamPix.

The application source code remains in the separate private repository: https://github.com/FarjamIT/FarjamPix

## Security and publishing rules

- Never upload source code, project files, debug symbols, credentials, API keys, or private configuration here.
- Publish only the end-user Windows x86 self-contained update package and release notes.
- Each package must have a SHA-256 checksum. The updater must verify it before installation.
- Keep user data (settings, profiles, recent-file lists and personal documents) outside the application installation directory.
- Publish only after the private source repository has passed its Windows build and verification workflow.

## Update feed

The application will read latest.json from:

https://raw.githubusercontent.com/FarjamIT/FarjamPix-Updates/main/latest.json

The schema example is in latest.json.example. Do not create a live latest.json until a real, tested package and its checksum are available.

## Release layout

GitHub Releases will contain the end-user package (for example, FarjamPix-win-x86-v13.48.0.zip) and release notes. The feed will point to the exact release asset and include its SHA-256 checksum.

## Current status

The update repository is configured. No application package has been published yet, and the updater has not yet been enabled in the production application.
