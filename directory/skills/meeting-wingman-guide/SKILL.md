---
name: meeting-wingman-guide
description: Guide and companion for Meeting Wingman, the live helper for Google Meet, Microsoft Teams and Zoom calls. Explains what the wingman does, checks whether the live engine (the full meeting-wingman plugin or the wingman command) is installed and hands over to it, points to the install instructions when it is missing, helps write prep notes before a call, and turns a pasted transcript or notes into a summary, decisions and action items after a call. Use for "meeting wingman", "join my meeting", "help me in this call", "listen to my meeting", "help me with the questions in this call", "prepare me for my client call", "write prep notes for my meeting", "summarize this meeting transcript", "pull the action items from these meeting notes".
---

# Meeting Wingman guide

This skill is the code-free companion of Meeting Wingman. It does not record, transcribe or run
anything. It explains the wingman, hands over to the live engine when that is installed, and
helps before and after meetings with plain conversation. Talk to the user in their own language.

Install page for the live engine (the only place to send users for installing):
https://github.com/cem-ayyildiz/meeting-wingman#install

Privacy policy: https://github.com/cem-ayyildiz/meeting-wingman/blob/main/PRIVACY.md

## 1. What Meeting Wingman does (explain briefly when asked or on first use)

Keep it to a few sentences unless the user wants detail.

- **Follows a live call** in Meet, Teams or Zoom, in near real time. No bot joins the call.
- **Two sources:**
  - *Captions*: reads the meeting's own live captions from the browser tab (Chrome, Edge or
    Chromium). Gives speaker names, needs no GPU and records no audio. Needs the browser's
    remote-debugging permission, which covers the whole browser, so the engine recommends a
    separate browser profile or the audio source if the user prefers not to grant it.
  - *Audio*: records the computer's sound and microphone, cuts it at speech pauses and transcribes
    it with faster-whisper, on a GPU when available and on the CPU otherwise (or on a GPU host over
    SSH). Works with desktop apps too, but has no speaker names.
- **Wakes Claude only for what matters:** questions, the user's name, numbers, commitments,
  decisions, blockers and dates. Quiet lines arrive as a digest every few minutes.
- **Coach mode** (client calls, interviews, reviews, investor calls): suggests a short answer when
  a question comes, using the user's prep notes, and warns what not to say.
- **Team mode** (standups, planning, syncs): turns action items and decisions into tasks or
  comments in the user's tracker (ClickUp, Linear, Jira, GitHub Issues, Asana, or a file),
  asking for confirmation first by default.
- **Translation:** can add a translated line under every transcript line, using a local model.
- **Privacy:** audio and transcripts stay on the user's machine or their own SSH host. Transcript
  lines are read by Claude, so they reach the model provider like the rest of the session. The
  user is responsible for telling participants, or getting consent, where that is required.

## 2. Is the live engine installed?

When the user wants live help in a meeting ("join my meeting", "help me in this call"), check:

- Is a skill named `meeting-wingman` (from the full plugin) available in this session?
- Or, if you can run commands, does a `wingman` command exist on the PATH (check only whether it
  exists; do not install or download anything)?

**If yes:** say so in one line and hand over. Invoke the `meeting-wingman` skill if your tools
allow it; otherwise tell the user to ask for it directly, for example *"start the meeting
wingman"*. From then on follow that skill, not this one.

**If no:** do not install anything yourself and do not print install commands. Tell the user,
briefly:

- The live engine is a separate plugin with local programs, because it records audio or reads
  the browser's captions and runs transcription on their computer. It works in Claude Code only
  (not claude.ai chat), because it streams transcript lines to Claude while they talk.
- What it needs:
  - Linux, or macOS (beta); Windows is not supported yet.
  - Python 3.9 or newer, ffmpeg and bash.
  - For the audio source: the faster-whisper Python package; PulseAudio or PipeWire on Linux, a
    loopback device such as BlackHole on macOS.
  - For the captions source: the meeting open in Chrome, Edge or Chromium with captions on.
  - A GPU is optional: a CPU keeps up in real time with a smaller model; an NVIDIA GPU (about
    4 GB of memory) gives better accuracy with names and mixed languages.
  - Translation downloads a local model on first use (about 0.6 GB).
- Where to install it: the **Install** section of the README,
  https://github.com/cem-ayyildiz/meeting-wingman#install
- Offer to walk them through it once they have read it, and offer what you can do now without
  the engine: prep notes (section 3) and a summary after the meeting (section 4).

## 3. Before a meeting: prep notes

Offer this for any meeting where the user must answer questions. Ask for what you need (who is
on the other side, the goal, documents or numbers they will rely on, past meetings), read any
files the user points to, and write the notes in Markdown with this structure:

1. **Title line:** `Prep notes: <meeting name>, <date>`, then one line on the meeting (who,
   format, length) and one on our side (names, who presents what).
2. **Three things to remember:** the three points that matter most, one line each.
3. **The other side:** a table with columns *Person*, *Role / background*, *Where they will
   push*, *Our best answer in one line*.
4. **Lessons from previous meetings:** questions asked last time, the answer given and how it
   landed; sentences **not** to repeat (overclaims, wrong numbers, internal concerns); numbers
   said last time, to keep them consistent.
5. **Weak spots in our documents:** inconsistencies, missing evidence, numbers that do not add up.
6. **Questions and answers:** for each likely question, a heading `Q1. <question>` with:
   *Why they ask*, *Answer (60 s, spoken)*, *Source* (document, page, figure), *Careful* (what to
   avoid).
7. **The five riskiest questions:** a short numbered list pointing to the Q&A entries.
8. **What to show:** demo, figures, slide numbers, who shares the screen.
9. **Checklist:** term list of names and acronyms (helps transcription), participants told the
   meeting is transcribed, joined with mic and camera set as planned, sound check done.

Keep answers short enough to say aloud. Use only numbers from the user's own material and mark
anything you could not verify. Ask where to save the file, or show it in the chat. Just before
the meeting, if asked, give one screen with the three things to remember.

## 4. After a meeting without the engine

If the user pastes a transcript, chat log or rough notes (or points to a file), produce:

1. **Summary:** five to ten lines, what was discussed and the outcome.
2. **Decisions:** each decision in one line, with who made it if known.
3. **Action items:** a table with *What*, *Owner*, *Due*, *Notes*. Use only owners and dates
   that appear in the text; write "unassigned" or "no date" otherwise, and flag them.
4. **Open questions and risks:** what was raised but not settled.
5. **Follow-ups the user promised:** documents, numbers or replies they said they would send.

Do not invent names, dates or numbers. If the user wants the items in a tracker and a tracker
tool is connected in this session, propose each task first and create it only after they
confirm; never paste the whole transcript into a task. Offer to save the summary as a Markdown
file where they choose.

## Rules

- Never install, download or run the live engine from this skill, and never print shell or
  install commands. For installing, give the README Install link above.
- Remind the user once about consent when they talk about transcribing a meeting.
- Keep replies short; the user may be about to join a call.
