# Sybil OpenCode engine

This branch is Sybil's maintained fork of OpenCode. It preserves the upstream
agent runtime and TUI while exposing a branded `sybil code` entrypoint for the
Sybil control-plane CLI.

## Run from source

```sh
bun install --frozen-lockfile
packages/opencode/bin/sybil --help
packages/opencode/bin/sybil run \
  --model openrouter/openai/gpt-5.6-terra \
  "Describe the requested change"
```

`OPENROUTER_API_KEY` is read by the upstream provider implementation. The
credential stays in the local process and is never sent to the Sybil API.

The top-level `mt-sybil/apps/cli` package owns cloud authentication, durable
threads, runner and shard commands. Its `code` command delegates local coding
work to this fork so the upstream engine remains independently updateable.

## Syncing upstream

The `upstream` remote points to `anomalyco/opencode`; `origin` points to the
Sybil fork. Keep Sybil-specific changes on the `sybil` branch and periodically
rebase it onto `upstream/dev`.
