# SEDRA Desktop

One app to run a SEDRA node, mine SDR, and earn on Metacore (verifiable AI work).

- **Node**: run and sync a full SEDRA node locally.
- **Mine**: solo mine with the built-in miner, or point your own GPU/ASIC engine at the local node.
- **Earn (Metacore)**: put a local model to work (Ollama, LM Studio, llama.cpp, or any OpenAI-compatible endpoint) and get paid in SDR for verified AI tasks.

Your wallet stays on your machine. Mining and AI-earning both require an open wallet.

## Download

Get the latest installer from **[sedracoin.com/download](https://sedracoin.com/download)** (always current),
or from the [GitHub Releases](https://github.com/sedracoin/sedra-desktop/releases/latest) page:

- Windows: `SEDRA-Desktop-<version>-setup.exe`
- Linux: `.AppImage` or `.deb`

Both sources serve the same build; use whichever you prefer.

## Why a separate repo

The node ([sedracoin/sedrad](https://github.com/sedracoin/sedrad)) ships consensus and moves slowly and deliberately. The desktop app iterates faster and lives here so the two release cadences never collide.