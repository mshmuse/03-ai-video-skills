# 11 — Premium Prompts (Master Formula se rebuilt)

> Ye 12 prompts file 08 ke copy **nahi** hain — har prompt Master Formula (file 10, section 1) se naya banaya gaya hai, alag subjects aur scenarios ke saath. Har prompt mein slots bhare hue dikhaye gaye hain taake tum khud bhi isi tarah bana sako. Negative prompt aur best tool bhi likha hai.

**Kaise use karein:** Final prompt ko copy karo, `[brackets]` wali jagah apni cheez se badlo, aur tool ke hisaab se SOUND slot rakho ya hatao (silent tools — Runway — mein SOUND slot chhor do).

---

## Anime (1–3)

### 1. Ice mage ki crystal storm (Shonen action)

**Slots:** STYLE = Shonen anime style · SUBJECT = young ice mage girl, silver hair, white fur-trimmed cloak · ACTION = summoning a storm of ice crystals from raised hands · CAMERA = fast camera pan · LIGHTING = cold blue moonlight · MOOD = intense and dramatic · SOUND = dramatic orchestral swell · QUALITY = high detail, bold outlines

**Final prompt:**
```
Shonen anime style, young ice mage girl with silver hair and blue eyes in a white fur-trimmed cloak, summoning a storm of ice crystals from her raised hands, crystals swirling upward, fast camera pan, cold blue moonlight, intense and dramatic, with dramatic orchestral swell, high detail, bold outlines
```
**Negative:** `3D render, realistic, blurry face, extra fingers, static pose, warm colors`
**Best tool: Kling 4.0** — action aur particle effects (ice crystals) mein strong hai, aur lambi clips (30s tak) se storm ka poora build-up dikhaya ja sakta hai.

### 2. Train station par umbrella (Shojo romance)

**Slots:** STYLE = Shojo anime style · SUBJECT = boy and girl sharing one umbrella · ACTION = standing close, smiling shyly as rain falls around them · CAMERA = slow dolly-in · LIGHTING = warm sunset glow through rain · MOOD = tender and romantic · SOUND = quiet piano · QUALITY = high detail, soft focus

**Final prompt:**
```
Shojo anime style, soft pastel colors, a boy and a girl sharing one transparent umbrella at a quiet train station, standing close and smiling shyly as rain falls around them, sparkling eyes, slow dolly-in, warm sunset glow through the rain, tender and romantic, with quiet piano, high detail, dreamy soft-focus background
```
**Negative:** `dark, gritty, realistic, 3D, harsh shadows, crowd`
**Best tool: Pika 2.5** — soft anime looks aur emotional close-ups mein acha hai; is scene mein tez action nahi, is liye Pika ka gentle motion kaafi hai.

### 3. Samundar par train (Ghibli-style wonder)

**Slots:** STYLE = Whimsical hand-painted anime style · SUBJECT = old steam train crossing a bridge over the sea · ACTION = gliding slowly, smoke curling into the dusk sky · CAMERA = slow pan following the train · LIGHTING = warm dusk light, pink and gold sky · MOOD = peaceful and nostalgic · SOUND = soft ambient wind · QUALITY = high detail, painted background

**Final prompt:**
```
Whimsical hand-painted anime style, old steam train crossing a long bridge over a calm sea at dusk, gliding slowly with smoke curling into the pink and gold sky, small warm lights glowing in the windows, slow pan following the train, warm dusk light, peaceful and nostalgic, with soft ambient wind, high detail, detailed painted background
```
**Negative:** `CGI, 3D render, cyberpunk, dark, fast cuts, modern train`
**Best tool: Kling 4.0** — painted/anime backgrounds aur slow cinematic motion mein strong hai; train ka smooth glide is ki motion quality se acha banega.

---

## Toon / Cartoon (4–6)

### 4. Lomri detective (2D comedy-mystery)

**Slots:** STYLE = 2D cartoon animation style · SUBJECT = clever fox detective in a brown trench coat, holding a magnifying glass in one hand, other hand on hip — exactly two hands · ACTION = examining giant glowing footprints on the floor · CAMERA = static camera, locked-off shot · LIGHTING = warm practical lighting · MOOD = playful and curious · SOUND = upbeat electronic music · QUALITY = high detail, cel animation look

