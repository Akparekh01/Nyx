<div align="center">

# Nyx

**A voice-first AI assistant for Windows and Android that actually runs your PC.**

**No subscriptions. Your files and personal data never leave your PC.**

<!-- TODO: demo GIF here — say a command → the island reacts → it happens. Example: ![Nyx demo](media/demo.gif) -->

`Rust` · `Tauri 2` · `TypeScript` · `Kotlin` · `Jetpack Compose` · `Whisper` · `WASAPI` · `AES-256-GCM`

</div>

---

## What is Nyx?

Nyx is a personal assistant that lives in a small "island" at the top of your screen and does things on your PC
when you talk to it. It opens apps, drives your browser and YouTube, joins your Discord voice channel, fills in
PDF forms, streams audio between your PC and your phone, and runs your automations. You can do it hands-free
("Nyx, …"), with push-to-talk, by typing, or from your phone.

Most assistants are chat windows in someone else's cloud. Nyx is the other way round: it runs **on your
machine**, it **acts** instead of just answering, and it only reaches for an AI model when a command really needs one.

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
| **Cost** | No subscription. Most commands use no AI at all; the AI fallback uses your own pay-as-you-go key | Monthly plan for the full experience |
| **Your data** | Files, documents, form details and phone traffic stay on your PC. The model only sees what a command needs, with personal details swapped for placeholders | Your conversations are processed in the vendor's cloud |
| **Does things** | Controls apps, windows, browser tabs, YouTube, Discord voice, media keys and power, and drives your phone | Mostly answers in a chat window |
| **Speed** | Rule commands run instantly; only unclear ones reach the model | Every request is a round trip |
| **Your phone** | A companion Android app: talk to your PC from your phone, use it as a remote, stream audio both ways | Separate app, separate account |
| **Extensible** | Your own n8n workflows, a browser extension, new voice rules | Whatever the vendor ships |

## Features

### 🎙️ Voice control
- **Hands-free with a wake word ("Nyx")**, or hold **Right Shift** to talk. Typed commands work exactly like spoken ones.
- **Speech recognition runs locally** (Whisper on your PC). Your live words show in the island as you speak.
- **Hybrid command engine:** a fast rule engine handles anything it recognises (installed apps, open windows,
  known sites, tabs, media) instantly with no model. Only unclear sentences go to an AI model, which gets a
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
- Fills real PDF forms (AcroForm) from your saved **"My details"**, which **stay on your device**. When an AI
  helps match fields, it sees placeholders like `:NAME:`, never the real values.
- An on-phone editor to add or remove boxes, plus a marker to sign and tick.

### 📱 Android companion
- A Kotlin / Jetpack Compose app that pairs with your PC over **certificate-pinned TLS** (no cloud account),
  on your Wi-Fi or remotely through Tailscale or a relay.
- Say commands into your phone and the PC runs them; media remote, PC status, and the Form Filler on the go.

### 🔊 Nyx Audio Hub
- **PC → phone:** your PC's sound plays on your phone and its headphones, live.
- **Phone → PC:** your phone's sound plays on your PC, and it **follows the PC's output** when you plug in or
  unplug headphones.
- **Dual Audio** (PC and phone at once) and **Audio Overlap** (phone apps mix into the stream).
- **End-to-end encrypted** (AES-256-GCM). The key is derived from the phone pairing, so nothing is ever typed or sent.
- **Opening a channel needs your fingerprint on the phone**, even when it's started from the PC.
- Full controls on **both** the phone and the PC, kept in sync.

### ⚙️ Automations
- **n8n workflows** you can trigger by voice ("open workflow").

## Architecture

```mermaid
flowchart LR
  subgraph PC["Windows PC — Nyx (Tauri 2: Rust + TypeScript)"]
    MIC[Microphone] --> STT["Whisper<br/>(local speech-to-text)"]
    STT --> RULES["Rule engine<br/>(instant, no AI)"]
    RULES -- unclear --> LLM["AI decider<br/>(OpenRouter, your key)<br/>gates: run / ask / ignore"]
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

## Engineering highlights

- **Hybrid intent routing.** Deterministic rules first, a model only as a fallback, with a sound-alike shortlist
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
| Voice and AI | Whisper (local speech-to-text), rule engine, OpenRouter (bring your own key) |
| Audio | WASAPI (`wasapi` crate), AudioTrack / AudioPlaybackCapture, UDP |
| Security | Certificate-pinned TLS (rustls), HKDF-SHA256, AES-256-GCM (`ring`, `aes-gcm`, `javax.crypto`) |
| Integrations | Brave / Chromium extension, Discord, n8n, Tailscale, mDNS |
| Platform | Windows Job Objects, Win32, Windows Credential Manager for keys |

## Roadmap

- **Nyx Network:** a multi-network download manager (Wi-Fi plus your phone's mobile data at once), and a
  **Steam mode** that routes Steam's downloads through a virtual "Nyx Network" adapter and splits them across
  links. Testing showed Steam opens 16 parallel download connections, which is exactly what this needs.
- **Wireless device batteries** (mouse, headset, controller) in the island, with low-battery alerts.

## Status

Nyx is a personal project in active development. The source is private; access is available on request for
interviews. <!-- TODO: contact link / email -->

## Acknowledgements

Nyx began as a fork of **[Coucou](https://github.com/Louis-CFM/coucou)** by Louis Raillé, an open-source notch
companion released under the MIT License. Nyx builds on its desktop shell (the island, the hub window and
its agent-session features), and its MIT license and copyright notice are kept in the source. The names
"Coucou" and "Mochi" and the Mochi character artwork belong to Louis Raillé and are not part of Nyx's branding.

Speech recognition uses OpenAI's open-source Whisper model, run locally.

---

<div align="center">

Built by **Aditya** <!-- TODO: full name, LinkedIn, portfolio -->

</div>
