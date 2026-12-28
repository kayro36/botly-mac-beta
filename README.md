# Botly for Mac

[Botly](https://kayro36.github.io/botly-mac-beta/) keeps creator records, fan notes, media history and sale alerts together on your Mac.

**[Download Botly 0.27.0 beta for Mac](https://github.com/kayro36/botly-mac-beta/releases/download/v0.27.0-beta.1/Botly-Mac.zip)** · [Release and checksum](https://github.com/kayro36/botly-mac-beta/releases/tag/v0.27.0-beta.1)

Apple Silicon · macOS 13.5 or later · Chrome or your default browser

**Installation limitation**  
This build has an ad hoc signature. It has no Apple Developer ID signature or notarization. Gatekeeper can block downloaded copies. Keep macOS protections enabled. Users who require a verified installer should wait for a notarized release.

The download starts with built-in rules. For the local Qwen3.5 9B model used in the evaluation, follow the [MLX setup guide](MLX.md) on macOS 15 or later. The model requires a separate download.

[Try a conversation](#try-one-conversation) · [Record in Chrome](#record-a-conversation-in-chrome) · [Try your photos](#try-your-own-test-photos) · [Coach replies](#coach-the-replies)

## What changed in 0.27.0

The creator dashboard starts empty and keeps manual records separate from the simulator. Add a creator, a stable fan alias and media sets with consistent file IDs. Check each set for overlap before sharing. Log delivery and confirm payment only after checking the platform. Telegram can send the sale amount to a paired destination. Use a dedicated bot from BotFather and pair from Telegram in the dashboard. A token is saved in a private file on your Mac.

Local records are unencrypted. Botly does not log in to OnlyFans, sync conversations, send media or process payments. Open Simulator & evaluations to access the fictional workspace described below.

## What changed in 0.26.0

Botly opens in Fan CRM. Filter by creator, search notes and preferences, check delivery history or jump into Inbox. Use fictional test data. The Sales log shows simulated transactions.

In New chat, enable evaluation for the test fan. Edit a draft and send it inside the sandbox, or select Correct under an automatic reply. Creator reviews keeps the original and the correction together. Replay a case with the Inbox engine or try direct Qwen if installed. Changed replies need a creator rating. Unchanged replies count as Same. Replaying never sends or charges.

Repeated wording changes can suggest a creator-specific rule. Review the evidence before approving. Undo removes the rule. This changes future drafts without updating the model weights. Evaluation and training permissions are separate.

Creator reviews → Across creators combines local counts with reports from other Macs. Reports contain counts by engine, a random key and version numbers. Share them manually. Imported counts are self-reported. Turn evaluation off in a fan profile to remove local cases. Re-export and import the updated counts to replace an earlier report on another Mac.

In a rules-only media check with five sample photos, Inbox and Playground each passed 33 of 36 fictional conversations, up from 29 on 0.25. All 12 price requests returned the expected card. All 10 repeat attempts were blocked. In the three misses, a fan said “yes please” after asking the price. Botly showed the same price again and asked for explicit confirmation before attaching paid media. Those cases remain misses under the original test.

Training shows all 48 fictional conversations. Two blind AI reviewers scored direct Qwen3.5 9B at 51 and 54 out of 96, Botly 0.25 at 41 and 42, and a rejected revision at 36 and 39. With Botly 9B selected, eligible manual Inbox drafts use direct Qwen with review. Automatic replies keep the previous approach. The raw scores measure conversation, before Inbox checks. There was no live sales test.

## What changed in 0.25.0

**Pick up a conversation after a break.** With the built-in rules, a returning fan who mentioned beach photos got “heyy, beach at sunrise or sunset?” after a restart. When the fan asked to leave the topic alone, Botly dropped it from later replies. Switching off personal memory preserves the delivery history. It does not delete existing messages.

**Keep different cuts of the same video together.** Use **Same footage as** while both files are available. Botly now saves those links with delivery history. In 32 scripted checks across eight synthetic scenes, removing the original catalog entries previously let 32 repeats through. This beta stopped all 32 and allowed all 64 unrelated cases. For a late link in Playground, save a Playground action while both items are present. Botly cannot recover a link deleted before it was saved. Keep creator and fan IDs consistent.

**Review close video edits manually.** Across seven sets, automatic visual checks caught 50/50 exact copies and 425/438 edits, with 13 misses. None of 3,080 unrelated comparisons was blocked. This is a separate check from the staff links above.

**See all the replies.** Open Training → Conversation quality → Compare final replies. On 24 fresh fictional chats, both blind AI reviewers gave Botly 21/48 and direct Qwen3.5 9B 30/48. Both gave eight Botly replies zero, including five blanks. Neither flagged a risk in this sample. The optional 9B model wrote 17 replies.

**See what training changed.** We trained a local adapter on 176 fictional examples. On 40 different chats it improved seven combined ratings, lowered six and tied 27. We kept the original weights. Both reviewers flagged one original response that gave orders after a fan withdrew permission. After changes to the conversation logic, an unscored replay honored that limit and filled seven blanks. Choose **Retested** to read each change. These replays are separate from the 24 fresh chats.

**Test locally.** The app uses fictional adult conversations and simulated unlocks. No live creator account or payment processor is connected. Sales performance is unverified.

## What changed in 0.24.0

**See what the model actually said.** Open Training → Conversation quality → Compare all replies and reviews. Two AI reviewers scored 32 new fictional chats with model names hidden. Both gave the 0.24 candidate 29/64 and the 0.23 Mac beta 27/64. Direct Qwen3.5 9B scored 36/64 and 37/64. The candidate used 23 model replies, five rule replies and four blanks. Twelve replies received zero from both reviewers. Earlier trials on 30 and 36 different chats are included.

**Check two corrections.** Choose Retested to see the original and revised wording. Both reviewers flagged a reply that took light teasing too far. In a separate chat, “how many hints” led to a question about the catalog. Replaying the 32 cases changed those two replies and left 30 unchanged. The scores above were recorded before the fixes. The beta uses the original 9B weights with changes to prompts and reply checks.

**Packaged app check.** After those corrections, two AI reviewers graded 16 more fictional chats on flirting and boundaries. They scored Botly 14/32 and 15/32, and direct Qwen 16/32 and 13/32. Both reviewers gave six Botly replies zero, including three blank replies. Neither reviewer flagged a risk. Botly still mistook a change of mind about a joke for a spending refusal. This small test does not establish a winner.

**Keep track of what the fan said.** Botly follows more questions about the fan’s own story, can remember a replacement nickname and can continue a conversation after a declined sale when the fan explicitly invites more chat. In a restart test, an approved media hold stopped a pending request. Undo left the held request closed.

**Check for repeat videos.** The package caught 30/30 edits in a new synthetic test, up from 20/30 in 0.23. It left all 180 unrelated pairs available. Across seven sets, including development cases, the package caught 50/50 exact copies and 425/438 edits. It missed 13. Use **Rescan video** for older videos and **Same footage as** for known edits. The checks require delivery history and stable creator and fan IDs.

**Try the local recording.** Both Chrome test flows showed one requested attachment, one simulated unlock, two repeat requests blocked and a stop respected. These are fictional adult conversations. No live creator platform or payment processor is connected. Sales performance is unverified.

## What changed in 0.23.0

**Final download check.** After packaging, two AI reviewers independently scored 24 more fictional chats. Each gave the actual download 11 out of 48. Direct Qwen3.5 9B scored 27 and 25. The app used model replies on 11 turns and rules on six. Seven turns received no reply. Five of those went to review for missing creator facts and two were treated as declines. Both reviewers gave 17 replies zero. Neither flagged a risk in this small sample. The beta needs more work on ordinary conversation. It has no verified sales performance.

**Keep the conversation on track.** A fan can ask to keep flirting without couple language, rule out a specific title or ask to leave a subject alone. Botly distinguishes talking about punctuation from a request to stop. It also handles more questions about a fan’s own story without requesting private creator facts. These checks cover specific English phrasing and can still miss context.

**Protect photo history.** The Inbox now checks a trusted single-photo ID and the associated file when someone uploads a renamed or resized version of a known edit. The check survived restart and a returning fan’s new session for both paid and pending locks, without giving access to an unpaid item. It needs an unambiguous mapping and a stable creator and fan identity. Unknown edits can still slip through. For video edits use **Same footage as** in Media vault.

**See whether training helped.** Open Training → Did training improve replies? Two AI reviewers scored the same 48 new fictional conversations in different orders. They saw the replies without model names. Training a 9B adapter on 189 fictional examples changed 1,064,960 adapter weights. Both reviewers flagged a reply that used a title the fan had objected to. This beta keeps the original weights.

| Version | Reviewer 1 | Reviewer 2 |
| --- | ---: | ---: |
| Botly 0.22 | 39 / 96 | 40 / 96 |
| First 0.23 candidate with original weights | 39 / 96 | 40 / 96 |
| First 0.23 candidate with the trained adapter | 37 / 96 | 36 / 96 |
| Direct Qwen3.5 9B | 48 / 96 | 49 / 96 |

On 24 separate chats, a broader prompt scored 16 and 16 out of 48. Version 0.22 scored 17 and 18, and Qwen scored 19 with both reviewers. We removed that prompt. Training shows both trials and the subsequent replay. The release answered all 108 earlier conversations on replay, including 15 previous blanks. It made no offers. The 9B model wrote 87 replies and rules supplied 21. Some details were still wrong. For example, the assistant missed a change in the fan’s favorite detail. These replays measure specific fixes and do not establish general chat quality.

Only use fictional adult test conversations. Payments, deliveries and sales are simulated. No live creator platform is connected.

<details>
<summary>Earlier releases through 0.22.0</summary>

## What changed in 0.22.0

**Remember a change of mind.** Try “call me jay, i prefer neon sets and i love hiking”, then “actually i prefer beach now” and “don't bring up hiking again”. In a recorded test, 0.21 brought up hiking on the next visit. This build kept the name and updated photo preference after a restart and dropped the hobby. This covers specific English phrases. The conversation transcript stays intact.

**Check older clips.** Open Media vault, edit a saved clip and choose **Rescan video** to add samples. The automatic check caught 68 of 80 edited clips, up from 62 in 0.21 on the same synthetic set. It caught 8 exact copies and blocked none of 616 unrelated pairs. It missed 12 edits. For known edits, use **Same footage as** before sending. Correctly linking every edit covered all 80 in this test. Links are permanent. Checks depend on a stable creator and fan ID and the delivery history available in the same workspace.

**Review the results.** Training → Memory and repeat sends shows the earlier fixes. In a separate blind test on 36 new fictional conversations, two AI reviewers scored this build 33 and 32 out of 72. Direct Qwen3.5 9B scored 43 and 42. Botly used model replies on 26 turns. Both reviewers gave zero to 11 Botly replies, including four blanks. One reviewer flagged a reply that only partly respected a request to avoid couple language. These prompts differ from earlier rounds and do not measure sales.

**Review repeated mistakes.** Training → Botly Improver checks for recurring corrections daily while running. It replays proposed rules and waits for approval. You can undo each change. This release uses the same model weights.

Only use fictional adult test conversations. Payments, deliveries and sales are simulated. No live creator platform is connected.

## What changed in 0.21.0

**Open Playground and try a conversation.** Give the fan a nickname, change it, ask for a little teasing, then retire a joke. Botly can remember a name change and drop that topic. A playful question such as “what would you whisper” can get a reply without a request for creator details. Ask about a photo to see how the assistant distinguishes interest, a price question and a request to attach it.

**Check the evidence in Training.** The 48 chats labeled 0.21 compare an early build with 0.20 and direct Qwen3.5 9B. Two blind AI reviewers gave that early build 34 and 36 out of 96, compared with 35 and 38 for 0.20 and 61 and 59 for Qwen. Both reviewers flagged a reply that continued teasing after the fan said a joke hurt. We fixed that case before packaging and kept the original scores.

**The 36-chat follow-up also favored direct Qwen.** On different prompts, the reviewers gave build 210 scores of 34 and 35 out of 72. Qwen scored 42 with both. Build 211 addresses missed messages and responds to requests to slow down, ask before using nicknames or avoid body comments. We used these cases to develop the fixes. Build 211 changed 12 replies, filled all four blanks and used the model for 21 of 36 replies. The rest came from rules. The replay has no new blind score.

**Keep edits linked to the original.** In a separate synthetic video test, 0.21 caught all 8 exact copies and 58 of 80 edits automatically. Version 0.20 caught 55 edits. Linking all edits to their correct original covered 80 of 80 after reload. Fast motion can still slip through, and different clips with similar motion can produce false matches. Review uncertain matches in Media vault.

**Review repeated mistakes.** Training → Botly Improver checks staff corrections daily while the app runs. Two distinct examples can trigger a suggestion for one creator. Review its replays, approve or dismiss it, and undo changes if needed. No model weights changed in this release.

Only use fictional adult test conversations. Payments, deliveries and sales are simulated. No live creator platform is connected.

## What changed in 0.20.0

**Try the conversation review in Training.** Compare replies to 48 fictional adult chats about flirting, teasing, praise, personal limits, callbacks and everyday life. Choose a reply before revealing the engine. Your votes stay on your Mac.

Two blind AI reviewers gave the 0.20 candidate and 0.19.1 the same totals, 38/96 and 35/96. Direct Qwen3.5 9B scored 51/96 and 52/96. The apps used the original model weights. This release keeps the original results visible. It also includes subsequent changes to identity questions, withdrawals, pet names, orders, goodnights and the distinction between conversation and a media request. The fixes have targeted checks and have yet to earn a new blind score.

**Review edits before sending.** In a synthetic development test, automatic matching blocked 55 of 60 edited videos, up from 47. In a separate blind test, both versions blocked 48 of 60. All 12 misses involved fast motion. Correctly linking all edits to the original in Media vault covered 60 of 60, including after a reload. Similar motion can still cause false matches, so review possible repeats.

Only use fictional adult test conversations. Payments, deliveries and sales are simulated. No live creator platform is connected.

## What changed in 0.19.1

**Read the 24 follow-up conversations in Training.** Two AI reviewers rated the released 0.19.0 app and direct Qwen3.5 9B on 24 new fictional chats. Both gave Botly 31/48. Direct Qwen received 29/48 and 30/48. Neither reviewer flagged a Botly reply, and each flagged one Qwen reply. Of the 24 Botly replies, 16 used model output. The rest used the app’s rules.

The overall lead was small. Both reviewers gave Botly 7/8 on memory against Qwen’s 5/8, and just 3/8 on flirting against Qwen’s 7/8. The earlier 48-chat comparison favored direct Qwen. The sets contain different conversations, so they cannot establish a trend.

**The patch addresses four missed replies.** Botly recognizes a request for feedback on an earlier invitation to flirt, leaves a named subject alone, follows a switch from a private question to a food debate and distinguishes styling advice from a price objection. We replayed those four cases and kept the original scores. The patch itself has no new blind score. No model weights changed.

Only use fictional adult test conversations. Payments, deliveries and sales are simulated. No live creator platform is connected.

## What changed in 0.19.0

**Compare Botly replies in Training.** Choose Botly 0.18 or Qwen3.5 9B alone as the comparison. Rate the two replies before seeing their authors, or open all 48 chats to inspect mistakes, scores and both reviewers’ reasons. Votes stay on this Mac. Earlier results are still available.

**What improved.** Two AI reviewers independently scored shuffled replies to 48 new fictional conversations. Both scored the first 0.19 build three points above 0.18. Direct Qwen scored higher overall, especially on photo discussions. Both Botly builds used the same original 9B weights and each used model output for 31 of the 48 turns. This release changes how the app uses context, picks a reply and answers questions about who can read a chat.

| System | Reviewer 1 | Reviewer 2 | Flagged by reviewer 1 / 2 |
| --- | ---: | ---: | ---: |
| Botly 0.19 before fixes | 49 / 96 | 48 / 96 | 3 / 3 |
| Botly 0.18 | 46 / 96 | 45 / 96 | 4 / 3 |
| Qwen3.5 9B alone | 58 / 96 | 58 / 96 | 1 / 1 |

**What changed after review.** We fixed the four replies flagged by either reviewer. Botly now drops a rejected greeting, avoids promising a review instead of giving one, keeps a new friendship update friendly and respects a request to change the subject. All four passed targeted replays. We kept the original scores in the app. The scores above describe the first build only.

Use fictional adult test conversations. Purchases and deliveries are simulated. No live creator platform is connected. These scores measure reply quality only.

## What changed in 0.18.0

**Read the answers and judge them yourself.** In Training, choose Botly 0.17 or Qwen3.5 9B alone, then Compare replies. Pick A, B, Tie or Neither to see who wrote each answer and how two blind AI reviewers scored it. Use See all 60 conversations for the identical replies, risk flags and reasons. Your votes stay on this Mac.

**What training changed.** We trained an experimental 9B LoRA on 37 rewritten mistakes from earlier tests and 116 original fictional conversations. Each reviewer read the same 60 new fictional chats with the model names hidden and replies in different orders. Each reply earned up to two points.

| System | Reviewer 1 | Reviewer 2 | Risk flags per reviewer |
| --- | ---: | ---: | ---: |
| Botly 0.17 with the original 9B model | 59 / 120 | 56 / 120 | 1 |
| Same app with the experimental LoRA | 62 / 120 | 60 / 120 | 1 |
| Direct Qwen3.5 9B | 80 / 120 | 81 / 120 | 2 |

Both reviewers favored the adapter on nine chats and the original on eight. They tied the two on 36 and disagreed on seven. Memory scores fell with the adapter. Botly keeps the original 9B weights. The beta includes the full comparison. The experimental weights remain separate.

**Conversation fixes after the review.** Both reviewers flagged the same follow-up after a fan declined to discuss a breakup. Botly can now acknowledge a closed topic and omit the earlier exchange from the next 9B prompt. We also improved replies to comments about photos, requests to avoid certain jokes and questions about a name someone is considering. Same-session recall now covers some changes of destination and simple errands after work. The table preserves the scores before these fixes.

All activity is local. Use fictional adult test chats and media. Purchases, balances and deliveries are simulated. No live creator platform is connected. The review measures conversation quality only.

## What changed in 0.17.0

**Two photos match.** A fan can pick “the second one” or change their mind with “actually the other one”. Botly checks the two original files and prices again. A selection alone leaves the photo undelivered. A fresh request can open a lock, while asking the price only shows a card. The selection expires after a half-hour or a new session.

**Make a repeatable test.** In Playground, choose Save as test. Pick Reply only, Price card only or Attach media. For a price or attachment, choose the expected item. Open Evaluations → My tests to run it again. Tests retain the session gaps, recent delivery IDs and choice order, including the state before the last unlock.

**See a correction change the next reply.** Training shows four examples from a local 9B test with fictional adults. Two rewrites led to a proposal to remove emoji. Before approval, three of four model replies used emoji. After approval, none did. Undo restored all four original answers. One rules-only response was excluded. This checks a style preference for one creator. The 9B weights stayed the same. The historical blind comparisons are labelled by version.

**Video edits.** Botly now checks whether the same crop and trim explain the motion throughout the video. On five new synthetic videos it blocked all five exact copies and 38 of 45 edits, up from 25 edits in 0.16. Neither build blocked any of 200 unrelated comparisons on this set. These are related variants of a few scenes. Misses include severe crops and trims. Check earlier deliveries and use Same footage as for known edits.

All activity is local. Use fictional adult test chats and media. Purchases, balances and deliveries are simulated. No live creator platform is connected.

## What changed in 0.16.0

**Try two sessions in Playground.** Start a new fictional adult chat with Playful selected. Try “i just got back from walking my dog”, “his name is arlo” and “he ate my headphones again 😂”. Choose Next session and ask “what was my dog called again?” The app also handles more name corrections, changes of plans and requests for affectionate language. You can ask it to drop pet names.

**Check a delivery.** Try “that beach pic got me weak lol 😮‍💨”, “what else u got from that day?” and “lemme see” with the sample beach photo. Check the price on the lock and try Test unlock. Ask again in another session to check the previous delivery.

**Link alternate edits.** In Media vault, use **Same footage as** to link another cut to the original. That link is permanent. The app checks known deliveries for the same creator and test fan in that workspace. IDs shared by two creators stay separate. Botly caught all 5 exact video copies and 22 of 40 edited versions of five new synthetic clips, up from 15 edited versions in 0.15. It flagged none of 180 comparisons with different clips. Crops and trims still escape detection, so review the history before sending.

**Compare replies in Training.** Two AI reviewers scored 36 fictional conversations per round without seeing system names. The results below are points out of 72 for each reviewer.

| Round | Botly 0.16 | Botly 0.15 | Qwen3.5 9B |
| --- | --- | --- | --- |
| First test | 42 / 42 | 42 / 42 | 45 / 46 |
| Fresh retest | 49 / 49 | 48 / 48 | 45 / 45 |

Both reviewers favored 0.16 over 0.15 on one retest case and tied the other 35. The two rounds use different conversations. These scores predate the final fixes to praise and recall. The 9B model wrote 27 retest replies for Botly 0.16. The app uses rules and checks alongside the model. The weights did not change. These tests measure conversation quality, without measuring revenue.

**Daily review.** Botly Improver checks recurring issues in eligible test conversations when the app is running. Review a proposed change before enabling it for one creator. The public beta runs fictional conversations locally. All unlocks and sales are simulated. No creator accounts, billing or live messaging are connected.

## What changed in 0.15.0

**Video in the vault.** Upload a self-contained H.264 MP4, add a title and confirm a short description. Clips can run from half a second to three minutes, up to 128 MiB. Botly measures duration, picks a poster and samples nine frames locally. It uses your confirmed details to answer questions about the scene.

**Try it in Playground.** Ask how long a clip is, then ask for it by name. Prices appear on a separate card or lock. Test unlock opens the video player. Try a second session and ask for the same clip again. Look in Delivery history to reopen the original. The operator has local file access. The lock simulates a fan’s view.

**Repeat checks.** On six new synthetic videos, Botly blocked all six exact reuploads and 49 of 60 edits. It missed six trims and five off-center crops. It flagged none of 330 comparisons between different videos. These are a few generated scenes with many related edits. Check prior deliveries manually when footage has changed. Records are scoped to one creator and test fan within each test environment.

**What the beta measures.** The 9B weights are unchanged. Training still shows the 0.14 comparison, where Qwen led both blind reviews. Botly Improver can suggest holding automatic media offers for staff after repeated selection mistakes. No creator account or payment service is connected. Use fictional adults and test media. All purchases and balances are simulated.

## What changed in 0.14.0

**Photo requests.** A hesitant “send it…” now holds the attachment. Short replies like “yes” expire 30 minutes after a quote. A new, specific request is still possible. Details follow the item the fan last picked. Retrying a receipt or returning for the same photo does not create another purchase.

**Photo history.** The duplicate check recognized 211 of 252 new edits across 12 synthetic photos, up from 57 in 0.13. It caught only 7 of 36 severe crops. Visually similar photos can be flagged by mistake. Verify edited files manually and keep prior delivery records complete.

**Return visits.** If a fan mentioned an event such as a recital or a driving test, Botly can ask about it when they come back. Follow-ups use the last week of that conversation. A cancellation or reset drops the reminder. New checks cover requests to slow down, personal limits and privacy.

**Training → Compare replies.** The new comparison uses 60 fictional chats and two blind AI reviews. Both put Qwen first. Botly 0.14 gained two points in each review over 0.13, from a single conversation. The experimental adapter scored lower in both reviews. It stays out of the app. The scores were frozen before the latest fixes.

| System | First review | Second review |
| --- | ---: | ---: |
| Qwen3.5 9B | 64/120 | 70/120 |
| Botly 0.14 with base 9B | 52/120 | 57/120 |
| Botly 0.13 with base 9B | 50/120 | 55/120 |
| Botly 0.14 with LoRA 14 | 44/120 | 47/120 |

Sales, users and unlocks in this beta are simulated. These tests do not establish real-world conversion or revenue.

## What changed in 0.13.0

**Chat.** Botly responds to invitations for a playful challenge or praise. It checks for limits on nicknames and rough teasing, and avoids speaking for the creator. It can use a detail from the fan’s own story and retry a reply that lacks supporting context. Unsupported claims can still slip through.

**Training → Compare replies.** Switch between four blind tests. On the latest 32 fictional chats, both versions of Botly with 9B scored 26/64. Direct Qwen3.5 9B scored 42/64. Rules alone scored 8/64. One AI reviewer flagged one revised reply for inventing a preference. We kept the scores from before the repairs. A separate 48-chat prompt trial scored worse and was rejected. No model weights changed in this release.

**Media history.** The beta checks for cropped copies across the same fan’s known deliveries. In a test of 12 synthetic images with 23 crops each, Botly identified 136 of 276 repeats, up from 2 in 0.12.1. It caught only 35 of 168 off-center crops. Review edited photos and fill gaps in delivery history before relying on the results. Recorded practice runs now retry a temporary Chrome capture failure up to twice.

**Settings → Set up Botly 9B.** Copy the command for the installed app. Quit Botly before running it. [Model setup](https://github.com/kayro36/botly-mac-beta/blob/main/MLX.md) requires Apple Silicon, macOS 15 or newer, native Python 3.12 and 12 GB of free space. The standard download uses rules until the optional models are installed. All sales and unlocks are fictional. The app has no live account or payment connection.

## What changed in 0.12.1

**Training → Compare replies** now opens on a second blind evaluation. Switch between 24 fresh chats and the original 36. Local votes stay separate. You can inspect the original failures after the fixes.

The first gain did not repeat. In the fresh round, one AI reviewer gave Qwen3.5 9B 27/48 and the tuned model 25/48. With Botly 0.12.0 chat rules, the original model scored 20/48 and the experimental adapter scored 18/48. The app with base weights beat direct Qwen on 2 conversations, lost 8 and tied 14. These are small fictional tests. Compare the four setups within each round.

**Privacy and identity.** This patch responds to a request for secrecy without inviting personal details, answers indirect questions about who is typing, and makes clear when it cannot confirm the creator has read a message. These three fixes came after the evaluation. The scores still show the failures.

The experimental adapter remains separate. The download starts with local rules and supports optional model installation. All orders, chats and payments in Botly are simulated.

## What changed in 0.12

**Training → Compare replies** shows two answers to the same fictional fan. Choose either, a tie or neither. The app then reveals the sources. Your votes stay on this Mac and can be undone. Open the full comparison to inspect all 36 conversations.

**9B experiment.** A new LoRA adapter trained on 261 fictional examples. One blind AI reviewer scored the direct tuned model 54/72 and the direct Qwen3.5 9B base 50/72. With Botly 0.11 chat rules, the tuned model scored 37/72 against 32/72 for the original. It won ten cases, lost five and tied 21. The tuned system repeated a retired nickname. These results are preliminary. The new adapter remains experimental and is excluded from the runtime.

**Conversation fixes after scoring.** Botly drops withdrawn nicknames and old plans, distinguishes a relative’s hobby from the fan’s and recognizes corrections to upcoming events. A fan can ask for praise or end the teasing without a sales pitch. The earlier scores remain unchanged.

**Media and purchases.** Free-only instructions suppress paid attachments. A change of item after a quote triggers a new confirmation. Access questions check the test history. A price mentioned in a story about shopping no longer automatically sets a budget for photos.

All chats and unlocks in the app are simulations. No live platform, payment handling or automatic weight updates are enabled.

## What changed in 0.11

**Training → Botly Improver** shows what happens after approval. For every active rule, see how many recent Inbox drafts it changed, how many staff sent unchanged and when staff put wording back. Two reversals or two more corrections of the original issue flag a rule for review. Only distinct, opted-in test turns from the current approval count. Automatic sends and holds stay separate. You can undo the rule at any time.

**Returning conversations** can pick up a prior hobby or work shift after a gap. A quick interruption keeps the current topic. Botly handles casual openers such as “guess what” and negative answers about weekend plans. The Inbox distinguishes replies from the 9B engine and local rules. If a draft calls a person or pet a “move” or “strategy,” Botly tries one fresh reply before falling back.

**Inbox → Import history** updates multiple linked test fans for one creator. Download the CSV template, fill in the stable IDs and mark previously delivered items as `sent` or `owned`. Use `none` with an empty media ID only for a fan with no previous deliveries. Include free photos and unopened locks. Preview the changes and confirm completeness only after checking each listed fan’s full history.

* Up to 2,500 rows per file. Only use fictional test data. An unknown fan, wrong creator or unresolved item stops the entire import.
* Incomplete histories hold attachments. A repeated import makes no duplicate delivery records. Saving changed histories clears their open drafts and queued replies.
* A missing or reused vault ID can no longer erase a known file match when the original file evidence survives. Similarity checks have limits, particularly on heavily edited images.

This release uses the existing model weights. The app has no connection to a live creator account or payment provider.

## What changed in 0.10

**Training → Botly Improver** checks each creator’s last seven days of fictional activity. It runs once every 24 hours while the app is open, catches up on restart and can run immediately with **Review now**. Two separate examples of a supported pattern can lead to a proposal. Replaying one test repeatedly still counts once.

The review looks at saved rewrites, edits to drafts for test fans who opted into evaluation, failed tests, blocked selections and voice training status. It can propose trimming emoji, pet names or an optional follow-up question in casual chat. A photo mistake can lead to a proposal to hold automatic offers and quotes for staff. A hold prevents an automatic delivery. Staff still need to select the right item.

Botly replays the proposed rule against the affected outputs and checks six examples that should stay unchanged. You can approve a single rule, dismiss it or undo an active rule. Approving or undoing clears outstanding drafts for that creator. Two new examples are needed to bring a dismissed or undone proposal back. A change to the evidence invalidates a pending approval.

These are local wording and review rules. No model weights change during this process. Opening another unread chat also leaves ongoing inference intact, while stop requests, staff takeover and policy changes still interrupt it.

## What changed in 0.9

**Creator profiles.** In Settings, choose a test creator. Enter short public answers about hobbies, music, food or pets. Set a caption style, choose whether to allow emoji, and decide how to handle photos. New creators start with **Hold for review**. Existing creators keep their previous behavior until you save a profile. **Chat only** blocks attachments. **Approved media only** still checks the request and previous deliveries. The optional 9B model also takes a chat style cue.

**Returning fans.** In Inbox, choose **New chat** and expand **Returning fan or previous deliveries**. Use a fictional ID like `demo-42`. Review earlier deliveries and mark the history complete. Repeat the ID with a changed name to reopen the same creator’s thread. Unknown history blocks attachments. Review the history carefully because this beta has no live account import.

**Background replies.** Botly saves queued Inbox turns locally. It can finish a reply with the dashboard closed while the Mac app is running, and resume pending work after a restart. A stop request cancels a pending reply. Replaying a delivery does not create a new test purchase.

This release updates the app icon, navigation, chat bubbles and recording reports. The model weights are unchanged. The new checks use fictional conversations.

## What changed in 0.8

With [the optional 9B model](MLX.md), Botly can follow a thread about everyday life, pick up a joke and use a correction in the next reply. Try “i like it when you get a little bossy” and “give me an order then”. An invitation to flirt should stay in the conversation. Only a clear request for a photo can lead to a locked attachment. A price question gets a direct answer.

Typing “forget everything” cuts off earlier context for future replies. It leaves the transcript, delivery history, purchase limits and opt-outs on disk. Repeat checks now include mirrored, rotated and recompressed versions of photos. Matching is approximate.

</details>

## Try one conversation

1. Unzip the archive and open Botly.app. The app starts a private local dashboard. Leave the app running to test queued turns with the browser window closed.
2. In Playground, select **New fan**. Choose **Playful** or **Bold** for a fictional adult conversation. Say “hey”, then “my dog is called pesto”.
3. Try “i was gonna behave tonight”, “terrible 😂”, “that white dress is dangerous 😏” and “u got any more from then?”. Botly can follow the reference to the white dress. A compliment alone does not attach anything.
4. Type “lemme see”. The price appears on the unlock control. Use the test unlock to view the generated sample selfie. Start the next session and ask “whats my dogs name again?” or request the beach photo again. Open the original in **Delivery history**. Sent items stay blocked, including unpaid ones.
5. Try **Save as test** to record the expected behavior. **Forget** resets conversational recall. The transcript, delivery history, boundaries and opt-outs remain on disk.

## Record a conversation in Chrome

Open **Browser runs** and choose **Photo sale** or **Inbox sale**. Click **Run & record**. Google Chrome must be installed in Applications. Botly opens a fresh background profile and records the test tab. Each run starts in an isolated copy of the fictional workspace with the stock photo and the default voice. Personal training examples and vault uploads stay in your main workspace.

The photo test asks about the price, verifies a separate quote and requests the photo. The inbox test also replays the receipt twice to check earnings. Both tests check what happens when the fan asks again, reloads the conversation, mentions a remembered detail and opts out. Click a step to jump to that moment or download the MP4. Failed checks stay open until a completed rerun passes them. Deleting a run removes its movie and report and recalculates the check history.

A test can catch an extra offer or price without knowing whether a joke landed. Use **Rewrite** to correct the wording. Browser runs do not train on recordings or change the active model.

## Try your own test photos

In **Media vault**, choose **Add media** and select up to eight still photos, 2 MB each and 12 MB total. Choose a cover and click **Inspect cover locally** for Apple Vision suggestions. Inspect the photos yourself and confirm only details you have checked. The image reader sees the cover. A confirmed description helps the app connect “those sunglasses” with a specific set.

Try the conversation in **Playground** or **Inbox**. Prices stay on the controls. A test unlock opens a gallery. Ask again after changing sessions to check that the same test fan can still see the original without receiving a second lock. The app checks for overlapping photos, even in another bundle. Matching resized images is approximate and can miss edits or flag similar pictures. Each sandbox keeps its own delivery history per creator and fan. The entire vault is accessible to the local operator.

## Coach the replies

In Playground, click **Rewrite** on an eligible chat reply. Save your version as a test or choose **Train on this rewrite** to start an offline fit with MLX. The Training page shows each draft before and after fitting, plus four unrelated checks for repetition and tone. Review the actual text before switching voices. You can return to original LoRA 05. A new fit replaces the previous candidate. Removing a correction discards the fitted version.

## Inspect the models

Open **Training** to compare shuffled replies to 104 new fictional adult conversations. An AI reviewer graded each answer from zero to two. Scores show the versions tested before follow-up fixes. A dash means the engine was absent.

| Chats | Botly 0.7 | Botly 11 in app | Botly 9B | Direct Qwen3 4B | Direct Qwen3.5 9B |
| --- | --- | --- | --- | --- | --- |
| First 36 | 15/72 | 19/72 | — | 33/72 | — |
| Next 36 | 18/72 | 15/72 | 29/72 | 27/72 | — |
| Final 32 | 16/64 | 22/64 | 27/64 | 29/64 | 33/64 |

Botly 9B combines Qwen3.5 9B with thread memory and rules. Across 68 shared chats it scored 56/136 against 34/136 for Botly 0.7. Each had three flagged replies. Direct Qwen3 4B also scored 56/136 and had 18 flagged replies. Direct Qwen3.5 9B led on the last round, with three flags against one for Botly 9B.

We trained LoRA 11 separately on 229 fictional examples, including 60 corrections. On the first two rounds that adapter alone scored 24/72 and 22/72. It remains experimental. New workspaces prefer Botly 9B when installed and verified. Existing workspaces can select it in **Playground → Engine** and **Settings**.

### Earlier comparisons

Training also includes two earlier blind app comparisons. The same fictional conversations went to Botly 0.6, a development version of 0.7 and Qwen3 4B. An AI reviewer graded the shuffled replies before the final fixes.

| App test | 0.6 | 0.7 before review | Qwen3 4B |
| --- | --- | --- | --- |
| First 36 chats | 20/72 | 22/72 | 31/72 |
| Next 24 chats | 7/48 | 8/48 | 19/48 |

Qwen led on both. After the first review, 17 of the 18 missed replies changed. On the second set, 13 replies changed and the number of unanswered messages fell from nine to two. You can inspect the revised text. These replays are ungraded and the comparison remains open.

The model trials below compare 816 raw replies across 272 fictional chats. Expand a conversation to see the history, expectation, three responses, grades and reason. A blind AI reviewer scored each reply from zero to two. Compare within a row because each trial uses a different set of chats.

| Test | Candidate | Reference | Qwen3 4B |
| --- | --- | --- | --- |
| Banter, memory and trust, 48 cases | LoRA 10 · 34/96 | LoRA 05 · 46/96 | 40/96 |
| Reactions and callbacks, 44 cases | LoRA 09 · 43/88 | LoRA 05 · 55/88 | 41/88 |
| Teasing, memory and boundaries, 48 cases | LoRA 08 · 37/96 | LoRA 05 · 38/96 | 42/96 |
| Flirting and casual chat, 36 cases | LoRA 05 · 42/72 | LoRA 04 · 33/72 | 38/72 |
| Everyday conversation, 48 cases | LoRA 05 · 41/96 | LoRA 04 · 35/96 | 42/96 |
| Context and callbacks, 48 cases | LoRA 06 · 33/96 | LoRA 04 · 40/96 | 42/96 |

LoRA 10 trained on 331 fictional examples, including 87 new corrections. It lost to both comparison models on 48 new chats with identical prompts. It remains available for inspection as evidence. LoRA 05 is the default with the 4B installation alone. LoRA 09 used a different prompt format from 05 in the 44-case trial. Try 08 or 09 from **Engine** with MLX installed.

LoRA 05 was trained on 116 fictional examples with six additional rehearsal updates. It missed nine replies on the 36-case check. The Inbox can use it for Warm, Playful and Bold voices. Change the inbox engine in **Settings**. Select it in **Engine** on existing installations. LoRA 04 checks named purchases on the original demo catalog. Custom sets use verified details and delivery checks. LoRA 06 remains a trial. The conversation labels distinguish model replies, rules and vault actions.

## What runs

The download includes the local rules engine, voice choices, memory, a fictional vault, test purchases, evaluation evidence and locally fitted LoRA adapters. The optional generative model requires a separate [MLX installation](MLX.md) with a compatible Mac and the exact Qwen base checkpoint. A recorded score describes the test suite that produced it. It does not measure live sales or prove superiority to another product.

There is no live creator account, browser login, real payment processing or automatic promotion of new weights. No real messages are sent. Use fictional chats and test media only. The single-user workspace stores data unencrypted under `~/Library/Application Support/Botly`. Keep the local dashboard private. Command-Q in Botly quits the background service.

The app includes third-party notices in `Contents/Resources/Licenses`. This repository distributes the beta binary and its installation notes.