**Final prompt (v2 — 17 Nov 2026: hand-count fix; v1 clip ke aakhri scene mein 3rd hand artifact nikla tha, user ne pakda):**
```
2D cartoon animation style, bold black outlines, bright flat colors, clever fox detective in a brown trench coat holding a magnifying glass in one hand, other hand on hip, exactly two hands, examining giant glowing footprints on the floor, exaggerated curious expression, squash and stretch motion, static camera locked-off shot, warm practical lighting, playful and curious, with upbeat electronic music, high detail, cel animation look
```
**Negative:** `realistic, 3D, photographic, dark, muted colors, extra hands, extra limbs, deformed hands`
**Best tool: Pika 2.5** — 2D cartoon aur squash-and-stretch motion mein acha hai; static camera se character ka expression saaf rehta hai.

### 5. Robot baker (3D cute)

**Slots:** STYLE = 3D animated film style · SUBJECT = tiny round robot with big glowing eyes and a flour-dusted apron · ACTION = taking its first wobbly steps across the kitchen table toward a mixing bowl · CAMERA = slow dolly-in · LIGHTING = soft studio lighting · MOOD = charming and heartwarming · SOUND = quiet piano · QUALITY = high detail, soft depth of field

**Final prompt:**
```
3D animated film style, tiny round robot with big glowing eyes and a flour-dusted apron, taking its first wobbly steps across a wooden kitchen table toward a mixing bowl, flour puffs with each step, slow dolly-in, soft studio lighting, warm color palette, charming and heartwarming, with quiet piano, high detail, shallow depth of field
```
**Negative:** `2D, flat, realistic human, scary, dark`
**Best tool: Kling 4.0** — 3D render quality aur chhote character ke detailed motion mein strong hai; flour particles bhi achhe banenge.

### 6. Clay astronaut (Claymation)

**Slots:** STYLE = Claymation stop-motion style · SUBJECT = handmade clay astronaut with a round helmet · ACTION = planting a tiny flag on a miniature moon surface · CAMERA = slow tilt up · LIGHTING = warm practical lighting · MOOD = proud and whimsical · SOUND = soft ambient wind · QUALITY = high detail, handmade texture

**Final prompt:**
```
Claymation stop-motion style, handmade clay astronaut with a round helmet planting a tiny flag on a miniature moon surface, visible fingerprints texture, small clay stars hanging above, slow tilt up, warm practical lighting, proud and whimsical, with soft ambient wind, high detail, charming frame-by-frame motion
```
**Negative:** `smooth CGI, realistic, 2D anime, glossy, fast motion`
**Best tool: Runway Gen-4.5** — style control mein best hai; claymation ka handmade texture aur frame-by-frame feel Runway ke control se sab se qareeb aayega. (SOUND slot hata do — Runway silent hai.)

---

## Faceless Shorts (7–9)

### 7. Bachat ka jar (Finance short)

**Slots:** STYLE = Clean motion graphics style · SUBJECT = glass jar on a wooden table · ACTION = slowly filling with glowing golden coins, coins dropping in one by one · CAMERA = slow dolly-in · LIGHTING = soft window light · MOOD = inspiring and triumphant · SOUND = upbeat electronic music · QUALITY = high detail, smooth motion

**Final prompt:**
```
Clean motion graphics style, glass jar on a wooden table slowly filling with glowing golden coins, coins dropping in one by one with soft golden glow, smooth animated numbers counting up beside the jar, slow dolly-in, soft window light, inspiring and triumphant, with upbeat electronic music, high detail, smooth motion
```
**Negative:** `realistic footage, messy, cluttered, cartoon characters, text on screen`
**Best tool: Muse-native (test) ya Kling 4.0 (final)** — pehle Muse se 10-sec test clip banao (style check), phir Kling se final clip (motion graphics ke smooth motion ke liye). Voice + captions baad mein lagenge (Workflow v2).

### 8. Jaagta hua AI dimagh (Tech short)

**Slots:** STYLE = Sci-fi cinematic style · SUBJECT = glowing brain made of light circuits floating in a dark studio · ACTION = circuits lighting up one by one, pulsing with energy · CAMERA = slow orbit camera · LIGHTING = dramatic blue and orange lighting · MOOD = mysterious and awe-inspiring · SOUND = upbeat electronic music · QUALITY = high detail, sharp focus

**Final prompt:**
```
Sci-fi cinematic style, glowing brain made of light circuits floating in a dark studio, circuits lighting up one by one and pulsing with energy, small holographic icons orbiting around it, slow orbit camera, dramatic blue and orange lighting, mysterious and awe-inspiring, with upbeat electronic music, high detail, sharp focus
```
**Negative:** `cartoon, daylight, people, text on screen, medieval`
**Best tool: Veo 3.1** — realism + native audio dono chahiye (tech short mein background hum/music); Veo ka lighting aur detail is scene ke liye best hai.

