# Contributing to Quill

Thanks for looking. Quill is a small, native macOS dictation app, and outside help is welcome: bug fixes, tests, docs, and focused features.

## Quick start

You need macOS 14+ on Apple Silicon and a recent Xcode toolchain (Swift 5.9+).

```sh
git clone https://github.com/imtamiliniyan/quill.git
cd quill
swift build -c release
.build/release/quill --help
```

`swift build` gives you a working binary. To get a double-clickable `.app` and `.dmg`, use `./scripts/build-app.sh` (see the comments at the top of that script for the one-time signing setup). You do not need it for most changes.

The first build downloads several large dependencies (WhisperKit, FluidAudio, MLX), so expect it to take a while.

## Where things live

- `Sources/quill/Transcription/` : on-device speech-to-text (WhisperKit, Parakeet) and transcript cleanup
- `Sources/quill/Style/` : Auto Cleanup, grammar (Harper), local and BYOK rewriting, diffing
- `Sources/quill/Input/` : hotkey, activation modes, text injection
- `Sources/quill/UI/` : SwiftUI views and the menu bar
- `docs/architecture.md` : design notes and non-goals. Read it before proposing a big change.

## Ground rules

- **Audio and transcripts stay on the Mac.** Speech-to-text must never use the network. The only network path for dictation text is the opt-in bring-your-own-key cleanup. A change that breaks this will not be merged.
- **Keep it native and lean.** One Swift package, no sidecar processes, no bundled web runtime.
- **No GPL code.** Quill is MIT. Do not copy code from GPL projects. Independent implementations against public APIs are fine.
- **Keep PRs small and focused.** One fix or feature per PR, with a short description of what changed and why.
- **Match the surrounding code.** Same naming, same comment style, no drive-by reformatting.

## Finding something to work on

Look for issues labelled [good first issue](https://github.com/imtamiliniyan/quill/labels/good%20first%20issue) or [help wanted](https://github.com/imtamiliniyan/quill/labels/help%20wanted). If you want to take one, comment on it first so two people do not build the same thing.

For anything bigger than a small fix, open an issue to discuss it before writing code. The roadmap in `ROADMAP.md` lists ideas under consideration, and not all of them will be built.

## Opening a pull request

1. Fork the repo and branch from `main`.
2. Make sure `swift build -c release` passes.
3. Describe what you changed and how you checked it. For UI changes, include a screenshot.
4. Be patient. This is a one-person project and reviews can take a few days.

## Reporting bugs

Open an issue with your macOS version, Mac model, which transcription model you were using, and steps to reproduce. For security problems, see [.github/SECURITY.md](.github/SECURITY.md) instead of opening a public issue.

## License

By contributing, you agree your contribution is licensed under the [MIT License](LICENSE).
