# Packstring Scoop bucket

[![Tests](https://github.com/Packstring/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Packstring/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Packstring/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Packstring/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifest for [Packstring](https://github.com/Packstring/packstring-llama-swap-gui), a Windows GUI for llama-swap and llama.cpp that runs a different model on each GPU.

## Install

```pwsh
scoop bucket add packstring https://github.com/Packstring/scoop-bucket
scoop install packstring/packstring
```

Scoop adds a Packstring shortcut to the Start menu. Update with `scoop update packstring`.

The Windows build is not code-signed yet, so SmartScreen may warn the first time it runs. Scoop checks the download against the SHA-256 published with each [release](https://github.com/Packstring/packstring-llama-swap-gui/releases).

## How it stays current

The Excavator workflow checks for a new Packstring release every 4 hours and updates `bucket/packstring.json`, taking the hash from the release's `.sha256` file.

## Problems

Report problems with Packstring itself in the [main repository](https://github.com/Packstring/packstring-llama-swap-gui/issues). Use this repository's issues only for problems with the Scoop manifest, such as a hash mismatch.
