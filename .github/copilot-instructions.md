# uYouEnhanced coding-agent instructions

## Repository purpose

uYouEnhanced is an iOS jailed tweak and YouTube IPA build project. It combines Objective-C, Logos, Makefiles, shell scripts, Python, and third-party Git submodules.

## Start here

- Read `Makefile` before changing tweak selection or build variables.
- Read `.github/workflows/buildapp.yml` before changing CI/build inputs or packaging.
- Use `README.md` for project context and `Scripts/README.md` for local analysis tools.
- Treat files under `Sources/` and the root `Makefile` as the primary project surface.

## Working rules

- Preserve the existing Objective-C, Logos, and Theos conventions.
- Use the smallest focused change; do not reformat unrelated files.
- Do not commit generated `.ipa`, `.deb`, `.dylib`, `packages/`, `tmp/`, or `.theos/` artifacts.
- Do not commit credentials, decrypted IPAs, private URLs, signing material, or device-specific identifiers.
- Keep third-party submodule revisions stable unless the task explicitly requires updating them.
- Do not edit vendored submodule content directly. Change the parent repository or commit the submodule update where the task explicitly requires it.
- Preserve compatibility with the jailed-build path and the iOS target declared in `Makefile`.
- Use ASCII by default in source unless an existing localization or identifier already requires Unicode.

## Build and validation

For source-only changes:

1. Initialize submodules with `git submodule update --init --recursive`.
2. Confirm Makefile variable and tweak-name changes with `make -n package THEOS_PACKAGE_SCHEME=rootless IPA=/tmp/YouTube.app`.
3. Run the narrowest existing script or workflow check that covers the changed code.

For packaging changes:

- Validate workflow syntax and inputs in `.github/workflows/buildapp.yml`.
- A full package build needs macOS, Theos, an iOS SDK, a decrypted YouTube IPA/app, and the external tweak submodules.
- Never claim an IPA build passed unless the actual packaging command completed.
- When changing `Makefile`, verify invalid tweak names still fail and default tweak selection remains coherent.

Before finalizing, inspect `git diff --stat` and `git diff --check`, and report unrun build checks explicitly.
