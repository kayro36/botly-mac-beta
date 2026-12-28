# Run Botly’s local chat models on your Mac

The standalone dashboard works without Python. This optional setup enables local Qwen inference and correction training for fictional conversations. It does not require Ollama or a hosted GPU. A successful setup confirms that the model loads. It does not measure sales or enable live sending.

## Set up Botly 9B in one command

Quit Botly. On an Apple Silicon Mac running macOS 15 or later, install the beta in Applications and have native arm64 CPython 3.12 available as `python3.12`. Allow **12 GB of free disk space** for a fresh installation. The two models total about 8.3 GB, plus Python packages. The test Mac had 24 GB of unified memory.

Run this command in Terminal. If the app is somewhere else, adjust the path.

```sh
python3.12 -I -B /Applications/Botly.app/Contents/Resources/Studio/training/loop/setup.py
```

The command installs pinned Python packages from PyPI in a private virtual environment. It downloads only the listed model files from fixed Hugging Face revisions and checks their SHA-256 hashes. Botly needs the 4B base for catalog checks, coaching and other voices alongside the 9B chat model. All installed model files stay under `~/Library/Application Support/Botly/MLX`. The app bundle stays unchanged.

After both models load offline, reopen Botly and select **Playground → Engine → Botly 9B** or **Settings → Use Botly 9B** for the fictional Inbox. A successful load checks model availability. It does not evaluate replies.

* **Interrupted download** — Run the same command again. Completed models are verified and reused. Partial downloads resume from their last byte. A rejected file is set aside in the MLX folder.
* **Existing files fail verification** — Setup stops before replacing an existing model or Python installation. Inspect the folder named in the message. Keep backups of any files you move aside before retrying.
* **Check an existing installation** — Append ` --check` to the command to verify package versions and both sets of model files offline without downloading anything or loading the models.

## Manual 4B setup

Use the following alternative for 4B alone. You can add Botly 9B later using the command above.

### Requirements

