---
title: "Had to share this… 15 years later"
date: 2026-12-24T00:00:00-06:00
description: "In 2011 I shared a server you could telnet to for no good reason. This time it's a shell that runs inside a font."
tags: ["linux", "tools", "claude"]
draft: true
---

In December 2011 I wrote [a whole post](/posts/had-to-share-this-telnet-to-miku-acm-uiuc-edu/) that said "telnet to miku.acm.uiuc.edu, enjoy." It was Nyan Cat, animated in your terminal, over telnet. That was the entire point.

15 years later, here's the next one. [Shellvetica](https://eieio.games/shellvetica/) is a Unix-like shell that runs inside a font. You type a command, and the font draws the output by swapping glyphs. The box below is a plain text box with no JavaScript behind it.

Naturally, the first thing to try is telnet:

{{< shell text=`$ telnet miku.acm.uiuc.edu \cat TODO.txt \` rows="5" >}}

No telnet, but at least it's on the list.

A few more to try:

- `ls /usr/bin` shows some of what's installed, and `ls art` is worth following up with `cat`.
- `date` is always right about one moment in 1970.
- `echo hi > a`, then `cat a`. Yes, it has files you can write to.
- Keep going for 20 or 30 commands and it runs out of memory, then panics the way a kernel should.

The same shell is on this site's [404 page](/404.html), for anyone who gets lost.

enjoy.