### 9. Ret jo sitare ban jaye (Motivation / time short)

**Slots:** STYLE = Cinematic realistic video · SUBJECT = glass hourglass on a dark table · ACTION = falling sand turning into tiny glowing stars as it lands · CAMERA = slow zoom in · LIGHTING = dramatic rim lighting · MOOD = inspiring and triumphant · SOUND = dramatic orchestral swell · QUALITY = photorealistic, film grain

**Final prompt:**
```
Cinematic realistic video, glass hourglass on a dark table, falling sand turning into tiny glowing stars as it lands in the lower bulb, stars swirling gently, slow zoom in, dramatic rim lighting, deep blue and gold palette, inspiring and triumphant, with dramatic orchestral swell, photorealistic, film grain
```
**Negative:** `cartoon, bright daylight, people, text, cluttered background`
**Best tool: Veo 3.1** — photorealistic detail aur magical-realism (ret → sitare) dono Veo ke strong points hain; native audio se orchestral swell bhi saath aayega.

---

## Cinematic Ads (10–12)

### 10. Khud bandhne wale laces (Sneaker ad)

**Slots:** STYLE = Cinematic realistic video · SUBJECT = sleek white and orange running shoe · ACTION = laces tying themselves in mid-air · CAMERA = slow orbit camera · LIGHTING = dramatic rim lighting with orange accent light · MOOD = energetic and premium · SOUND = upbeat electronic music · QUALITY = photorealistic, shallow depth of field

**Final prompt:**
```
Cinematic realistic video, sleek white and orange running shoe floating above a reflective studio floor, laces tying themselves in mid-air, dust particles floating in the light beam, slow orbit camera, dramatic rim lighting with orange accent light, energetic and premium, with upbeat electronic music, photorealistic, shallow depth of field
```
**Negative:** `cartoon, daylight, people, text, logo`
**Best tool: Runway Gen-4.5** — product control (orbit, lighting, exact product look) mein best hai; silent hai to music baad mein lagao (Sound Layering, file 10 section 4).

### 11. Dil ki dhadkan wali ghari (Smartwatch ad)

**Slots:** STYLE = Cinematic realistic video · SUBJECT = sleek black smartwatch · ACTION = screen lighting up with a glowing heartbeat graph, water droplets sliding off the glass · CAMERA = slow dolly-in · LIGHTING = dramatic rim lighting, cool blue accent · MOOD = sleek and futuristic · SOUND = quiet piano · QUALITY = photorealistic, macro detail

**Final prompt:**
```
Cinematic realistic video, sleek black smartwatch floating in a dark studio, screen lighting up with a glowing heartbeat graph, water droplets sliding off the glass, slow dolly-in, dramatic rim lighting with cool blue accent, sleek and futuristic, with quiet piano, photorealistic, macro detail, shallow depth of field
```
**Negative:** `cartoon, daylight, people, text, logo, messy background`
**Best tool: Kling 4.0** — macro detail aur water physics (droplets) mein strong hai; product ka premium look Kling ke 4K output se acha banega.

### 12. Subah ki coffee (Coffee ad)

**Slots:** STYLE = Cinematic realistic video · SUBJECT = ceramic coffee cup on a wooden windowsill · ACTION = steam rising and curling into a heart shape, morning light streaming through · CAMERA = static camera, locked-off shot · LIGHTING = golden-hour light · MOOD = warm and comforting · SOUND = gentle rain sounds · QUALITY = photorealistic, film grain

**Final prompt:**
```
Cinematic realistic video, ceramic coffee cup on a wooden windowsill at sunrise, steam rising and curling into a soft heart shape, golden-hour light streaming through the window, dust motes drifting in the light, static camera locked-off shot, warm and comforting, with gentle rain sounds, photorealistic, film grain, shallow depth of field
```
**Negative:** `cartoon, dark, people, text, cluttered, cold colors`
**Best tool: Veo 3.1** — warm realistic light, steam physics aur native ambient sound (rain) — teeno Veo ke strong points hain.

---

## In prompts ko apna banao (3 rules)

1. **Subject badlo, formula nahi** — SUBJECT aur ACTION badlo, baaki slots ka order wahi rakho.
2. **Ek prompt, ek clip** — 12 prompts mein se koi bhi ek hi 10-sec clip ke liye hai. Lambi video ke liye Clip-Consistency System (file 10, section 2) se kai clips joro.
3. **Pehle test karo** — kisi bhi prompt ko final video mein use karne se pehle ek test clip banao aur Quality Rubric (file 10, section 5) par check karo.
