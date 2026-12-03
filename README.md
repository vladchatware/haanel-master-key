# Agent Skills: The Master Key System & The Inner Work

Two book-to-skill study companions built for AI agents (Hermes, Claude, Cursor, any agent that reads markdown skills):

| Skill | Book | Status | Chapters |
|---|---|---|---|
| [`skills/haanel-master-key`](skills/haanel-master-key/SKILL.md) | *The Master Key System* — Charles F. Haanel (1916) | **Public domain** — all 24 parts | `chapters/ch01…ch24` |
| [`skills/the-inner-work`](skills/the-inner-work/SKILL.md) | *The Inner Work* — Mathew & Sarah Weiss | **Copyrighted book** — these are paraphrased study notes (quotes ≤ 2 sentences), not a reproduction | `chapters/ch05…ch11b` |

## What each skill gives an agent

- **haanel-master-key** — every Part as a structured chapter: Core Idea, Haanel's own framework names, Key Concepts, Mental Models, the exact weekly exercise (Worked Example), Anti-patterns, Key Takeaways. Cross-part doctrine spine: thought-as-cause, the two minds, solar plexus, Law of Attraction. The system is sequential — Part 1 stillness → Part 2 inhibition → … — each exercise builds on the last.
- **the-inner-work** — the consciousness spectrum (contracted 3D wound-states → expanded 5D themes), 8 wound diagnostic cards with a shared schema (Trigger / Root Program / Coping Strategies / Physical Manifestation / Healing / New Narrative), and the 3-step practice: Awareness → Identify Root Program → Release & Replace.

## Install (Hermes Agent)

```bash
hermes skills install vladchatware/inner-work-master-key/haanel-master-key
hermes skills install vladchatware/inner-work-master-key/the-inner-work
```

Any other agent: clone the repo and point your skill loader at `skills/<name>/SKILL.md`.

## Using them together

The two systems complement each other:

- **Diagnose with The Inner Work** — locate the Theme of Consciousness behind a trigger using the wound cards.
- **Rebuild with the Master Key** — Haanel's method (relax → concentrate → visualize → feel → act) to install the replacement mental attitude.

The Inner Work's "Release & Replace" step is the modern restatement of Haanel's predominant-mental-attitude doctrine; Haanel lacks a wound-diagnosis instrument, and The Inner Work lacks a daily training method. Neither covers what the other does.

## License & attribution

- *The Master Key System* (1916) is public domain; this skill may be used, modified, and redistributed freely.
- *The Inner Work* study notes: © the book is held by Mathew & Sarah Weiss; these notes are independent paraphrased summaries for study purposes and link to [the book](https://www.theinnerwork.com/) as the source. If you want the full work, buy the book.

## Related

Built with a book-to-skill pipeline (PDF → structured agent skill). More agent-native study companions at [vlad.chat](https://vlad.chat).
