# Voice: character calls

Tags: **[J+]** Jane approved it · **[J−]** Jane rejected the original; this is the fix · **[shipped]** went live.

- [J−] A voice that sounded "太 AI" (too AI) was fixed by:
  1. Using ElevenLabs v3 for English and MiniMax Speech 2.8 HD (native Mandarin voices) for Chinese.
  2. Giving every lead a unique voice, instead of ~8 stock voices shared across 97 characters.
  3. **Lowering stability from 0.65 to 0.3.** Higher settings sound like a newsreader (播音腔).
  4. Writing lines as phone talk, with pauses, sighs and half sentences, plus about 20 fixed emotion tags (`[sighs]`, `[quietly]`).
  5. Adding an accent hint per character (Irish, Scottish, Texan).
- [J+] Seven candidates were sent and Jane picked: "要这个" (this one), then "这俩我都喜欢" (I like both of these).
- Call prompt: "One to three spoken sentences, under about 45 words. Only words said out loud. Pick up from what she just said; half sentences are fine."
- Never clone a real person's voice. Offer an original voice with a similar feel instead.
