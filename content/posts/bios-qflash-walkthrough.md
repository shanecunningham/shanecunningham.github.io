---
title: "Updating a launch-version BIOS with Q-Flash, step by step"
date: 2026-12-10T00:00:00-06:00
description: "I went to ask about buying more RAM, found my 6000 MT/s kit running at 4800 instead, and came out of the evening with a flashed motherboard BIOS instead — the whole procedure, written down properly."
tags: ["hardware", "homelab", "pi", "qwen4"]
---

Today's TIL post gives my RAM speed lesson one paragraph: rated 6000, running 4800, fixed by updating the BIOS and flipping a toggle. That paragraph was hiding a whole evening — a RAM upgrade I argued myself out of, a launch-version firmware update, and a ten-minute USB-stick procedure that deserved to be written down properly.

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

The options, in order of payoff:

1. **Enable EXPO, keep 32 GB.** Free, and 32 GB is plenty for what this machine does.
2. **If I genuinely needed 64 GB**, replace the kit with a 2×32 GB EXPO-6000 set rather than adding to it. Two sticks always run faster and more stably than four.
3. **Add the exact same kit** only if I must, and expect 4800–5200 with possible manual tuning.

The card stayed in my wallet. Lesson: on memory-sensitive platforms the topology is part of the spec — check the board's limits before you shop.

One smaller check along the way: are the sticks in the right slots? SMBIOS confirmed dual channel (one stick per channel), but Gigabyte labels both as "DIMM 1", so software can't tell you the exact positions. If you want certainty, count from the CPU outward: the recommended slots for two sticks are **A2/B2 — the 2nd and 4th slot**.

## Why BIOS first, EXPO second

Enabling EXPO on launch firmware is asking for trouble. The current version (F11, Feb 2026) ships AGESA 1.3.0.1e, whose notes explicitly include "Optimized performance for AMD EXPO Technology" plus general memory-compatibility improvements — and older AGESA versions were notably worse at DDR5-6000 training on AM5. The order that matters:

1. Update the BIOS.
2. Load optimized defaults.
3. Enable EXPO Profile 1.
4. Verify.

## The Q-Flash procedure

You can't download a BIOS from inside the BIOS, so this needs a USB stick. On this Gigabyte board the tool is **Q-Flash**, and the whole thing is ten minutes:

1. **Find the board revision** — printed on the PCB itself, usually near the PCIe slots (`REV 1.0` or `REV 1.2`). Gigabyte hosts separate BIOS files per revision, so get this right.
2. **Download F11** for that revision from the board's support page.
3. **Unzip it** and keep the exact filename (something like `X870EAORUSWIFI7.F11`).
4. **Format a small USB stick as FAT32** and plug it into a rear port — the black USB 2 ones if you have them, not the front panel.
5. **Copy the BIOS file to the root** of the stick, not into a folder.
6. **Reboot, press Del**, go to the **Exit** tab and start **Q-Flash**.
7. **Select the stick, select the file, confirm.** Don't touch power — it takes two or three minutes and reboots by itself.
8. **Back in BIOS: Load Optimized Defaults, then enable EXPO Profile 1** (Tweaker tab), save, and reboot.

## Three caveats worth knowing

- **BitLocker.** If device encryption is on, suspend it first or keep the recovery key handy — a firmware update can trigger a recovery prompt on the next boot.
- **The easier way is the worse way.** Gigabyte's `@BIOS` Windows app can flash from inside the OS. It's more comfortable, but Q-Flash from BIOS is the more reliable path, especially for a jump this far back (F2 → F11).
- **Brick insurance.** This board supports **Q-Flash Plus**: it can reflash the BIOS with no CPU, RAM or GPU installed, from a USB stick with the firmware renamed to `gigabyte.bin`. Worth knowing exists even if you never need it.

## The result

That evening, after the flash and the toggle, the same PowerShell check:

- Rated: 6000 MT/s. Configured: 6000 MT/s. Both sticks.

Thirty-two gigabytes of dual-channel DDR5-6000, at spec, for the price of a USB stick and ten minutes — and the upgrade I'd come to ask about turned out to be the wrong purchase. The two lessons stack: rated speed and actual speed are different numbers, and the platform's default is almost always the slow one; and the fix here was firmware and a toggle, not hardware.

---

*The one-paragraph version of this lives in [today's TIL post](/posts/things-i-learned-today-2026-12-10/).*