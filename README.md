# SuperCapture tagging add-on

Releases of the tagging add-on for [SuperCapture](https://supercapture.io): where the system has no on-device model (Windows, Linux, older macOS), it suggests tags for pictures on your own computer.

SuperCapture installs it from Settings › Library › AI Tagging and reads the newest release's `manifest.json`, which lists each file with its size and SHA-256; installed add-ons update to a new release within a day. There's no code here, only release files. Each release is tagged with the llama.cpp build it carries.

## What's in a release

- `llama-*-bin-*`: [llama.cpp](https://github.com/ggml-org/llama.cpp)'s own builds for each platform, unchanged. MIT License: `llama.cpp-LICENSE.txt`.
- `Qwen3.5-2B-*` and `Qwen3.5-0.8B-*`: [Qwen3.5](https://huggingface.co/Qwen) models as quantised by [Unsloth](https://huggingface.co/unsloth), unchanged. Apache License 2.0: `Qwen3.5-LICENSE.txt`.
- `manifest.json`: the files, for the installer.

Releases are first published as pre-releases for testing; SuperCapture only takes the latest full release.
