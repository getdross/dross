# Yosr Dross

Public release archives for Yosr Dross (`dross`), the developer disk cleaner for macOS.

This repository holds compiled macOS archives. It does not contain the source.

v1.0.0 is macOS. The Homebrew formula installs the Apple Silicon archive on Apple Silicon and the Intel archive on Intel. Deletion moves files to the Trash unless permanent deletion is chosen explicitly. `dross ui` opens a local web view with the same ask-first cleans. Schema v3 `--json` / `--ndjson` is frozen for `1.x`. It covers JVM (Maven, Gradle) and .NET project artifacts, the `maven`, `gradle`, and `nuget` caches, Docker Desktop, OrbStack, Colima, and Podman (sized; safe leftovers pruned ask-first through each runtime's own CLI), Git repositories (`.git` size, ask-first `git gc` / LFS prune / worktree prune; read-only branch report), local AI model caches (Ollama, Hugging Face, LM Studio sized per model; Ollama and Hugging Face cleaned per model ask-first through each tool's own CLI), Xcode simulators, DeviceSupport, CoreSimulator caches, Homebrew, and Go module/build caches (sized per device, version, or cache; Shutdown simulators, DeviceSupport folders, and Go caches cleaned ask-first; Homebrew and CoreSimulator caches stay size-only), Python `dist` / `build` / `.pyinstaller` held back, and Conda `pkgs` sized size-only.

```sh
brew tap getdross/tap
brew trust getdross/tap
brew install dross
"$(brew --prefix)/bin/dross" --version
```

`brew trust` is required once on Homebrew 7. No GitHub login is required.

Website: <https://dross.yosr.ai>

| Mac | Archive |
| --- | --- |
| Apple Silicon | `dross-cli-aarch64-apple-darwin.tar.xz` |
| Intel | `dross-cli-x86_64-apple-darwin.tar.xz` |

Both files are on the [v1.0.0 release](https://github.com/getdross/dross/releases/tag/v1.0.0). Each archive includes the `LICENSE`.

License: [Yosr Dross License](https://dross.yosr.ai/trust/). Free to use; the source is private.

Bug reports: email (see the site).
