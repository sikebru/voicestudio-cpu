# VoiceStudio CPU image

This repository builds a CPU-only Docker image from the upstream
[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) source.
The upstream repository is checked out at build time and is never modified.

## Build

Open **Actions → Build CPU-only VoiceStudio image → Run workflow**.
The workflow publishes to:

`ghcr.io/sikebru/voicestudio-cpu:latest`

The first build can take a while. The image is expected to be large even with
CPU-only PyTorch because VoiceStudio includes a substantial Python/audio stack.
This changes PyTorch and removes the CUDA/cuDNN base dependency; it does not
make inference fast on a 4-vCPU machine.

## Runtime

Use a private network / HTTPS reverse proxy and a strong `OMNIVOICE_API_KEY`.
Do not expose the service directly to the public internet over plain HTTP.
Persist `/app/omnivoice_data` to retain projects, voices and downloaded models.

Upstream license and model terms remain applicable. See the upstream repository.
