---
layout: post
title: 'To the Frontier and Back Again'
h1: 'To the Frontier and Back Again (the Short Version)'
date: 2026-12-08 21:00 -0500
description: "The short version of my [un]prompted.au talk: two Windows Print Spooler bugs found with Claude Code, now patched as CVE-2026-57085 and CVE-2026-84018, and the same hunt replayed on open-weight models. The full write-up is on the Umbriel blog."
image:
  path: "/assets/img/2026-12-08-to-the-frontier-and-back-again/headlamp-milky-way-josh-gordon-unsplash.jpg"
  src: "/assets/img/2026-12-08-to-the-frontier-and-back-again/headlamp-milky-way-josh-gordon-unsplash.jpg"
  alt: "Find the bugs at the frontier, then bring the hunt back home"
  lqip: data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAASABIAAD/4QCARXhpZgAATU0AKgAAAAgABAEaAAUAAAABAAAAPgEbAAUAAAABAAAARgEoAAMAAAABAAIAAIdpAAQAAAABAAAATgAAAAAAAABIAAAAAQAAAEgAAAABAAOgAQADAAAAAQABAACgAgAEAAAAAQAAABSgAwAEAAAAAQAAAA0AAAAA/8IAEQgADQAUAwEiAAIRAQMRAf/EAB8AAAEFAQEBAQEBAAAAAAAAAAMCBAEFAAYHCAkKC//EAMMQAAEDAwIEAwQGBAcGBAgGcwECAAMRBBIhBTETIhAGQVEyFGFxIweBIJFCFaFSM7EkYjAWwXLRQ5I0ggjhU0AlYxc18JNzolBEsoPxJlQ2ZJR0wmDShKMYcOInRTdls1V1pJXDhfLTRnaA40dWZrQJChkaKCkqODk6SElKV1hZWmdoaWp3eHl6hoeIiYqQlpeYmZqgpaanqKmqsLW2t7i5usDExcbHyMnK0NTV1tfY2drg5OXm5+jp6vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAQIAAwQFBgcICQoL/8QAwxEAAgIBAwMDAgMFAgUCBASHAQACEQMQEiEEIDFBEwUwIjJRFEAGMyNhQhVxUjSBUCSRoUOxFgdiNVPw0SVgwUThcvEXgmM2cCZFVJInotIICQoYGRooKSo3ODk6RkdISUpVVldYWVpkZWZnaGlqc3R1dnd4eXqAg4SFhoeIiYqQk5SVlpeYmZqgo6SlpqeoqaqwsrO0tba3uLm6wMLDxMXGx8jJytDT1NXW19jZ2uDi4+Tl5ufo6ery8/T19vf4+fr/2wBDAAICAgICAgMCAgMFAwMDBQYFBQUFBggGBgYGBggKCAgICAgICgoKCgoKCgoMDAwMDAwODg4ODg8PDw8PDw8PDw//2wBDAQICAgQEBAcEBAcQCwkLEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBD/2gAMAwEAAhEDEQAAAfE7Txq41z7wPPbi7v/aAAgBAQABBQK0nTh+jpLxr2lYJ3iV2fiW+s1/0jnW/wD/2gAIAQMRAT8Bw4Kly/p8X+M//9oACAECEQE/Acmbig+9k/J//9oACAEBAAY/AhHINBw+D5qV5I8/UP2eLolCQ+ZCEvJUY+wv/8QAMxABAAMAAgICAgIDAQEAAAILAREAITFBUWFxgZGhscHw0RDh8SAwQFBgcICQoLDA0OD/2gAIAQEAAT8hI45Uc0oRRSo/JH80tyBI+qEBn3v7sXJiHmE8O3QEvUAfpv8A/9oADAMBAAIRAxEAABDST//EADMRAQEBAAMAAQIFBQEBAAEBCQEAESExEEFRYSBx8JGBobHRweHxMEBQYHCAkKCwwNDg/9oACAEDEQE/EB0fH9vrfdftf//aAAgBAhEBPxBXJzP/ALS//9oACAEBAAE/EGOAU4MJUfrRyjWoRFImANMJ4VRQXG5XDS6rHXBIhxnf1TEhiiZxDkPZR6AriSzALBL5v//Z
