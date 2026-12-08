# Video: story moments, choice clips, ads

Tags: **[J+]** Jane approved it · **[J−]** Jane rejected the original; this is the fix · **[shipped]** went live.

## What Jane wanted
- [J−] On the first slow push-in clips: "尽量省钱 视频高质量 不要成为 ai slop … 感觉现在还差点意思" (keep costs down and quality high, don't make AI slop… it still isn't quite there).
- The fix she asked for: **each clip shows exactly the sentence the reader chose.** That meant one clip per option, made from that scene's still. [J+, approved: "生成 18 段", generate all 18]
- [J−] "为啥没 audio？我想要 audio" (why is there no audio? I want audio). Every clip now gets a sound pass.
- [Partner rule, adopted] "照片 ppt 真的不行" (photo slideshows really won't do). Ads must be continuous photoreal footage, not stills with zoom.
- Every word in a video must appear in the story (and not after the paywall), and a script checks this.

## The core rules
1. **Clips come from stills, never from text alone.** Use image-to-video from an approved frame and turn the model's prompt rewriting off.
2. **One dramatic physical action, caught mid-motion:** something thrown, poured, slammed, torn or grabbed, a crowd turning, a kiss seen from behind.
3. **The camera moves with force:** a fast push-in, a whip pan, an orbit or a handheld follow. **Never a slow drift.**
4. **Show the choice and the room's reaction.** Never end on the options sheet.
5. **No faces you can't keep consistent.** People appear from behind, as hands, or out of focus, unless the shot is built on a reference portrait.
6. **No fake speech.** Silent models get "He does not speak", with the mouth closed. Use a model with native audio for lip-sync.
7. **Sound on everything:** a one-sentence sound brief with no music and no voices.

## The shot-writer prompt (reusable, shipped)
```
You write the shot for a six-second film clip: the high point of one passage from a romance novel,
the beat a reader would replay. Pick the single most dramatic physical action in the passage and
catch it mid-motion: something thrown, poured, slammed, torn, grabbed, a crowd turning, a kiss seen
from behind. Strong light and contrast. The camera moves with force (a fast push-in, a whip pan, an
orbit, a handheld follow), never a slow drift. Rules: every person is a fictional adult seen from
behind, as hands, or out of focus, with no clear face; describe people by clothes, never by name; no
readable text, no brand names, no nudity. Answer with JSON only:
{"still": the first frame, one or two sentences,
 "move": what happens and how the camera moves in the six seconds, one or two sentences,
 "sound": what it sounds like, no music and no voices, one sentence}
```
User turn: `The reader was asked: "<question>" / They chose: "<option>" / The passage: <≤1500 chars>`

Then run the pipeline (about $0.31 per film, one per choice, cached for every reader):
1. **Still:** `{still} Any people are fictional adults, seen from behind, as hands, or soft and out of focus; no clear faces. {LOOK}` with Seedream at 1152×2048.
2. **Motion:** `{move} Realistic film footage, no text.` with Hailuo 2.3 image-to-video, 6 seconds, `prompt_optimizer: false`.
3. **Sound:** MMAudio v2 with prompt = `{sound}` and negative prompt `music, speech, voices, singing, narration`.

Write `move` as a real motion line, not a copy of the still description.

## Choice clips (first person, from the scene still) [J+]
```
First-person view, locked-off camera. A woman's slender hand reaches in from the bottom of the frame,
picks up the diamond ring from the table, holds it still for a moment as it glints in the phone
light, then flicks it away out of frame to the left. The hand withdraws; the table is left with only
the glowing phone. Realistic motion. No text.
```
```
First-person view, subtle handheld. The kneeling man's warm smile freezes, then drains from his face
into disbelief; he slowly lowers the ring box. Behind him the guests stop smiling, gasp, lower their
champagne glasses and exchange shocked looks. Push-in on his stunned face. He does not speak.
```
If an action doesn't read the first time, spell out every visible step. "Takes a photo of the screen" failed. What worked: "holding a second smartphone upright in the foreground; its screen shows a live viewfinder… her thumb taps the shutter, the screen flashes white once, then she lowers it out of frame."

## Ads (TikTok and short-form UGC)
Why the first batch read like a slideshow: stills with slow zoom, a cut every 3–5 seconds, big pop captions, and faces that changed between shots.

House style:
1. **15 seconds of continuous photoreal footage**, with no cards and no zooms on stills.
2. **One lead actress and one male lead per story, with the same face in every shot**, built from one hero portrait each.
3. **Phone-camera look:** natural light, handheld, ordinary rooms, real skin texture. Use one of two grammars: she's on camera, or "through her eyes" (he looks into the lens).
4. **Scenes with physical tension** (摔东西、打翻红酒杯、摔门、撕合同: smashing things, knocking over the red wine, slamming the door, tearing up the contract) that really happen in the story.
5. **Small captions** drawn the way a phone would draw them, and one-line subtitles.
6. **Make about 9 candidates, cut to 3, and have a human pick.**
7. **Label it:** "Made with AI. Interactive story." Never say "AI boyfriend."

**Spoken shot (native-audio model)**
```
One continuous first-person handheld take with a tiny natural sway. He finishes reading the page,
lifts his eyes straight to the camera and says in a calm, low, even voice: "Neither party shall fall
in love. What is this clause for?" He holds eye contact. He does not step closer. Sound: quiet room
tone and sleet on the window only, no music.
```
To continue a shot, start take B from take A's last frame: "The same take continues…"

**Loops**
- Idle on a call: "listening: natural breathing, a couple of slow blinks, a small tilt of the head. Mouth stays closed. Camera completely still. Realistic, no text." Play it forward and then backward so the loop is seamless.
- Scene ambience: "Slow, steady push-in. Nothing else moves except light and air: no people appear, no objects change. Realistic film footage, no text."

## Models (Dec 2026)
| Use | Model | Note |
|---|---|---|
| Silent image-to-video | Hailuo 2.3 standard (fal) | ~$0.28 for 6 s. Matched Kling side by side at about a third of the price. It adds affection between people unless told "they do not touch." |
| Lip-synced speech | Seedance 2.5 Flash | 720p, 4–5 s, native audio, supports last-frame continuation |
| Demo clips in Martini | Hailuo 03 Max Turbo | 5 s, 768P, 9:16. Generating from an existing still is cheaper. |
| Sound | MMAudio v2 | Negative prompt for music and voices |

## Anti-patterns
| Don't | Do |
|---|---|
| A slow push-in on a pretty still | One action mid-motion, with forceful camera movement |
| A generic clip | Show the exact sentence the reader chose, plus the reaction |
| Silent films | A one-sentence sound brief run through MMAudio |
| Slideshow ads | Continuous phone-camera footage |
| Faces changing between shots | A hero portrait as reference, or no faces |
| Moving the mouth on a silent model | "He does not speak"; speech only on an audio model |
| Lines that aren't in the story | A script that checks every caption against the free chapters |
| Model rewriting the prompt | `prompt_optimizer: false` |
