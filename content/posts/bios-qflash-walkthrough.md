---
title: "Updating a launch-version BIOS with Q-Flash"
date: 2026-12-10T00:00:00-06:00
description: "I went to ask about buying more RAM, found my 6000 MT/s kit running at 4800 instead, and came out of the evening with a flashed launch-version BIOS — the decisions and the flow behind the fix."
tags: ["hardware", "homelab", "pi", "qwen4"]
draft: true
---

Today's TIL post gives my RAM speed lesson one paragraph: rated 6000, running 4800, fixed by updating the BIOS and flipping a toggle. That paragraph was hiding a whole evening — a RAM upgrade I argued myself out of, a two-year-old launch firmware, and a sequence of decisions worth writing down. The click-by-click is on the vendor's support page and in every motherboard forum; what's worth keeping is the order of operations and why it matters.

## The question that started it

I wanted more RAM, so the first step was asking the machine what it already had:

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object DeviceLocator, Capacity, Speed, ConfiguredClockSpeed
```

`Speed` is what the stick is rated for; `ConfiguredClockSpeed` is what it's actually running at. The answer:

- **Kit:** G.Skill Flare X5, part number `F5-6000J3636F16G` — 2×16 GB, rated DDR5-6000 CL36. That's an EXPO kit: 6000 only exists if you enable the memory profile in BIOS.
- **Actual:** 4800 MT/s. The JEDEC fallback default. EXPO had never been enabled, so the machine had been running at three-quarters speed the whole time.
- **Platform:** Gigabyte X870 AORUS ELITE WIFI7 (AMD X870, AM5), BIOS **F2 from Aug 2024** — the launch firmware.

So the shopping list came with a free option attached: enable EXPO and get the rated speed for zero dollars. But first, the purchase I had actually come to ask about.

## The upgrade I argued myself out of

The plan had been to add another 2×16 GB. On AM5 that's the wrong move: populate all four DIMM slots and the memory controller works much harder — 4× single-rank DDR5 typically tops out around 3600–4800 MT/s, so I would have ended up *slower per stick* than the two I already had, chasing capacity I didn't need.

The decision tree, in order of payoff:

1. **Enable EXPO, keep 32 GB.** Free, and 32 GB is plenty for what this machine does.
2. **If I genuinely needed 64 GB**, replace the kit with a 2×32 GB EXPO-6000 set rather than adding to it. Two sticks always run faster and more stably than four.
3. **Add the exact same kit** only if I must, and expect 4800–5200 with possible manual tuning.

The card stayed in my wallet. Lesson: on memory-sensitive platforms the topology is part of the spec — check the board's limits before you shop.

One smaller check along the way: are the sticks in the right slots? SMBIOS confirmed dual channel (one stick per channel), but Gigabyte labels both as "DIMM 1", so software can't tell you the exact positions. If you want certainty, count from the CPU outward: the recommended slots for two sticks are **A2/B2 — the 2nd and 4th slot**.

## Why BIOS first, EXPO second

Enabling EXPO on launch firmware is asking for trouble. The current version (F11, Feb 2026) ships AGESA 1.3.0.1e, whose notes explicitly include "Optimized performance for AMD EXPO Technology" plus general memory-compatibility improvements — and older AGESA versions were notably worse at DDR5-6000 training on AM5. So the flow has a strict order: update the firmware, load optimized defaults so the new AGESA trains memory from a clean slate, then enable EXPO Profile 1, then verify.

## What the flash looks like

The procedure itself is unglamorous and well documented, so here is just the shape of it: find the board's revision, download the matching firmware file for that revision, put it at the root of a FAT32-formatted USB stick, and flash from the BIOS itself — Q-Flash on this Gigabyte board. A few minutes, no power touches, an automatic reboot at the end. The vendor's support page has the exact clicks; the part worth internalizing is that a BIOS can't fetch its own updates, so the stick and the revision match are where people go wrong.

## The result

That evening, after the flash and the toggle, the same PowerShell check:

- Rated: 6000 MT/s. Configured: 6000 MT/s. Both sticks.

Thirty-two gigabytes of dual-channel DDR5-6000, at spec, for the price of a USB stick and ten minutes — and the upgrade I'd come to ask about turned out to be the wrong purchase. The two lessons stack: rated speed and actual speed are different numbers, and the platform's default is almost always the slow one; and the fix here was firmware and a toggle, not hardware.

---

*The one-paragraph version of this lives in [today's TIL post](/posts/things-i-learned-today-2026-12-10/).*