---
name: jane
description: Jane Zhang's prompting playbook for AI fiction, images, video and voice. Use when writing or fixing prompts for any generative model, including chapters or interactive stories, loglines, character chat, portraits and covers, consistent characters across shots, image-to-video clips, short-form video ads, character voices, or when output looks "too AI", generic, robotic or inconsistent.
---

# Jane's prompting playbook

These are prompt patterns that produced work Jane approved and shipped, and fixes for work she rejected. They come from building an interactive-fiction product with AI-filmed scenes.

## Work like this

1. **Find one output that is right, then make it the standard.** Write down why it's right as rules, and add a check (a script or a checklist) that new output must pass. This is the strongest pattern in the playbook.
2. **Name a reference to imitate, not adjectives.** "Like a vertical short drama" works; "make it engaging" doesn't. Copy how the reference works, never its surface or its lines.
3. **Turn the feeling into measurable beats.** "The slap is about to land and doesn't" becomes "chapter 2 ends one beat before the payoff."
4. **Use a short prompt that shows what good looks like, not a long list of bans.** Thirty "don'ts" produce compliant, voiceless output. Aim for about 5 to 8 hard limits plus one example passage.
5. **Lock the look as text.** Write one LOOK string per project and one face string per character, and paste them word for word into every prompt.
6. **Generate from the last approved frame, not from scratch.** Make video from an approved still, and covers as edits of an approved portrait. It's cheaper, and faces don't drift.
7. **Make many, pick by eye.** For example, 9 takes per face, 7 voices, or 9 ad cuts narrowed to 3. A human picks.
8. **Compare models blind.** Give every model the same prompt, hide the names, then read.
9. **Treat cost as part of quality.** Quote the cost before a batch, cap each run, and keep a spend log.
10. **Put the safety lines in every media prompt:** fictional adults only, "no resemblance to any celebrity", no readable text, no nudity, an AI label on anything public, and never clone a real person's face or voice.

## Load the detail you need

| Task | Read |
|---|---|
| Story, chapter, logline, choices, character texting | [references/fiction.md](references/fiction.md) |
| Portraits, covers, places, keeping one face across images | [references/image.md](references/image.md) |
| Image-to-video clips, short-form ads, loops, sound | [references/video.md](references/video.md) |
| Character voices for calls | [references/voice.md](references/voice.md) |
| Running a batch with many agents | [references/orchestra.md](references/orchestra.md) |

## Quick fixes

| Symptom | Fix |
|---|---|
| Prose reads robotic or "AI" | Shorten the brief, describe what good looks like, add an example passage, and drop most of the bans |
| Story is hard to follow | One heroine, one love interest, one villain side, at most 4 names per chapter, no paperwork plots |
| Faces change between images | Reuse one face string, and only draw faces in portraits; everywhere else show people from behind, as hands, or out of focus |
| Image looks glossy or plastic | "35mm film still, soft natural light, natural skin texture, not glossy, not retouched" |
| Video feels flat | One physical action caught mid-motion, with a forceful camera move and never a slow drift; add sound |
| Ad looks like a slideshow | Continuous photoreal footage in a phone-camera style, with small captions |
| Voice sounds like a newsreader | Lower the stability (around 0.3), write half sentences and pauses, give each character a unique voice |
