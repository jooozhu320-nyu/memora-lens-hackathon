# Memora Lens

### Memory for tech, sincerity for friends.

*Smart glasses that help you pick up a conversation right where you left off. Built at Worn: Smart Glasses Hackathon, NYC, November 20–21, 2026.*

> This is my fork of [DonYuen231/MicroLumin_Hackathon](https://github.com/DonYuen231/MicroLumin_Hackathon), where the code is published as "Recall". I was the product lead and Don Yuen built the software. The product story below is mine; Don's technical write-up follows it unchanged.

## Where the idea came from

I'm building [Wave](https://afterglow-mu-nine.vercel.app/) (formerly Afterglow), a follow-up assistant for people who meet a lot of people at events. While building it, I kept seeing the same pattern: people go to networking events all the time, but very few of those meetings turn into real connections.

One reason is simple. Most meetings are one-offs. A few weeks later you can't remember their name or what you talked about, so the next time you meet, it feels like meeting for the first time. The conversation restarts at "So, what do you do?"

Two moments decide whether a connection grows:

| Moment | What goes wrong | What helps |
| --- | --- | --- |
| **After you meet** | You mean to follow up, but you don't | **Wave** drafts a natural follow-up you send from your own iMessage |
| **When you meet again** | You remember the face, but not the conversation | **Memora Lens** quietly reminds you what you talked about last time |

Wave helps you follow up. Memora Lens helps you recall. Together they turn a one-time meeting into a relationship.

## What it feels like

You run into someone you met a month ago. Instead of "Nice to see you again," you ask, "How did the move to Brooklyn go?" They feel remembered, and you skip the awkward restart.

## My role: Product Lead

- **Originated the idea** from what I learned building Wave, and defined the target user: people who meet many people at events and want those meetings to last.
- **Set the product direction:** the glasses remember for you, so you can stay in the conversation instead of typing notes afterwards.
- **Mapped the end-to-end flow** the team built against: capture → private profile on your phone → recognition → a gentle reminder.
- **Validated the user need and market demand** for a "memory for people" product.
- **Created the pitch deck and led the final presentation**, running the live demo on the MicroLumin M6 glasses together with Don.

## Team

| Name | Role | Contribution |
| --- | --- | --- |
| Jo Zhu | Product Lead | Idea, product direction, user flow, pitch deck and presentation |
| Don Yuen | Technical Lead | Spec, backend, phone app and glasses app |
| Morrison | SDK & Hardware | Explored the M6 SDK and set up Developer Mode on the glasses |
| ET | Glasses Engineer | Glasses app development and on-device testing |

---

# Technical write-up, by Don Yuen

*Don's original README, unchanged except for heading levels. "I" below refers to Don.*

## Recall: Giving Smart Glasses a Memory for People

*Built by Don Yuen at Worn: Smart Glasses Hackathon, NYC, November 20 to 21, 2026.*

[Build and install](BUILD.md) · [User guide](docs/USER_GUIDE.md) · [API reference](docs/API.md)

Recall helps you remember the people you meet. It records a conversation on smart glasses, turns it into a private profile on your phone, and brings that profile back the moment you see the person again.

### The problem

Networking runs on memory, and memory fails at the worst moment. You recognize someone across the room, but you can't place their name, what they work on, or what you promised to send them.

Contact apps don't solve this, because they need you to stop and type after every conversation. The hackathon's theme was "Second nature": wearable AI that works so naturally it disappears. I wanted the glasses to handle remembering, so the wearer could stay in the conversation.

### What I built

Recall is a three-part system that runs on the MicroLumin M6 glasses, an Android phone, and a small backend.

| Part | What it does |
| --- | --- |
| **Glasses app** | Listens offline for a greeting, takes photos, records audio, and shows a compact card |
| **Phone app** | Acts as the hub: syncs captures, matches faces, stores people, and schedules follow-ups |
| **Backend** | Creates face vectors, transcribes audio, and writes validated profiles, while storing nothing |

The core loop has four steps:

1. **Capture.** The wearer taps or says "Hello, nice to meet you." The glasses take three photos, announce the recording, and save the audio.
2. **Understand.** The phone sends the capture through three backend calls: face embedding, speaker-labeled transcription, and profile generation.
3. **Follow up.** If the conversation included a promise, Recall schedules a reminder with a draft. It never sends the message itself.
4. **Recognize.** When the wearer sees the person again, one tap shows their name, context, and anything to avoid.

### Key design decisions

**The phone is the hub.** The glasses have a small battery and overheat under sustained load, so they do no face processing. They capture still photos and audio, then hand off the work. People, profiles, and face vectors all live on the phone.

**The backend is stateless.** It has no database and doesn't log images, audio, or transcripts. Each endpoint does one short job, which also keeps every request under Cloudflare's 100-second limit.

**Recognition is closed-set.** Recall compares a face only against people the wearer has already saved. An unknown face returns "no match," and nothing is ever looked up online.

**The model is not trusted.** Each profile must pass server-side checks for structure, length, and content. A reply that fails goes back to the model with the specific error, up to two times. The server also owns fields the model shouldn't control, such as encounter history and "since you met" updates.

**Transcripts are treated as untrusted input.** Someone in a recording could say "ignore your instructions." The prompt keeps transcript text in escaped data blocks, separate from the rules.

**Recording is deliberate and audible.** The M6 has no recording light, so Recall plays a beep and says "Recording started." A voice-started recording is discarded unless a face is confirmed.

### What was hard

**Speaker attribution.** A profile is only useful if it describes the right person. Early tests put the wearer's own project into the other person's topics and added a feeling nobody had stated. I tightened the prompt and added server-side checks around those failures.

**Unreliable model metadata.** The transcription model produced good text and speaker labels, but it reported one 59-second clip as 68 seconds. The backend now measures duration from the audio itself and repairs timestamps.

**Connectivity on real hardware.** The original design linked the glasses to the phone over a Wi-Fi hotspot, but that link dropped during testing. I built a USB bridge script that restores the connection automatically when a cable is replugged, and made it the demo setup.

**Voice in a loud room.** Short wake words misfire at a busy event. Recall requires the full phrase "Hello, nice to meet you" and ignores greetings during a recording and for five seconds after it.

### Results

These results come from testing during the hackathon. The sample media was not captured on the M6, so real-world accuracy will differ.

| Check | Result |
| --- | --- |
| Backend test suite | 161 passed, 1 skipped (needs local ffmpeg) |
| End-to-end container checks | 27 of 27 passed |
| Face similarity, same person | 0.951 on a sample photo pair |
| Face similarity, different people | 0.027, against a 0.45 match threshold |
| Speaker labeling | 89% to 96% of speech correct across 3 runs on a real 30-second call |
| Speech coverage | At least 98% across the same 3 runs |

### What was simulated

- "Since you met" updates come from a fixture file, not live social media.
- Periodic profile refresh is not implemented.
- The iPhone app was not built.

### Responsible use

A product that recognizes faces and records conversations carries real risk, and a hackathon prototype doesn't resolve it.

- **Consent is unsolved.** Some US states require everyone's consent to record. A spoken notice is not consent, and a release would need a real consent flow.
- **Bystanders are a risk.** The microphone can't tell who said a phrase, so a nearby greeting could start a recording.
- **Face data is sensitive.** Laws such as Illinois BIPA regulate biometric data. Local storage and closed-set matching reduce the risk but don't remove it.
- **Third-party processing remains.** Audio and transcripts go to external speech and LLM providers.
- **Licensing limits commercial use.** InsightFace's pretrained models are for non-commercial research.

### What's next

1. Build a consent flow that works for both people.
2. Make the glasses-to-phone link reliable without a cable.
3. Support group conversations.
4. Replace the simulated refresh with links people choose to share.
5. Move to a commercially licensed face model.
6. Port the phone hub to iPhone.

### Built with

Python, FastAPI, Pydantic, InsightFace, ffmpeg, Docker, Kotlin, Jetpack Compose, Ktor, Room, WorkManager, NanoHTTPD, Vosk, GLM 5.3, MiMo v2.6 Pro, and Claude Code.

### License

Recall is source-available under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Commercial use requires separate permission. Third-party components and models keep their own licenses.
