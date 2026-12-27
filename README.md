# Botly for Mac

A local workspace for trying creator conversations, testing media selection and replaying model mistakes with fictional adults.

**[Download Botly 0.3.0 beta for Mac](https://github.com/kayro36/botly-mac-beta/releases/download/v0.3.0-beta.1/Botly-Mac.zip)** · [Release and checksum](https://github.com/kayro36/botly-mac-beta/releases/tag/v0.3.0-beta.1)

Apple Silicon · macOS 13.5 or later · Chrome or your default browser

**Installation limitation**  
This build has an ad hoc signature. It has no Apple Developer ID signature or notarization. Gatekeeper can block downloaded copies. Keep macOS protections enabled. Users who require a verified installer should wait for a notarized release.

## Try one conversation

1. Unzip the archive and open Botly.app. The app starts a private local dashboard. Leave the app running to test queued turns with the browser window closed.
2. In Playground, select **New fan**. Choose **Playful** or **Bold** for a fictional adult conversation. Say “hey”, then “my dog is called pesto”.
3. Try “i was gonna behave tonight”, “terrible 😂”, “that white dress is dangerous 😏” and “u got any more from then?”. Botly can follow the reference to the white dress. A compliment alone does not attach anything.
4. Type “lemme see”. The price appears on the unlock control. Use the test unlock to view the generated sample selfie. Start the next session and ask “whats my dogs name again?” or request the beach photo again. Open the original in **Delivery history**. Sent items stay blocked, including unpaid ones.
5. Try **Save as test** to record the expected behavior. **Forget** resets conversational recall. The transcript, delivery history, boundaries and opt-outs remain on disk.

## Inspect the models

Open **Training** to compare 396 raw replies across 132 fictional chats. Expand a conversation to see the history, expectation, three responses, grades and reason. A blind AI reviewer scored each reply from zero to two. Compare within a row because each trial uses a different set of chats.

| Test | Botly | LoRA 04 | Qwen3 4B |
| --- | --- | --- | --- |
| Flirting and casual chat, 36 cases | LoRA 05 · 42/72 | 33/72 | 38/72 |
| Everyday conversation, 48 cases | LoRA 05 · 41/96 | 35/96 | 42/96 |
| Context and callbacks, 48 cases | LoRA 06 · 33/96 | 40/96 | 42/96 |

LoRA 05 was trained on 116 fictional examples with six additional rehearsal updates. It missed nine replies on the 36-case check. It is the default for open chat in new workspaces with MLX and the original demo catalog. Select it in **Engine** on existing installations. LoRA 04 handles named purchases. LoRA 06 remains a trial. The conversation labels distinguish model replies, rules and vault actions.

## What runs

The download includes the local rules engine, voice choices, memory, a fictional vault, test purchases, evaluation evidence and locally fitted LoRA adapters. The optional generative model requires a separate [MLX installation](MLX.md) with a compatible Mac and the exact Qwen base checkpoint. A recorded score describes the test suite that produced it. It does not measure live sales or prove superiority to another product.

There is no live creator account, browser login, real payment processing or automatic promotion of new weights. No real messages are sent. Use fictional chats and test media only. The single-user workspace stores data unencrypted under `~/Library/Application Support/Botly`. Keep the local dashboard private. Command-Q in Botly quits the background service.

The app includes third-party notices in `Contents/Resources/Licenses`. This repository distributes the beta binary and its installation notes.
