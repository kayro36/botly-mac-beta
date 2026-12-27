# Optional local training for Botly for Mac

The standalone dashboard works without Python. Install this add-on to load the Qwen base model and test local correction training. It is separate from Ollama. The examples in this beta are fictional. A successful test confirms that model files load. It does not establish that the adapter beats the base model or enable live sending.

## Requirements

* Apple Silicon running native arm64 Python 3.12. The reference environment used Python 3.12.16 on macOS 27.2.1. Its pinned MLX 0.33.0 and MLX Metal wheels target macOS 27.0. Older systems can use the standalone dashboard without this environment.
* The installed Botly beta. The example assumes the app is in Applications. Set `APP` to its location if installed elsewhere.
* An internet connection for Python packages and roughly 2.3 GB of [Qwen3 4B Instruct 2507, 4-bit MLX](https://huggingface.co/mlx-community/Qwen3-4B-Instruct-2507-4bit/tree/50d427756c6b1b2fe0c0a10f67fbda1fc8e82c1b) model files. Leave extra space for packages, cache files and local candidates. No hosted GPU is required.

## Install and verify

Quit Botly first. Run the following in Terminal on a fresh install. The commands use the dependency versions shipped in the app and install packages in a private virtual environment. The download uses the public Hugging Face repository at a fixed commit. It requests only the model and tokenizer files. Nothing is installed inside the signed application.

```sh
(
  set -eu
  umask 077
  APP="/Applications/Botly.app"
  TRAIN="$APP/Contents/Resources/Studio/training"
  ROOT="$HOME/Library/Application Support/Botly/MLX"
  test -r "$TRAIN/mac-requirements.txt"
  python3.12 -c 'import sys,platform; assert sys.version_info[:2]==(3,12) and platform.machine()=="arm64", "Use a native arm64 Python 3.12"'
  mkdir -p "$ROOT"
  cd "$ROOT"
  python3.12 -m venv .venv
  .venv/bin/python -m pip install --only-binary=:all: -r "$TRAIN/mac-requirements.txt"
  .venv/bin/python -m pip check
  export HF_HOME="$ROOT/hf" HF_HUB_DISABLE_TELEMETRY=1
  .venv/bin/hf download mlx-community/Qwen3-4B-Instruct-2507-4bit \
    added_tokens.json chat_template.jinja config.json generation_config.json \
    merges.txt model.safetensors model.safetensors.index.json special_tokens_map.json \
    tokenizer.json tokenizer_config.json vocab.json \
    --revision 50d427756c6b1b2fe0c0a10f67fbda1fc8e82c1b --local-dir "$ROOT/model"

  cd "$ROOT/model"
  shasum -a 256 -c - <<'DIGESTS'
c0284b582e14987fbd3d5a2cb2bd139084371ed9acbae488829a1c900833c680  added_tokens.json
40c21f34cf67d8c760ef72f8ad3ae5afad514299d4b06e91dd9a8d705af7b541  chat_template.jinja
574349e5a343236546fda55e4744a76e181f534182d7dc60ff1bad7e7a502849  config.json
835fffe355c9438e7a25be099b3fccaa98350b83451f9fd2d99512e74f1ade48  generation_config.json
8831e4f1a044471340f7c0a83d7bd71306a5b867e95fd870f74d0c5308a904d5  merges.txt
2a73c6c248601ab904e035548abd8e6abb65ea27dcb5f342fb0a8910eb44173f  model.safetensors
388d811b8b7c2608dd04cce1bcb04a8bf715d19b42790894e6d3427ff429a777  model.safetensors.index.json
76862e765266b85aa9459767e33cbaf13970f327a0e88d1c65846c2ddd3a1ecd  special_tokens_map.json
aeb13307a71acd8fe81861d94ad54ab689df773318809eed3cbe794b4492dae4  tokenizer.json
4397cc477eb6d79715ccd2000accd6b3531928f30029665832fa1b255f24d2b9  tokenizer_config.json
ca10d7e9fb3ed18575dd1e277a2579c16d108e32f27439684afa0e10b1440910  vocab.json
DIGESTS

  export HF_HUB_OFFLINE=1
  "$ROOT/.venv/bin/python" -I -B -u "$TRAIN/loop/service.py" \
    "$ROOT/model" "$TRAIN/loop/repair04/adapter" serve < /dev/null
)
```

Each file should report `OK`. The final command loads the same local service and LoRA 04 adapter used for correction tests. It should return the following line and exit.

```json
{"ready": "ce3e2218db3a87ba38302bfc4e762c0458cba7a63d9396a4e06afa5b09d99ec8"}
```

If package installation fails because no matching distribution exists, check your Python architecture, version and macOS release. If a checksum differs, stop and verify the download and revision before starting Botly.

## Use the correction queue

Reopen Botly. The app checks for the environment and model at startup. In Training, open the decision review form. Submit a fictional case with the correct action. A model error can trigger a candidate training job. Inspect its checks before drawing conclusions. Replaying the same corrections measures repair on those examples. Use new held-out conversations to test generalization.

The local workspace, queue and candidates stay under `~/Library/Application Support/Botly`. They are unencrypted. Keep real messages and credentials out of this beta. To disable the add-on without losing it, quit Botly, rename the MLX folder and reopen Botly.
