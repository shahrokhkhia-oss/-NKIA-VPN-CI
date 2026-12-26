# NKIA VPN CI

This public repository contains CI workflows only. The Android application source remains private in `shahrokhkhia-oss/NKIA-VPN`.

## Safety rules

- Workflows are manual-only (`workflow_dispatch`); there are no pull-request or push triggers.
- This repository must never contain Android source, native engine binaries, keystores, Base64 keystore data, or passwords.
- The signing preflight only validates the supplied release keystore and certificate fingerprint. It does not build an APK or publish a release.
- The private-source validation workflow runs focused JVM tests and signature-derived asset consistency checks. It does not assemble APKs, publish engines, create tags, or update the public version manifest.
- Keep the private source repository and its historical `apk-builds` branch unchanged except through reviewed pull requests.

## Required repository secrets

### Signing preflight

- `SIGNING_KEYSTORE_B64`: Base64 text of the release keystore.
- `SIGNING_PASSWORD`: the keystore password.

### Private-source validation

- `NKIA_SOURCE_READ_TOKEN`: a fine-grained GitHub token restricted to the single private repository `shahrokhkhia-oss/NKIA-VPN`, with **Contents: Read-only** and no write permissions. The workflow disables persisted checkout credentials.

Never paste any token, keystore bytes, Base64 value, or password into an issue, pull request, commit, or chat.

## Workflows

- **NKIA Signing Preflight** — validates the release keystore alias/password and approved SHA-256 certificate fingerprint; no source checkout or APK build.
- **NKIA private-source validation** — checks the private branch selected by `source_ref`, verifies that the signing pin, generated encrypted strings, and engine-lock fingerprint agree, then runs focused JVM tests. The default source branch is `ops/signing-preflight-20261226`.

A successful preflight is not production-release approval. The installed Android package and signing-certificate migration path must be verified separately before any production APK is built or released.
