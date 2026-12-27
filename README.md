# Botly for Mac

A local workspace for trying creator conversations, testing media selection and replaying model mistakes with fictional adults.

**[Download Botly 0.2.0 beta for Mac](https://github.com/kayro36/botly-mac-beta/releases/download/v0.2.0-beta.1/Botly-Mac.zip)** · [Release and checksum](https://github.com/kayro36/botly-mac-beta/releases/tag/v0.2.0-beta.1)

Apple Silicon · macOS 13.5 or later · Chrome or your default browser

**Installation limitation**  
This build has an ad hoc signature. It has no Apple Developer ID signature or notarization. Gatekeeper can block downloaded copies. Keep macOS protections enabled. Users who require a verified installer should wait for a notarized release.

## Try one conversation

1. Unzip the archive and open Botly.app. The app starts a private local dashboard. Leave the app running to test queued turns with the browser window closed.
2. In Playground, select **New fan**. Choose **Playful** or **Bold** for a fictional adult conversation. Say “hey”, then “i love hiking and i prefer beach photos”.
3. Ask “what’s in Sunset Coast?” and “how much for Sunset Coast?”. The answer should describe the sample or quote its price without attaching anything.
4. Say “send me Sunset Coast”. Test the $24 lock. Start the next session and request it again. Unpaid and unlocked items both stay out of rotation.
5. Try **Save as test** to record the expected behavior. **Forget** resets conversational recall. The transcript, delivery history, boundaries and opt-outs remain on disk.

## What runs

The download includes the local rules engine, voice choices, memory, a fictional vault, test purchases, evaluation evidence and locally fitted LoRA adapters. The optional generative model requires a separate [MLX installation](MLX.md) with a compatible Mac and the exact Qwen base checkpoint. A recorded score describes the test suite that produced it. It does not measure live sales or prove superiority to another product.

There is no live creator account, browser login, real payment processing or automatic promotion of new weights. No real messages are sent. Use fictional chats and test media only. The single-user workspace stores data unencrypted under `~/Library/Application Support/Botly`. Keep the local dashboard private. Command-Q in Botly quits the background service.

The app includes third-party notices in `Contents/Resources/Licenses`. This repository distributes the beta binary and its installation notes.
