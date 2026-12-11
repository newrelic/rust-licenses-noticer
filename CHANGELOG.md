# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Unreleased section should follow [Release Toolkit](https://github.com/newrelic/release-toolkit/blob/main/README.md).

## Unreleased

## v1.1.0 - 2026-12-11

### 🚀 Enhancements
- Install a pinned, prebuilt `cargo-deny` 0.22.3 in the action instead of compiling the latest release, so new `cargo-deny` releases no longer break it.

## v1.0.5 - 2026-12-10

### 🐞 Bug fixes
- Bump the Rust toolchain used by the action to 1.95.0, since the latest `cargo-deny` no longer installs with 1.94.1.

### ⛓️ Dependencies
- Updated rust crate clap to 4.6.10
- Updated rust crate thiserror to 2.0.21
- Updated rust crate serde to 1.0.229
- Updated rust crate serde_json to 1.0.157
- Updated rust crate tera to 2.4.0

## v1.0.4 - 2026-06-29

### 🐞 Bug fixes
- Use named arguments in template filters/tests and preserve dependency ordering for compatibility with `tera` v2.

### ⛓️ Dependencies
- Updated rust crate serde_json to 1.0.150
- Updated rust crate assert_fs to 1.1.4
- Updated rust crate tera to v2

## v1.0.3 - 2026-05-15

### ⛓️ Dependencies
- Updated rust crate assert_cmd to 2.2.2
- Updated rust crate clap to 4.6.1
