# ori-releases

Release artifacts for [Ori](https://openrouter.ai/labs/ori), OpenRouter's CLI for working with projects you already have.

This is a distribution mirror, not the source. Ori is developed in a separate repository, and every file here is published by that repository's release workflow. Nothing is committed by hand, and there is no code to read: each release carries the compiled `ori` executables, the installer that fetches them, and the checksums that verify them.

## Install

```sh
curl -fsSL https://openrouter.ai/labs/ori/install.sh | bash
```

The installer picks the executable for your platform, verifies it against `SHA256SUMS`, and installs it to `~/.local/bin`. Set `ORI_INSTALL_DIR` to install somewhere else:

```sh
ORI_INSTALL_DIR=/usr/local/bin curl -fsSL https://openrouter.ai/labs/ori/install.sh | bash
```

Bun is not required. The executables are standalone.

Once installed, `ori update` moves you to the newest release.

## What each release contains

- `ori-darwin-arm64`, `ori-darwin-x64`, `ori-linux-arm64`, `ori-linux-x64`, and the `-musl` variants of the Linux builds: standalone `ori` executables.
- `install.sh`: the installer, also served from `https://openrouter.ai/labs/ori/install.sh`.
- `SHA256SUMS`: SHA-256 checksums for every asset in the release.
- `version`: the immutable version string for that build.
- `changelog.mdx`: the curated Ori release notes up to that build, rendered as the public docs changelog page.
- `telemetry-vocabulary.json`: the log messages, metric names, span names and attribute values that build can send, which OpenRouter's telemetry ingest allowlists.
- `launch-settings-catalog.json`: the launch settings that build reads from a managed machine's policy, which OpenRouter's Managed Machines page offers to workspace admins.
- `LICENSE` and `NOTICE`: the terms the assets ship under.

Releases are immutable. Each one is tagged `cli-<version>-<commit>` and is never rewritten, so a pinned tag keeps resolving to the same bytes. Stable releases are kept forever. Alpha (pre-release) releases are kept for 14 days and then deleted, except the current alpha and the one before it, so pin a stable rather than an alpha.

## Verify a download

The installer already checks the binary it downloads. To verify by hand, take the asset and `SHA256SUMS` from the same release and compare them:

```sh
base=https://github.com/OpenRouterLabs/ori-releases/releases/latest/download
asset=ori-linux-x64
curl -fsSLO "$base/$asset"
curl -fsSL "$base/SHA256SUMS" | awk -v name="$asset" '$2 == name' | sha256sum -c -
```

On macOS, swap the last command for `shasum -a 256 -c -` and use `ori-darwin-arm64`. Assets are not signed, so the checksums are the verification mechanism.

## Alpha channel

Prereleases are published here too, and stable installs never see them. Opt in per invocation:

```sh
ORI_CHANNEL=alpha curl -fsSL https://openrouter.ai/labs/ori/install.sh | bash
```

An existing install moves to alpha with `ori update --alpha` and back with `ori update --stable`. Both save the choice as `channel` in `~/.ori/config.json`, before the install starts, so later updates keep that channel even if this one fails, unless a higher-priority setting such as `ORI_CHANNEL` in the environment picks another. The alpha pointer is the `version-alpha` file on this repo's default branch, because the `openrouter.ai/labs/ori` proxy serves only the non-prerelease latest.

An alpha build checks and updates on alpha unless a setting chooses another channel. `ori --version` and `ori doctor` name the channel and where it comes from, even with the update check off, for example `stable, from ~/.ori/config.json`: remove `channel` from that file to return to alpha.

## Desktop app

This link always downloads the newest stable build of the macOS app:

`https://github.com/OpenRouterLabs/ori-releases/releases/latest/download/ori-desktop-darwin-arm64.dmg`

Swap `arm64` for `x64` on an Intel Mac. Each alpha release carries its own desktop app.

## Reporting a problem

Issues and discussions are turned off here. This repo carries release artifacts only, so there is nothing to triage against its contents.

- Bugs, install failures, and feedback go to [#ori in OpenRouter's Discord](https://discord.gg/openrouter).
- Security vulnerabilities go privately to [security@openrouter.ai](mailto:security@openrouter.ai) — see [SECURITY.md](SECURITY.md). Do not disclose them in Discord or any other public channel.

## License

Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

The grant covers everything distributed here: the manifests and version pointers committed to this repo, plus the release assets (`ori` binaries, `install.sh`, checksums, docs bundle). `ori` itself is Apache-2.0, so the same terms cover the source the binaries are built from wherever it is published. Third-party components bundled into the binaries stay under their own licenses.
