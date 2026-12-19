> This repository is no longer maintained. We now use the inference monorepo: [tinfoilsh/inference](https://github.com/tinfoilsh/inference).

# Confidential Voxtral Small 24B

Tinfoil configuration for serving `voxtral-small-24b` (Mistral Voxtral Small 24B, audio and text) with vLLM in a secure enclave.

The model, image digest, and serving flags are pinned in `tinfoil-config.yml` and measured at release time so clients can verify exactly what code the enclave is running.