* Apple Silicon, macOS 15 or later and native arm64 Python 3.12. The pinned [MLX](https://pypi.org/project/mlx/0.33.0/#files) and [MLX Metal](https://pypi.org/project/mlx-metal/0.33.0/#files) packages have compatible wheels starting at macOS 15. The tested configuration is Python 3.12.16 on macOS 27.2.1. macOS 13.5 and 14 can use the standalone dashboard.
* The installed Botly beta. The example assumes the app is in Applications. Set `APP` to its location if installed elsewhere.
* An internet connection for Python packages and roughly 2.3 GB of [Qwen3 4B Instruct 2507, 4-bit MLX](https://huggingface.co/mlx-community/Qwen3-4B-Instruct-2507-4bit/tree/50d427756c6b1b2fe0c0a10f67fbda1fc8e82c1b) model files. Leave extra space for packages, cache files and local candidates. No hosted GPU is required.

### Install and verify

Quit Botly first. Run the following in Terminal on a fresh install. The commands use the dependency versions shipped in the app and install packages in a private virtual environment. The download uses the public Hugging Face repository at a fixed commit. It requests only the model and tokenizer files. Nothing is installed inside the signed application.

```sh
(
  set -eu
  umask 077
  APP="/Applications/Botly.app"
  TRAIN="$APP/Contents/Resources/Studio/training"
  ROOT="$HOME/Library/Application Support/Botly/MLX"
  test -r "$TRAIN/mac-requirements.txt"
  python3.12 -I -S -c '
import sys, platform
if sys.version_info[:2] != (3,12) or platform.machine() != "arm64":
    sys.exit("Use a native arm64 Python 3.12.")
if sys.platform != "darwin" or int(platform.mac_ver()[0].split(".")[0]) < 15:
    sys.exit("Local MLX requires macOS 15 or later.")
'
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

## Check the active engine

Reopen Botly and select **Luna Hart** in **Playground**. Choose **Botly LoRA 05** in **Engine** for conversation. **LoRA 06**, **LoRA 08** and **LoRA 09** are trials. **Botly LoRA 04** is available for comparison and checks explicit purchases. LoRA 05 can draft social replies with an edited vault in Playground and in the fictional Inbox. Use Settings to switch the inbox back to rules. Classic voice and custom wording keep their own responses. Only the original demo catalog supports LoRA 04 purchase verification and automatic correction jobs. The selected engine may persist across restarts. Some replies, including greetings and boundaries, still use voice rules.

At startup Botly checks the Python version, package metadata and all eleven model file checksums. It does not load the model during that check. The final Terminal command above separately tests loading the model and adapter. The first model reply can take longer while the weights load.

* **No compatible wheel** — Check the Python architecture, version and macOS release.
* **Missing package or file** — Quit Botly and repeat the installation block. Existing valid downloads can be reused.
* **Wrong checksum** — Stop and verify the pinned revision. Rename the incomplete model folder, then repeat the download and checks before starting Botly.
* **Verification timeout** — Keep the model on local storage. Quit Botly and retry after any file transfers finish.

## Personalize one creator

1. Start a new fictional chat in Playground and try “my dog just stole my spot on the couch”. Open **Rewrite** on an eligible reply. Check the visible conversation and enter the line you prefer.
2. Leave **Train on this rewrite** off for a test-only case. Turn it on to start a local fit. Botly uses this creator’s opted-in rewrites, current creator limits and separate fictional practice examples. Keep the Mac app open. You can close the browser.
3. Review **Training** for both the raw comparisons and four unrelated prompts. A lower loss indicates a closer fit to training replies. Inspect new answers before accepting the model. Some updates can harm other conversations.
4. Eligible candidates have a **Use this voice** button. It replaces conversational LoRA 05 for this creator in Playground and the fictional Inbox. Select **Use original LoRA 05** to return to the bundled model. Starting a new fit replaces your prior candidate. Removing an example clears this creator’s fitted model and comparison. The original chat remains on disk.

## Use the correction queue

In Training, open the decision review form. Submit a fictional case with the correct action. A model error can trigger a candidate training job. Inspect its checks before drawing conclusions. Replaying the same corrections measures repair on those examples. Use new held-out conversations to test generalization.

The local workspace, queue and candidates stay under `~/Library/Application Support/Botly`. They are unencrypted. Keep real messages and credentials out of this beta. To disable the add-on without losing it, quit Botly, rename the MLX folder and reopen Botly.

## Manual addition of Botly 9B

Skip this section if you ran the one-command setup. For manual installation, complete the 4B setup first. Botly 9B runs the text model from [Qwen3.5 9B in MLX format](https://huggingface.co/mlx-community/Qwen3.5-9B-4bit/tree/8b2b98c00a6b4d291155e4890773ca8f769aee53). This additional download is about 6 GB. The script needs 7 GB free and the test Mac had 24 GB of unified memory. Botly keeps the 4B model for named catalog checks, personal coaching and other voices.

Quit Botly, adjust the app path if needed, then run this in Terminal.

```sh
(
  set -eu
  APP="/Applications/Botly.app"
  ROOT="$HOME/Library/Application Support/Botly/MLX"
  TRAIN="$APP/Contents/Resources/Studio/training"
  "$ROOT/.venv/bin/python" -I -B "$TRAIN/loop/install9.py"
  HF_HUB_OFFLINE=1 "$ROOT/.venv/bin/python" -I -B "$TRAIN/loop/wide.py" "$ROOT/q9" < /dev/null
)
```

The installer downloads the pinned files to a temporary folder and verifies each SHA-256 checksum before moving them to q9. It leaves existing installations untouched. The final command verifies the files again and loads the model offline. Expect a line containing `ready`. The first reply can take longer while the model loads.

Open **Playground → Engine → Botly 9B**. Choose **Settings → Use Botly 9B** for the fictional Inbox. **Botly 11** is a separate experimental adapter for the original 4B model. A personal voice trained from your rewrites applies only to LoRA 05. The app uses separate rules for privacy, identity, payments, media and stop requests.
