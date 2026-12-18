<div align="center">

# Nyx

**A voice-first AI assistant for Windows and Android that actually runs your PC.**

**No subscriptions. Your files and personal data never leave your PC.**

Its AI decisions run on **[Jev](https://docs.typesafe.ai/introduction)**, TypeSafe's decision model, at a fraction of a cent per command.

<!-- TODO: demo GIF here — say a command → the island reacts → it happens. Example: ![Nyx demo](media/demo.gif) -->

`Rust` · `Tauri 2` · `TypeScript` · `Kotlin` · `Jetpack Compose` · `Jev` · `Whisper` · `WASAPI` · `AES-256-GCM`

</div>

---

## What is Nyx?

Nyx is a personal assistant that lives in a small "island" at the top of your screen and does things on your PC
when you talk to it. It opens apps, drives your browser and YouTube, joins your Discord voice channel, fills in
PDF forms, streams audio between your PC and your phone, and runs your automations. You can do it hands-free
("Nyx, …"), with push-to-talk, by typing, or from your phone.

Most assistants are chat windows in someone else's cloud. Nyx is the other way round: it runs **on your
machine**, it **acts** instead of just answering, and it only reaches for an AI model when a command really needs one.
When it does, it asks Jev, a decision model that returns a typed answer with a confidence score instead of
free-form text, which is exactly what deciding "which app did you mean?" needs.

### Try saying

| You say | Nyx does |
|---|---|
| "open Brave and search for RTX 5070 reviews" | Opens Brave (or reuses the window) and searches, in the same tab |
| "lofi beats on YouTube" · "pause" · "skip forward 30 seconds" · "speed up" | Plays and controls YouTube, even in a background tab |
| "close the Reddit tab" · "switch to the Gmail tab" · "reopen the closed tab" | Manages your browser tabs by name |
| "switch to Discord" · "close Spotify" · "open Task Manager" | Opens, focuses or closes any app or window |
| "join voice" · "mute" · "deafen" | Joins your Discord voice channel and mutes or deafens you |
| "good morning" | Shows your morning briefing |
| "show vitals" | Pins your PC's live vitals in the island |
| "play Marvel Rivals" | Opens Steam and launches the game |
| "shut down" | Asks first ("say yes"), then does it |
| "scratch that" | Undoes what it just typed |

One sentence can carry several commands, and Nyx understands English and Hindi.

## Why it's different

| | **Nyx** | Typical cloud assistant |
|---|---|---|
| **Cost** | No subscription. Most commands use no AI at all; the rest cost a fraction of a cent on Jev ([see below](#what-it-costs)) | Monthly plan for the full experience |
| **Your data** | Files, documents, form details and phone traffic stay on your PC. The model only sees what a command needs, with personal details swapped for placeholders | Your conversations are processed in the vendor's cloud |
| **Does things** | Controls apps, windows, browser tabs, YouTube, Discord voice, media keys and power, and drives your phone | Mostly answers in a chat window |
| **Speed** | Rule commands run instantly; only unclear ones reach the model | Every request is a round trip |
| **Your phone** | A companion Android app: talk to your PC from your phone, use it as a remote, stream audio both ways | Separate app, separate account |
| **Extensible** | Your own n8n workflows, a browser extension, new voice rules | Whatever the vendor ships |

## What it costs

Most of what you say never touches an AI: the rule engine handles it on your PC for free. Only unclear sentences
go to [Jev](https://docs.typesafe.ai/introduction), which costs **$0.042 per million input tokens, and its answers are free**.

| | Per month |
|---|---|
| ChatGPT Plus | $20.00 |
| Microsoft 365 Premium (Copilot's paid tier) | $19.99 |
| **Nyx, rule commands only (no API key)** | **$0** |
| **Nyx, everyday use** (about 100 AI decisions a day) | **about $0.19** |
| **Nyx, heavy use** (about 1,000 AI decisions a day) | **about $1.89** |

<sub>Nyx figures assume a generous 1,500 input tokens per decision, at Jev's OpenRouter price ($0.042 / 1M input
tokens, output free). Subscription prices are US list prices as of December 2026. Speech recognition runs
locally, so it adds nothing.</sub>

## Features

### 🎙️ Voice control
- **Hands-free with a wake word ("Nyx")**, or hold **Right Shift** to talk. Typed commands work exactly like spoken ones.
- **Speech recognition runs locally** (Whisper on your PC). Your live words show in the island as you speak.
- **Hybrid command engine:** a fast rule engine handles anything it recognises (installed apps, open windows,
  known sites, tabs, media) instantly with no model. Only unclear sentences go to Jev, which gets a
  shortlist of real targets (matched by how they sound) and must clear confidence gates:
  **run it**, **ask** ("Did you mean Discord? Say yes"), or **ignore it** (so background talk does nothing).
- **Safety built in:** power actions need a spoken "yes", and quitting Nyx ends every process it started.

### 🏝️ The island
- An animated companion in a dynamic island at the top of the screen, with slides for **PC vitals**,
  **Discord**, **weather** and **live lyrics**.
- **Drop a file on it:** a PDF offers "Edit / fill in" or "Convert file", and a file wheel sits right in the island.
- Themes and colour palettes, a command bar, and an animated orb card.

### 🌐 Browser, YouTube and apps
- A **Brave extension** gives Nyx your tabs: close, switch, mute or reopen tabs by name, plus full YouTube control
  (speed, captions, full screen, volume) without focusing the tab.
- Opens any Start-menu app, switches between windows, types into the most likely text box when you ask it to,
  and has a first version of on-screen control.

### 📝 Form Filler (PC and Android)
Fill in any PDF form in minutes, with your personal details filled for you, and without those details ever
leaving your device.

- **Finds the boxes itself, with no AI.** Nyx reads what each page actually draws: rectangles become text boxes,
  small squares become checkboxes, long lines and `_____` become write-on lines. Each box is named from the
  words around it, and frames full of printed text are ignored.
- **Fills in *your* details, and only where they belong.** Your name, surname, address, passport and driver's
  licence number go into boxes that clearly ask for them. Nyx deliberately skips look-alikes such as an emergency
  contact's name, a landlord's address or "how long at this address".
- **You fill the rest:** type into any box, tick checkboxes, add text anywhere on the page. Tab follows reading
  order, and pages zoom.
- **Saves a clean, filled PDF** (a new copy, never over the original) to your Downloads folder or a folder you choose.
- **Drop a PDF on the island** and choose **Edit / fill in** or **Convert file**. Or just say "fill a form".
- **On Android:** the same engine runs in the app. Share or open any PDF with Nyx, fill it on the phone, and fix
  anything the detector got wrong with an on-phone editor: **add or remove boxes, stamp ticks, and draw your
  signature**. Forms that already have fillable fields can be edited directly, and there's a PDF ↔ text converter.
- **Private by design:** "My details" are stored encrypted by Windows (Credential Manager), never in a file. If an
  AI is ever involved, it sees placeholders like `:NAME:` and `:ADDRESS:`, which are swapped back on your device.

### 📱 Android companion
- A Kotlin / Jetpack Compose app that pairs with your PC over **certificate-pinned TLS** (no cloud account),
  on your Wi-Fi or remotely through Tailscale or a relay.
- Say commands into your phone and the PC runs them; media remote, PC status, and the Form Filler on the go.

### 🔊 Nyx Audio Hub
Use your phone as wireless speakers or headphones for your PC, or play your phone's sound through your PC,
over your own Wi-Fi with no cables, accounts or cloud.

- **PC → phone:** whatever your PC plays (a game, a video, a call) streams live to your phone and out through
  whatever is plugged into or paired with it, from wired earphones to Bluetooth buds or the phone speaker. Nyx
  sizes its buffer to that output (lower latency on wired, more headroom on Bluetooth).
- **Phone → PC:** your phone's own sound (a browser, a game, a video) plays through your PC's speakers or headset.
  It **follows your PC's output**: plug in or unplug headphones mid-stream and the sound moves with you.
- **Dual Audio:** your PC keeps playing on its own output while it streams, so two people can listen at once.
- **Audio Overlap:** let your phone's own sounds (a reel, a notification) mix into the PC stream instead of pausing it.
- **Shows where the sound is playing** ("Playing on Bluetooth", "Playing on Speakers"), on both devices.
- **Control it from either side:** the phone app and the PC's Audio Hub tab both start and stop streams, pick the
  direction and toggle Overlap, and stay in sync.
- **Secure:** every packet is encrypted, and opening a channel needs your fingerprint on the phone
  ([details below](#how-the-connection-is-kept-safe)).

### ⚙️ Automations
- **n8n workflows** you can trigger by voice ("open workflow").

## Architecture

```mermaid
flowchart LR
  subgraph PC["Windows PC — Nyx (Tauri 2: Rust + TypeScript)"]
    MIC[Microphone] --> STT["Whisper<br/>(local speech-to-text)"]
    STT --> RULES["Rule engine<br/>(instant, no AI)"]
    RULES -- unclear --> LLM["Jev decision model<br/>(TypeSafe, via OpenRouter)<br/>gates: run / ask / ignore"]
    RULES --> ACT["Actions: apps, windows,<br/>media keys, power, Discord, n8n"]
    LLM --> ACT
    ACT --> EXT["Brave extension<br/>(tabs, YouTube)"]
    UI["Island + hub window"]
    AUD["nyx-audio-pc<br/>(WASAPI capture/playback)"]
    JOB["Windows Job Object<br/>(every helper dies with Nyx)"]
  end
  subgraph PHONE["Android — Nyx (Kotlin + Compose)"]
    PAPP["Voice, remote,<br/>Form Filler, Audio"]
  end
  PAPP <-- "pinned TLS link<br/>(LAN, Tailscale or relay)" --> RULES
  PAPP <-- "UDP, AES-256-GCM<br/>key from pairing (HKDF)" --> AUD
```

## How the connection is kept safe

Your phone can control your PC, and your PC's sound can play on your phone, so the link between them is built to
be trusted by nothing except the two devices you paired: no accounts, no cloud login, no third-party server that
can read anything.

### 1. Pairing with a QR code
- When you pair, the PC shows a QR code. It holds the PC's address and port, the **SHA-256 fingerprint of the PC's
  own TLS certificate** (a self-signed certificate it creates once), a **random secret token made fresh for this
  pairing**, and the PC's name.
- The phone scans it in-app (CameraX + zxing, no Google Play services), **shows you which computer it is, and asks
  you to confirm** before pairing. The camera is only used on that screen, and nothing from it is stored or sent.
- Nothing is exchanged through any server: the QR code goes from your screen straight to your phone's camera.
- The token is stored **encrypted with a key from the Android Keystore** on the phone and in the OS key store on
  the PC. Unpairing on either side deletes it.

### 2. The encrypted line
- Every connection is **TLS 1.2/1.3**, with **certificate pinning**: the phone uses no certificate authority and
  accepts exactly one certificate, the one whose fingerprint it scanned. Someone on the same Wi-Fi pretending to
  be your PC (a man-in-the-middle) is rejected before anything is sent.
- Only *inside* that encrypted tunnel does the phone present the pairing token. A wrong token is refused.
- **Flood protection:** before a caller proves who it is, the PC limits how many unfinished connections it can
  hold (2 per address, and strangers share half the slots), so your paired phone can always get in.
- **What the phone can do is limited on purpose:** it can only ask for what Nyx already does by voice, at most 40
  messages a minute, and it can never shut down, restart or quit anything.

### 3. Away from home: the end-to-end encrypted relay
When your phone isn't on your home network, the same conversation can travel through a small relay you deploy on
your own Cloudflare account. The relay only forwards sealed frames and **never holds a key that can decrypt them**.
- Pairing adds a 256-bit secret key that only the phone and PC know. Separate keys for authentication, joining a
  room and the session itself are derived from it with **HKDF-SHA256**.
- Each connection starts with a handshake: both sides send fresh random nonces signed with **HMAC-SHA256**, so a
  recorded handshake can't be replayed. Then each direction gets its **own AES-256-GCM key**.
- Every frame carries a counter that must go up by exactly one, so replayed, dropped or reordered frames end
  the session. Frames are padded to fixed sizes, so even their length gives nothing away.
- The relay refuses all traffic unless it has an access key configured (it fails closed).

### 4. Audio encryption
- The Audio Hub has its **own key, derived on both devices from the pairing** with HKDF-SHA256 (the token as
  input, the certificate fingerprint as salt). The key is never typed, sent or written to disk.
- **Every audio packet is sealed with AES-256-GCM** using a random nonce. A packet that doesn't verify is dropped,
  so nothing else on the network can listen in or inject sound.
- The PC side (Rust) and the phone side (Kotlin) are verified to produce **byte-identical keys** against a shared
  test vector.

### 5. Your fingerprint opens the channel
- Opening any audio channel, in either direction, needs **your fingerprint (or screen lock) on the phone**. That
  includes streams started from the PC, so a compromised PC can't silently open your phone's audio.
- Sending the phone's sound to the PC also shows Android's own screen-capture consent; Nyx uses only the audio.

<sub>The QR pairing, the pinned-TLS link and the relay protocol come from Coucou's Android link. Nyx builds its
phone voice control, the encrypted Audio Hub and the fingerprint gate on top of that same pairing.</sub>

## Engineering highlights

- **Hybrid intent routing.** Deterministic rules first, Jev only as a fallback, with a sound-alike shortlist
  and confidence gates. Common commands are instant and free, and misheard speech asks instead of acting.
- **A security model with no accounts.** Pairing pins the PC's certificate. The audio key is derived from that
  pairing with HKDF-SHA256 on both ends: Rust on the PC, Kotlin on the phone, verified byte-identical against a
  shared test vector. Every audio packet is AES-256-GCM sealed, so nothing else on the network can listen or
  inject sound.
- **Privacy by placeholder.** Personal details never reach an AI model; it works with tokens like `:NAME:` that
  are filled back in locally.
- **Low-level Windows audio.** WASAPI loopback capture and render in Rust, an event-driven playback loop that
  rebuilds itself on the new default device when outputs change, plus Android MediaProjection and
  AudioPlaybackCapture in a foreground service.
- **Process hygiene.** No Windows services, scheduled tasks, startup entries or background updaters. Every
  helper runs inside a Job Object, so quitting Nyx, or a crash, leaves nothing behind.
- **Three platforms, one product:** a Rust/TypeScript desktop app, a Kotlin Android app and a Chromium extension
  that share one protocol.

## Tech stack

| Area | Tech |
|---|---|
| Desktop | Rust, Tauri 2, TypeScript, Vite |
| Android | Kotlin, Jetpack Compose, MediaProjection, BiometricPrompt, foreground services |
| Voice and AI | Whisper (local speech-to-text), rule engine, [Jev](https://docs.typesafe.ai/introduction) (TypeSafe's decision model, via OpenRouter; bring your own key) |
| Audio | WASAPI (`wasapi` crate), AudioTrack / AudioPlaybackCapture, UDP |
| Security | Certificate-pinned TLS (rustls), HKDF-SHA256, AES-256-GCM (`ring`, `aes-gcm`, `javax.crypto`) |
| Integrations | Brave / Chromium extension, Discord, n8n, Tailscale, mDNS |
| Platform | Windows Job Objects, Win32, Windows Credential Manager for keys |

## Status

Nyx is a personal project in active development. The source is private; access is available on request for
interviews. <!-- TODO: contact link / email -->

## Acknowledgements

Nyx began as a fork of **[Coucou](https://github.com/Louis-CFM/coucou)** by Louis Raillé, an open-source notch
companion released under the MIT License. Nyx builds on its desktop shell (the island, the hub window and
its agent-session features), and its MIT license and copyright notice are kept in the source. The names
"Coucou" and "Mochi" and the Mochi character artwork belong to Louis Raillé and are not part of Nyx's branding.

Nyx's decision logic follows [jev-voice-computer-use](https://github.com/Ayushmaniar/jev-voice-computer-use) by
Ayushmaniar (MIT License; notice kept in the source). AI decisions run on [Jev](https://docs.typesafe.ai/introduction) by TypeSafe.

Speech recognition uses OpenAI's open-source Whisper model, run locally.

---

<div align="center">

Built by **Aditya** <!-- TODO: full name, LinkedIn, portfolio -->

</div>
