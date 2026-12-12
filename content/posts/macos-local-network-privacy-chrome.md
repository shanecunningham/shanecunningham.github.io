---
title: "When Chrome Can't Reach Your LAN: macOS Local Network Privacy"
date: 2026-12-11T19:00:00-06:00
description: "Chrome showed ERR_ADDRESS_UNREACHABLE for a LAN dashboard that Safari and curl reached fine — macOS Local Network privacy was blocking the app, and fixing it took an OS upgrade just to make the reset possible."
tags: ["macos", "networking", "pi", "qwen4"]
---

I run [Beszel](https://beszel.dev), a lightweight server monitor, on a homelab Ubuntu box. One night the dashboard wouldn't load in Chrome: *"This site can't be reached — ERR_ADDRESS_UNREACHABLE."* Safari opened it fine. `curl` from Terminal returned headers without complaint. I'd seen this pattern with other LAN endpoints before and assumed it was a Chrome problem every time. It wasn't. It was macOS — and this time I actually chased it down.

## The clue was in the error name

ERR_ADDRESS_UNREACHABLE isn't Chrome inventing something. It's the browser's rendering of a failed `connect()` syscall — specifically `EHOSTUNREACH` (errno 65). The connection was refused by the machine's own kernel before a single packet left the network interface. When the kernel says "host unreachable" about a host that is demonstrably up — reachable from Safari and curl on the same machine, over the same Wi-Fi — the problem is OS-level policy, not the network and not the browser.

That reframe is most of the lesson. The trail from there was the fun part.

## Why some traffic got through

A netlog capture taken during a failed load confirmed the connect being refused locally. Then the asymmetries piled up, and they looked random at first:

- The router's admin page (`192.168.1.1`) loaded fine in Chrome. The server's dashboard did not.
- Safari: fine. Terminal with curl: fine. Chrome: blocked.

Apple's tech note [TN3179, "Understanding local network privacy"](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) explains all of it. macOS has a privacy gate called **Local Network**: apps need explicit permission to make outgoing connections to "local network addresses" — devices reachable on-link through a broadcast-capable interface. The check happens deep in the kernel's network stack, which is why the failure presents as a routing error instead of a permission error.

Every asymmetry lined up:

- **The router worked:** per TN3179, traffic to a local DNS server or network proxy is exempt. My router is also my DNS server, so it slipped past the gate.
- **Safari worked:** Apple's own first-party apps are exempt.
- **curl worked:** connections made from a shell are attributed to the terminal app, which already had access. Chrome — a third-party app with a stale permission — was the only thing in the house standing at the gate.

Chrome wasn't broken. It was the only app that had to knock.

## Why it stayed broken

The Local Network privilege is keyed to the app's code signature and executable UUID. That's reasonable in principle, but it means an app auto-update that replaces the binary can **orphan** a previously granted permission: the OS sees a "new" build and the old grant no longer matches. This is a known recurring pattern — the same failure mode has been reported taking down Finder extensions and other apps after OS updates, with System Settings still cheerfully showing the app as allowed.

The nasty part on my install: once Chrome's privilege had gone into a denied/orphaned state, macOS 27.0 gave me **no way to reset it**. The +/− controls in System Settings → Privacy & Security → Local Network only appeared in 27.2 (an open Feedback entry covers the missing UI — FB14944392), and `tccutil` rejects the service on that platform. So the denial was sticky. Restarts, incognito windows, flag resets, brand-new profiles — none of it could touch a kernel-level block with no reset path. That's why this had been haunting my LAN endpoints for months, and why every Chrome-side fix I tried did nothing.

## The fix

The OS upgrade that restored the reset UI (27.2.1) made the actual fix almost embarrassingly simple:

1. System Settings → Privacy & Security → **Local Network** → select **Google Chrome** → click the **−** (remove) button to reset it to *undetermined*. If Chrome isn't in the list, that's fine — it just means there's no stale entry to clear.
2. Fully quit Chrome (⌘Q), then reopen it.
3. Load the dashboard URL. The system prompt — *"Google Chrome would like to connect to devices on your local network"* — appears. Tap **Allow**.

The order matters: do the removal *before* loading the URL, or the stale denied state just fails silently again.

## The version that doesn't recur

Per-app privileges are fragile against auto-updates, so there's a durable option: exempt the subnet from the privacy gate entirely. Since macOS 15.5 you can grant blanket exemptions for IP ranges, applied system-wide:

```sh
# Wi-Fi (the interface on my Mac)
sudo defaults write com.apple.network.local-network AllowedWiFiLocalNetworkAddresses -array "192.168.1.0/24"

# Ethernet, if you're wired
sudo defaults write com.apple.network.local-network AllowedEthernetLocalNetworkAddresses -array "192.168.1.0/24"
```

Reboot, and connections to that range work regardless of what state any app's privilege is in. The trade-off: you're weakening the privacy gate for that subnet — any app can now reach devices on it without a prompt. Keep the range as small as you can manage; a /24, not a /16.

Two caveats worth knowing. First, these exemptions aren't scoped to a particular network — they're keyed to the IP range, so if you connect to a hotel or conference network that happens to use the same range (192.168.1.x is a very common default), every app on your Mac gets promptless on-link access there too. Second, Apple positions this feature for site administrators and CI machines — controlled environments — not necessarily for a laptop that travels. If your threat model includes untrusted networks, the per-app grant is the safer choice; the subnet exemption is a convenience you're accepting the cost of.

I went with the reset path first because it's the surgical option, but the subnet exemption is the fix that survives future Chrome updates, and it's parked in my notes for next time.

To be clear: I'm not advocating for this — I'm noting it exists. The knob is real and documented, but it's a genuine security trade, and for most people the per-app reset is the right first move. I've kept the command around for the day a privilege breaks again, not as advice.

## Takeaways

- **`ERR_ADDRESS_UNREACHABLE` for a service that's demonstrably up means look below the browser.** A kernel refusing `connect()` is a policy signal, not a network fault.
- **"Works in Safari and curl, fails in Chrome" is the classic macOS Local Network privacy signature.**
- **Privileges keyed to code signatures can be orphaned by app auto-updates.** When an app keeps "losing" a permission it never asked to lose, suspect the update cycle.
- **When the OS gives you no UI to reset a privacy decision, your options are: upgrade the OS, or exempt the range.**

I worked this one out with an agent (pi), which pulled the netlog capture and lined up TN3179 against the symptoms — the OS gives you the raw evidence, the agent reads the docs, and together you get to the kernel's actual objection.