---
title: "TIL - your RAM is probably running slower than you think"
date: 2026-12-10T00:00:00-06:00
description: "A vendored Hugo theme that never needed its own repo, RAM quietly running below its rated speed, a mini PC that turned out to be a bad LLM server but a good 24/7 agent host, and the one where an API key got redacted mid-flight."
tags: ["til", "pi", "qwen4", "homelab", "hardware", "local-llm"]
---

Five sessions today, spanning the blog repo, a desktop BIOS update, and a tiny headless PC that ended up with a day job. The short version: most of what I "knew" about my own hardware was a default I never checked, and the most useful fix was letting go of an upgrade I wanted.

## A theme doesn't need its own repo

Started with a inventory question about this blog: was the live site still using the old theme playground folders, or the vendored copy in the repo? It's the vendored copy — `themes/mono-pop/`, committed straight into the site repo. The two standalone folders were where the design got built, and neither is referenced by anything that deploys.

I confirmed the live repo is fully self-contained: no `.gitmodules`, and the config points at the bundled theme by name only. So the real question was whether the theme *should* live in a dedicated repo. It shouldn't, at least not for this. A theme repo pays off when other people install it, when you maintain several sites that share it, or when you want theme development isolated from content iteration. For one personal blog, vendoring wins: one clone, one push, and theme changes ship with the content they were made for. The playground folders got deleted.

Lesson: "is this set up right?" is often really "do I even need this extra piece?" Check what actually references the thing before maintaining it.

## The RAM was running below its rated speed

The desktop has a 2×16 GB DDR5 kit rated for 6000 MT/s. Asking Windows what it was actually doing:

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object DeviceLocator, Capacity, Speed, ConfiguredClockSpeed
```

`Speed` says what the stick is rated for; `ConfiguredClockSpeed` says what it's running at. The answer was 4800 — the JEDEC fallback default. The EXPO memory profile had never been enabled, so the machine had been quietly running at three-quarters speed the whole time.

The fix had one wrinkle: the BIOS was the launch version, nearly two years old. Memory compatibility and EXPO training got real attention in later AGESA updates, so the order mattered — BIOS update first (from a USB stick; consumer boards don't flash themselves), then EXPO Profile 1, then re-check. Both sticks now report 6000 configured. The upgrade I'd come to ask about turned out to be the wrong purchase, too: on AM5, populating all four DIMM slots drags per-stick speed down to roughly 3600–4800, so two fast sticks beat four slower ones — topology is part of the spec. And the flash itself is unglamorous — match the firmware to the board revision, FAT32 stick, Q-Flash from the BIOS — but a BIOS can't fetch its own updates, and that's where people go wrong.

Lesson: rated speed and actual speed are two different numbers, and the platform's default is almost always the slow one. Check `ConfiguredClockSpeed` before blaming the software for slowness.

## The mini PC is not an LLM server — and that's fine

A small headless mini PC (10-core laptop-class CPU, 32 GB DDR4) sat idle, so the plan was local models. Two measurements killed it:

- **One stick, single channel.** ~17 GB/s read bandwidth, measured directly rather than trusting the spec sheet. Token generation is bandwidth-bound, and an 8B Q4 model only got ~2–3.5 tok/s.
- **The iGPU shares the same single-channel RAM**, so there was no rescue there either.

Dual channel would roughly double CPU inference, but DDR4 prices had spiked (~$200 for the right SODIMMs), so the upgrade got deferred — correctly. The pivot was a role change: the box became the 24/7 headless orchestrator instead of the brain.

One more wrinkle for the file: that machine's SMBIOS/DMI tables are broken, so `dmidecode` finds nothing at all. `lspci` and direct measurement work fine. Not every box tells you what it is; measure instead.

## An agent runtime with a fallback that flips itself back

The orchestrator runs Hermes Agent, which is best categorized as a self-hosted agent runtime — one notch broader than a coding harness. It talks to any OpenAI-compatible endpoint, including the local model server on the desktop:

```yaml
model:
  provider: custom        # any OpenAI-compatible endpoint
  default: my-local-model
  base_url: http://127.0.0.1:8080/v1
```

The design I settled on: the local model stays primary, and a cloud provider is the fallback for when the desktop is off. Hermes' fallback is **per-turn** — every new message retries the primary first — so when the desktop wakes up, local takes back over automatically. No config changes, no failover scripts, no machine-level HA. It's a home lab; the goal isn't "never go down," it's "keep working when the big PC sleeps."

Two side lessons from the provider search:

- **A subscription you own isn't always usable by the tools you want.** The Claude Pro sub can't drive Hermes at all — the docs are explicit that the Pro tier can't use the OAuth path. Read the terms before planning around a subscription.
- **Free tiers have prices too.** The Gemini free tier was rejected because the free deal trains on your data. For a fallback-only role, a no-card open router key with `$0` floor models was the cleaner start.

The worker also got the agent-hygiene treatment: no connectors, no external-call tools. An agent that runs unattended overnight shouldn't be phoning home unless you asked it to.

## Don't pipe secrets through the agent's hands

While wiring the key into the worker's env file, the obvious move — an ssh one-liner that writes the key — failed quietly. The agent harness redacts anything that looks like a secret, so a literal `***` landed in the file instead of the key. The 401s that followed were the clue.

The fix is the boring one: never carry the secret through the tool channel at all. The key lives in a mode-600 file on the target machine, and a script running *there* reads it. Related: deeply nested ssh one-liners with quotes inside quotes inside quotes are flaky; piping a script in via heredoc is both saner and more auditable.

Lesson: redaction that protects you in one direction breaks you in the other. If a write fails weirdly, check what actually landed on disk.

---

*Two folders deleted, one BIOS updated, one upgrade cancelled, one agent given a fallback it can't break, and one API key that never actually arrived where it was going. The blog's theme stays vendored; the mini PC stays up.*