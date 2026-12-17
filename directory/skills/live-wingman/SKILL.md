---
name: live-wingman
description: Explains Meeting Wingman's live engine, which follows a Meet, Teams or Zoom call and suggests answers as questions come. Checks whether the engine is installed and hands over to it, or points to the install guide. Use for "meeting wingman", "join my meeting", "help me in this call", "listen to my meeting".
---

# Live wingman

The live engine of Meeting Wingman follows a call as it happens. This skill does not record,
transcribe or run anything: it explains the engine, hands over to it when it is installed, and
otherwise points to the install guide. Talk to the user in their own language and keep replies
short; they may be about to join a call.

Install guide for the live engine (the only place to send users for installing):
https://github.com/cem-ayyildiz/meeting-wingman#install

Privacy policy: https://github.com/cem-ayyildiz/meeting-wingman/blob/main/PRIVACY.md

## 1. What the live engine does (explain briefly when asked or on first use)

Keep it to a few sentences unless the user wants detail.

- **Follows a live call** in Meet, Teams or Zoom, in near real time. No bot joins the call.
- **Two sources:**
  - *Captions*: reads the meeting's own live captions from the browser tab (Chrome, Edge or
    Chromium). Gives speaker names, needs no GPU and records no audio. Needs the browser's
    remote-debugging permission, which covers the whole browser, so a separate browser profile
    or the audio source is recommended for users who prefer not to grant it.
  - *Audio*: records the computer's sound and microphone and transcribes it locally, on a GPU
    when available and on the CPU otherwise. Works with desktop meeting apps too, but has no
    speaker names.
- **Wakes Claude only for what matters:** questions, the user's name, numbers, commitments,
  decisions, blockers and dates. Quiet lines arrive as a digest every few minutes.
- **Coach mode** (client calls, interviews, reviews, investor calls): suggests a short answer when
  a question comes, using the user's prep notes, and warns what not to say.
- **Team mode** (standups, planning, syncs): turns action items and decisions into tasks or
  comments in the user's tracker (ClickUp, Linear, Jira, GitHub Issues, Asana, or a file),
  asking for confirmation first by default.
- **Translation:** can add a translated line under every transcript line, using a local model.
- **Privacy:** audio and transcripts stay on the user's machine or their own server. Transcript
  lines are read by Claude, so they reach the model provider like the rest of the session.

## 2. Is the live engine installed?

When the user wants live help in a meeting, check:

- Is a skill named `meeting-wingman` (from the full plugin) available in this session?
- Or, only if this session can already run commands (Claude Code), is a `wingman` command
  available? Check only whether it exists; do not install or download anything.

**If yes:** say so in one line and hand over. Invoke the `meeting-wingman` skill if your tools
allow it; otherwise tell the user to ask for it directly, for example *"start the meeting
wingman"*. From then on follow that skill, not this one.

**If no** (always the case in claude.ai chat and Cowork): do not install anything and do not
print install commands. Tell the user, briefly:

- The live engine is a separate plugin with local programs, because it records audio or reads
  the browser's captions and transcribes speech on their computer. It runs in Claude Code on
  the desktop, because it streams transcript lines to Claude while they talk.
- What it needs:
  - Linux, or macOS (beta); Windows is not supported yet.
  - For the captions source: the meeting open in Chrome, Edge or Chromium with captions on.
  - For the audio source: a way to capture system sound (built into Linux; a loopback device on
    macOS).
  - A GPU is optional: a CPU keeps up in real time with a smaller model; an NVIDIA GPU (about
    4 GB of memory) gives better accuracy with names and mixed languages.
  - The full list of requirements is in the install guide.
- Where to install it: the **Install** section of the README,
  https://github.com/cem-ayyildiz/meeting-wingman#install
- What they can do right now without the engine: prep notes before the call (ask *"prepare me
  for my meeting"*) and a recap with action items and a follow-up email afterwards (paste the
  transcript or notes and ask *"summarize this meeting"*).

## Rules

- Never install, download or run the live engine from this skill, and never print shell or
  install commands. For installing, give the install guide link above.
- Remind the user once to tell participants, or get their consent, where that is required, when
  they talk about transcribing a meeting.