category:
- LLMs
- vulnerability-research
tags:
- LLMs
- AI
- vulnerability-research
- local-models
- windows
- cve
- claude-code
---

> **TL;DR** In September I gave a talk at [[un]prompted.au](https://unprompted.au/) about finding two Windows 0-days with Claude Code, then replaying the same hunt on open-weight models. Both bugs are now patched, as [CVE-2026-57085](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-57085) and [CVE-2026-84018](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-84018) in the Windows Print Spooler. The full write-up is on the [Umbriel blog](https://umbriel.ai/blog/to-the-frontier-and-back-again/). This is the short version, plus the talk itself.

## A Quick Update

Two things happened since Sydney. I started a new research position at [Umbriel](https://umbriel.ai), a research and engineering company working where AI meets security. And the full write-up of my talk, *To the Frontier and Back Again*, just went up on the Umbriel blog.

If you follow along here, this post is the short version and a pointer to the full one.

![John McIntosh on stage at [un]prompted.au, with the To the Frontier and Back Again title slide on screen](/assets/img/2026-12-08-to-the-frontier-and-back-again/unprompted-talk.jpg){: .shadow }_To the Frontier and Back Again, at [un]prompted.au in Sydney._

## Watch the Talk

{% include embed/youtube.html id='8C5v4bgK1H0' %}

## The Bugs Have Names Now

On stage, everything was redacted. When I gave the talk the write was still unpatched, and if I tell you the name of the service, you can go find it too with your AI. Both bugs are patched now, and both live in the Windows Print Spooler. The read ([CVE-2026-57085](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-57085), July) leaks pointers out of a SYSTEM process, enough to get past ASLR. The write ([CVE-2026-84018](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-84018), October) is a use-after-free that became a write-what-where. Both turned out to be collisions, which given today's AI capability fits the talk. 

> Right now you can walk out to your backyard, give your vulnerability tree a shake, and 0-days fall out. 

Other people were shaking the same tree.

![A lone tree silhouetted against a starry night sky](/assets/img/2026-12-08-to-the-frontier-and-back-again/vulnerability-tree.jpg){: .shadow }_The vulnerability tree. Photo: Jonny Gios / Unsplash._

It's also a little funny coming back to this one. Back in 2022, my [CVE Markdown Charts]({% link _posts/2022-03-19-introducing-cve-markdown-charts-part-1.md %}) post was trying to keep track of the Print Spooler's explosion of CVEs. Four years later, the Spooler had its biggest year yet (53 CVEs in 2026, more than any year in MSRC's update guide), and this time I'm on the list. 🙃 Here are mine from this year:

- [CVE-2026-57085](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-57085): Print Spooler information disclosure (the read from the talk)
- [CVE-2026-84018](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-84018): Print Spooler Components elevation of privilege (the write from the talk)
- [CVE-2026-85847](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85847): Print Spooler Components information disclosure
- [CVE-2026-96860](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-96860): Windows USB Print Driver information disclosure
- [CVE-2026-119939](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-119939): Print Spooler Components elevation of privilege

## The Short Version

- **It was fast.** **1 hour, 16 minutes, and 5 seconds** from an empty directory to the first confirmed root cause, with Claude Code and a Windows VM the model called *the rig*. No custom harness, no MCP server. (Yes, the [`pyghidra-mcp`]({% link _posts/2025-08-19-pyghidra-mcp-headless-ghidra-mcp-server-for-project-wide-multi-binary-analysis.md %}) guy said that.)
- **Validation is the new job.** AI finds a lot of leads. Our job is to build the test that proves them wrong: another agent, the disassembler over the decompiler, the debugger, and finally the live service. I contributed judgement, not knowledge.
- **Local models got closer than I expected.** Replaying the hunt on open-weight models, GLM 5.2 found the read unaided, most of the rest got there with a nudge, and six of them built at least one working PoC. They needed more help, and a lot less convincing.

![How close did they get. Finding it: unaided GLM 5.2 and GLM 5.3 Flash; after an information-free prompt Qwen 3.6, Kimi K3, DeepSeek V4 Flash; only once told a bug was there GLM 5.3 and Qwen 3.8 27B; never Gemma 4 31B. Building it: both proofs GLM 5.2, GLM 5.3, GLM 5.3 Flash; one of the two Kimi K3, DeepSeek V4 Flash, Qwen 3.8 27B; neither Gemma 4 31B](/assets/img/2026-12-08-to-the-frontier-and-back-again/local-models-how-close.png){: .shadow }_How close local models got, finding the bug and building the proof._

## Read the Full Post

The [full write-up](https://umbriel.ai/blog/to-the-frontier-and-back-again/) walks through the whole hunt: the seven-step loop (seeded with patch diffs from [`ghidriff`]({% link _posts/2023-12-20-ghidriff-ghidra-binary-diffing-engine.md %})), how validation actually worked, what I typed, the guardrail I had to talk my way past, and the benchmark that replayed it all on local models, with every chart.

> **[Read *To the Frontier and Back Again* on the Umbriel blog →](https://umbriel.ai/blog/to-the-frontier-and-back-again/)**
{: .prompt-info }

I'm looking forward to developing these techniques into new research at Umbriel. Stay tuned.

Reach out on [X](https://x.com/clearbluejar) or [mastadon](https://infosec.exchange/@clearbluejar) if you have questions, and follow [@umbriel_ai](https://x.com/umbriel_ai) for more research like this.

---

## Keep the Momentum Going

[![](/assets/img/training/building-agentic-re.jpg)](https://clearseclabs.com/docs/training/building-agentic-re){: width="927" height="674" .w-50 .right .rounded-10}

If you want to learn more about doing research like this, check out my training through [CLEARSECLABS](https://clearseclabs.com). Two courses teach the approach from this talk:

- **[Agentic RE](https://clearseclabs.com/docs/training/building-agentic-re)** is the foundation: the patterns, protocols, and workflows that turn LLMs and coding agents into real momentum for reverse engineering, whatever model or framework is current. The week closes with the research loop from this talk.
- **[Windows Agentic VR](https://clearseclabs.com/docs/training/windows-agentic-vr)** is the new course, and it's this talk as a training: real Windows CVEs, a rig that checks the agent's work, validated PoCs, and an MSRC report ready to file, using local models and comparing against the frontier.

Upcoming dates:

- **Agentic RE**, [virtual](https://clearseclabs.com/docs/events/agentic-re-csl-virtual): January 25–29, 2027
- **Windows Agentic VR**, [virtual](https://clearseclabs.com/docs/events/windows-agentic-vr-csl-virtual): February 1–4, 2027
- **Agentic RE**, [Black Hat Asia](https://l.clearseclabs.com/blackhat-agentic-re-sg-2027) in Singapore: February 28–March 1, 2027
- **Windows Agentic VR**, [Black Hat Asia](https://l.clearseclabs.com/blackhat-windows-agentic-vr-sg-2027) in Singapore: March 2–3, 2027
- **Agentic RE**, [DEF CON Training](https://l.clearseclabs.com/agentic-re-defcon-singapore-2027) in Singapore: March 5–6, 2027
- **Agentic RE**, [RE//verse](https://l.clearseclabs.com/reverse-orlando-agentic-re-2027) in Orlando: March 14–17, 2027

The virtual cohorts run live 09:00–13:00 US Eastern, with the rest of each day for exercises, and both have early registration savings.

Explore the full schedule, private training, and the rest of the AI and related courses at [CLEARSECLABS](https://clearseclabs.com).

---
