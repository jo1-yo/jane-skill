# Images: portraits, covers, places

Tags: **[J+]** Jane approved it · **[J−]** Jane rejected the original; this is the fix · **[shipped]** went live.

## What Jane approved [J+]
> "目前放上去的人脸现在我们都很满意 要以这个为标准" (we're happy with the faces that are up now; make them the standard)

> "左上角的第一个人长相符合我们的审美，但其他人都不太好看；按这个标准改" (the first face, top left, fits our taste, but the others don't look good; redo them to that standard)

The approved face set the bar: **young, lean, fashion-campaign handsome, well dressed, waist-up, soft natural light, a 35mm film still.**

Rejected: close-ups, harsh low-key light, glossy editorial retouching, bulky "chad" jaws, grizzled men, and six men who all looked like twins of one template.

## The five rules
1. **One LOOK string per project, appended word for word to every prompt.** It names the film stock, the light, a four-color palette, "soft film grain, shallow depth of field, realistic", the place and the season. It always ends with "No text, no letters, no logos, no watermark." The result must read as a photograph, never an illustration.
2. **One face string per character, reused word for word.** Each character gets a unique hair color, face shape, ethnicity, pose and place, so nobody becomes the template's twin.
3. **Faces appear only in portraits and covers.** Place shots say "No people in frame." Everyone else is seen from behind, as hands, or out of focus. That's why faces never drift.
4. **Write characters younger than their story age.** A character who is 36 in the story should look 30.
5. **Generate 9 takes and pick one by eye.** Then make the profile card, the portrait and the call loop from the *same* photograph.

## Templates

**LOOK (example)**
```
Cinematic film still, shot on 35mm Kodak Portra 800, present-day Seattle in late autumn rain, wet
reflections, overcast silver daylight and warm amber practical lamps, muted palette of slate
blue-grey, espresso brown, cream and deep evergreen, soft film grain, shallow depth of field,
realistic, quiet and intimate. No text, no letters, no logos, no watermark.
```

**Portrait**
```
Portrait, waist up, medium shot, {pose}. A fictional man, {age that looks younger than his story
age}, devastatingly handsome, an editorial menswear model with the looks of a luxury fashion
campaign, high cheekbones, a chiselled jaw, full lips: {hair}, {eyes}, {brows}, {nose},
{jaw/stubble}, {one expression}, tall and lean. {outfit}. {one place from his story, soft light,
background blurred}. A fictional adult, not a real person, no resemblance to any celebrity.
Cinematic film still, shot on 35mm Kodak Portra, soft natural light and warm practical lamps, muted
palette, soft film grain, natural skin texture, shallow depth of field, realistic, quiet and
intimate. Not glossy, not retouched. No text, no letters, no logos, no watermark.
```

**The face that set the bar**
```
A fictional man, 33, devastatingly handsome, editorial menswear model: thick wavy chocolate-brown
hair swept back, one loose curl falling over his forehead, heavy straight dark brows drawn low in a
brooding stare straight into the lens, deep-set eyes, high cheekbones, chiselled jaw with short dark
stubble, full lips pressed in a faint smirk, broad shoulders. Black tailored suit, open-collar black
shirt, black silk pocket square. At the foot of a red-brown Brooklyn brownstone stoop at blue-hour
dusk, a warm porch lantern behind him.
```

**Cover (edited from the chosen portrait)**
```
{One charged moment from the story}, vertical. The man is the man in the reference photograph: keep
his exact face, hair, colouring and age. The reader's stand-in is seen from behind or in three-
quarter view. Their faces are close; nobody has moved. Both are fictional adults. + LOOK
```

**Shelf cover (no faces)**
```
{One subject, seen from behind} {in one specific place and moment that states the premise} {one
telling foreground prop}. {two-colour light contrast}. Cinematic film still, 35mm anamorphic look,
shallow depth of field, subtle film grain, photorealistic. No readable text, no captions, no
watermark. Vertical composition, main subject in the upper two thirds, darker lower third.
```
Why each part is there:
- "Seen from behind" prevents face drift and celebrity resemblance.
- "Darker lower third" leaves room for the title.
- "No readable text" prevents garbled lettering.

**Place**
```
{One concrete paragraph of objects taken from the manuscript: a wooden table set for two, two lit
tapered candles, an antique floral teapot, a thick blue folder on the sideboard, rain on the dark
window, warm lamplight}. No people in frame. + LOOK
```
Generate each place in a tall and a wide version from the same prompt.

**Character sheet → scene (keeping a person consistent)**
1. First make a neutral sheet: waist-up, facing the camera, plain grey backdrop, soft key light, "No text".
2. Each scene then references it: "The man from @Image1 (same face, gold-rimmed glasses, black suit) kneels…"

## Models (Dec 2026)
| Use | Model | Note |
|---|---|---|
| Portraits, places, stills | Seedream 5.5 (fal) | ~$0.03 each. Portrait 1280×1600, cover 1536×2048, place 1152×2048 |
| Cover built around a chosen face | Seedream 5.5 edit | Pass the portrait as a reference |
| Shelf covers, demo stills | Nano Banana 2 / 2.1 (in Martini) | 3:4 or 9:16 |
| Casting with references | Flux 2 Pro edit | Flux schnell doesn't hold a face; Flux garbles text on documents |

Switching models: benchmark the same 5 prompts on each, compare side by side, and never replace a live image without approval.

## Reject on sight
- Glossy, rendered or illustrated output
- Waxy skin
- Bad hands
- A cover face that doesn't match the portrait
- Any text
- Stray people in place shots ("no bed occupants")
- English text in a Chinese scene

For UI art, avoid blurred blue, purple and yellow gradient orbs; Jane's verdict on those was "太 AI" (too AI). [J−]
