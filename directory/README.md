# Meeting Wingman: directory edition

This is the guide and companion edition of
[Meeting Wingman](https://github.com/cem-ayyildiz/meeting-wingman), a live helper for Google
Meet, Microsoft Teams and Zoom calls inside Claude Code. It contains only Markdown and a skill:
no scripts, no hooks, no MCP servers.

## What it does

The `meeting-wingman-guide` skill:

- explains what Meeting Wingman does and what the live engine needs;
- checks whether the live engine is already installed and, if it is, hands over to it;
- helps you write prep notes before an important call (questions they will ask, your best
  answers, numbers to keep consistent, what not to say);
- after a meeting, turns a transcript or notes you paste into a summary, decisions and action
  items.

Ask Claude things like *"meeting wingman"*, *"join my meeting"*, *"help me in this call"* or
*"help me prepare for tomorrow's client call"*.

## Why the live engine is separate

Following a call live means recording system audio or reading the meeting's captions from the
browser, transcribing speech on a GPU or CPU, and running a local filter that wakes Claude only
for questions, commitments and decisions. That needs local programs, which this edition does not
ship. The full plugin, with the engine, is installed from the GitHub repository; see the
**Install** section of its README:

https://github.com/cem-ayyildiz/meeting-wingman#install

## Privacy

This edition runs nothing on your computer and sends nothing anywhere by itself. Text you paste
is read by Claude like anything else in your session. For the full plugin, see the
[privacy policy](https://github.com/cem-ayyildiz/meeting-wingman/blob/main/PRIVACY.md).

If you transcribe a meeting, tell the other participants, or get their consent, where the law or
your company requires it.

## License

MIT, see [LICENSE](LICENSE).
