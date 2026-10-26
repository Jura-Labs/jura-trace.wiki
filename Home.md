# Jura Trace

Jura Trace is a desktop application for checking images and protecting your own. It looks at a still image for signs of editing, AI generation or tampered provenance, and it can add signed Content Credentials to files you own. The checks run on your own computer: your files are not uploaded anywhere.

Jura Trace is made by [Jura Labs Community Interest Company](https://juralabs.org) (UK CIC no. 17117467). It is free and open source under AGPL-3.0-or-later, and is built on the [C2PA open standard](https://c2pa.org) for content provenance.

The current release is **1.2.0** (20 October 2026), for macOS, Windows and Linux.

## Why this wiki exists

The help pages inside the app explain every check, how the score is worked out, and the limits of each. Those pages are only visible after installation. This wiki repeats the parts that matter most to people deciding whether to use Jura Trace (journalists, funders, partner organisations and researchers), so they can read the method before installing anything.

## Who it is for

Jura Trace is built for three overlapping groups. Cultural institutions, archives and news organisations use it to check the provenance of images before publication or accession, and to protect their own assets with Content Credentials. Independent journalists and researchers use it in open-source investigations. Developers can read the code, reproduce every calculation, run checks from the command line or the local API, and contribute improvements. None of this needs specialist forensic knowledge to get started.

## Your files stay on your computer

Every check runs on your device, and no image, metadata or result is sent to a server. There is no account and no telemetry. The app works offline once installed.

Jura Trace makes a small number of network calls. Each one is either something you asked for or something you can turn off:

- **Update check.** Once a day at startup, and when you press Check for Updates. The server counts checks as a daily total and records nothing about you or your device. Enhanced network mode only.
- **Timestamp when you sign.** Signing can add a trusted time by sending a hash of the signature (not the file) to a timestamp service. In Standard network mode the app asks you first.
- **A URL you give it.** Checking an image by URL fetches that address, and Watched Locations fetch the pages you register.
- **Weather lookup.** One check compares historical weather for the time and place an image claims. Enhanced network mode only.

Enhanced is the default. Standard network mode, in Settings, Network Access, turns off the calls that happen without you asking.

## New in 1.2.0

- **Command line.** Every installer now includes `jura`, a command-line client: check one file or a whole folder, add Content Credentials, and use exit codes in scripts. See [CLI quick start](https://github.com/Jura-Labs/jura-trace-dev/blob/main/docs/CLI_QUICKSTART.md).
- **Local API.** A REST API on your own computer (`127.0.0.1:8300`), with keys made in Settings, API Keys, and `jura-trace-api` to run it without the window. A Linux server download runs it on machines with no desktop. See [API reference](https://github.com/Jura-Labs/jura-trace-dev/blob/main/docs/API_WRAPPER.md).
- **Verification Record.** A signed record of the checks run on a file, saved as a ZIP, which someone else can check is unaltered with OpenSSL, without Jura Trace.
- **Smaller and faster.** Downloads are a quarter to a third smaller, and on Windows the app is ready in seconds rather than half a minute.

The command line and API are part of the free Community edition. The full list of changes is in the [changelog](https://github.com/Jura-Labs/jura-trace-dev/blob/main/CHANGELOG.md).

## Key facts

| | |
|---|---|
| Current release | 1.2.0, 20 October 2026 |
| Licence | AGPL-3.0-or-later |
| Cite as | Griffiths, P. (2026). *Jura Trace* (1.2.0). Zenodo. [10.5281/zenodo.23674914](https://doi.org/10.5281/zenodo.23674914) (all versions) |
| Developer | Jura Labs CIC (UK, Companies House 17117467) |
| C2PA conformance | Awarded Validator Conformant status on 6 May 2026, against C2PA specification 2.2, for JPEG, PNG, TIFF and WebP (record ID `019d8d83-ed1c-787c-920c-8fad67b55cbe`) |
| CAI membership | Content Authenticity Initiative member since 28 May 2026 |
| Forensic checks | 13: 10 that run automatically (depending on the mode) and 3 you can run on demand |
| AI detection false-positive rate | GBM v4: 4.54% / UnivFD v10onnx: 3.87% (on a held-out test set) |
| Platforms | macOS (Apple Silicon), Windows (x64), Linux (x86_64: AppImage, .deb, and a server download without a desktop) |
| Updates | The app checks once a day and installs a new version when you say so |
| Network | Checks run on your computer; the network calls are listed above |

## Pages in this wiki

- [[Methodology]]: how the trust score is worked out, every check explained, and known limitations.
- [[Format-Support|Format Support]]: which file types can be checked and signed, and what each one receives.
- [[Glossary]]: plain-language definitions of the terms used in the app and this wiki.

The app's help also has pages on model cards, compliance, continuity and how it works. These are not yet repeated here.

## Download and install

Installers for macOS (Apple Silicon), Windows (x64) and Linux (x86_64) are at [juralabs.org/download](https://juralabs.org/download). Each release, with checksums and model cards, is also on [GitHub](https://github.com/Jura-Labs/jura-trace/releases).

## Source code

The source code is at [github.com/Jura-Labs/jura-trace-dev](https://github.com/Jura-Labs/jura-trace-dev). Installers are published from [github.com/Jura-Labs/jura-trace](https://github.com/Jura-Labs/jura-trace). The earlier Codeberg repository is archived.

## Support

Questions, bug reports and accessibility feedback: [hello@juralabs.org](mailto:hello@juralabs.org)

## Donate

Jura Trace is built by a one-person CIC with no venture funding. If it is useful to you, donations help keep it going: [buy.stripe.com/cNibJ19g473m3v1cj88og00](https://buy.stripe.com/cNibJ19g473m3v1cj88og00)

---

*Last updated 2026-10-26 for Jura Trace 1.2.0.*
