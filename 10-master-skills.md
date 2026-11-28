# 10 — Master Skills (Muse ke khud develop kiye hue methods)

> **Imandaar had — pehle parho:** Ye methods Muse ko nayi superpowers nahi dete. Sab limits wahi hain jo `LIMITS.md` aur file 09 mein hain: GPU nahi hai, native clips ~10 second ke hain, ek message mein max 6 clips, sound sirf synthesized (audio input nahi), lip-sync control nahi. "Better" ka matlab hai: zyada tez aur pakke tareeqe, behtar prompt craft, consistent clips, aur har video par quality check — nayi capabilities nahi. Jo cheez yahan nahi ho sakti, wo is file ke methods se bhi nahi hogi.

## Researched vs Original — farq kya hai

- **Files 01–09 = researched:** Web se jama ki gayi maloomat — tools, styles, prices, workflows. Ye batati hain ke duniya mein kya maujood hai.
- **Files 10–11 = original:** Muse ne khud develop kiye hue frameworks — Master Prompt Formula, Clip-Consistency System, Faceless Shorts Workflow v2, Sound Layering Method, Quality Rubric, aur 12 premium prompts. Ye batate hain ke kaam **kaise** karna hai, step by step, is library ki maloomat par bane hue.
- Original methods ko test karne ka plan `tests/MASTER-TEST-PLAN.md` mein hai. Tests 17 Nov 2026 ko ho gaye — results `tests/MASTER-TEST-RESULTS.md` mein hain: video 3/3 PASS, ffmpeg mixing 5/5 PASS. Is liye ye methods ab "tested" hain (sound ka mood sun kar verify nahi hua — Muse playback sun nahi sakti).

---

## 1. UR SOHAIB Master Prompt Formula

Har video prompt isi order mein banao — 8 slots, hamesha isi sequence mein:

```
[STYLE] → [SUBJECT] → [ACTION] → [CAMERA] → [LIGHTING] → [MOOD] → [SOUND] → [QUALITY]
```

### Slot order kyun matter karta hai

Video models prompt ko sequence mein parhte hain aur **pehle words ko zyada wazan** dete hain (attention mechanism — shuru ke tokens poori generation ka frame set kar dete hain). Is liye:

- **STYLE pehle** — agar style pehle nahi likha to model apna default look (aksar realistic) le leta hai, aur baad mein likhe style words us ko poori tarah badal nahi pate.
- **SUBJECT + ACTION beech mein** — ye clip ka "kya ho raha hai" hai. Model is ko style ke frame ke andar bhar deta hai.
- **CAMERA + LIGHTING us ke baad** — ye "kaise dikh raha hai" hai. Ye subject ko badalte nahi, us ki presentation badalte hain.
- **MOOD + SOUND aakhir ke qareeb** — atmosphere. Ye poori clip ka ehsaas set karte hain.
- **QUALITY aakhir mein** — technical finish (`high detail`, `film grain`). Ye polish hai, content nahi.

**Galti jo sab karte hain:** Pehle action likhna ("a boy running through city, anime style...") — model pehle realistic boy bana leta hai, phir "anime style" sirf colors par asar karta hai, look par nahi.

### Word banks (har slot ke liye ready phrases)

**STYLE** (ek chuno, hamesha pehla phrase):
- `Cinematic realistic video`
- `Shonen anime style`
- `2D cartoon animation style`
- `3D animated film style`
- `Whimsical hand-painted anime style`

**SUBJECT** (character block — file 10 section 2 se word-for-word copy karo):
- `young ice mage girl with silver hair and blue eyes, white fur-trimmed cloak`
- `clever fox detective in a brown trench coat, holding a magnifying glass`
- `sleek white and orange running shoe`
- `glass jar slowly filling with glowing golden coins`
- `tiny round robot with big glowing eyes and a flour-dusted apron`

**ACTION** (ek hi action — ek clip = ek action):
- `summoning a storm of ice crystals from her raised hands`
- `slowly turning toward camera and smiling`
- `laces tying themselves in mid-air`
- `coins dropping in one by one with soft golden glow`
- `taking its first wobbly steps across the kitchen table`

**CAMERA** (ek hi move):
- `slow dolly-in`
- `fast camera pan`
- `slow orbit camera`
- `aerial drone shot`
- `static camera, locked-off shot`

**LIGHTING** (ek phrase):
- `golden-hour light`
- `neon night glow`
- `soft window light`
- `dramatic rim lighting`
- `warm practical lighting`

**MOOD** (ek phrase):
- `intense and dramatic`
- `peaceful and nostalgic`
- `playful and funny`
- `mysterious and tense`
- `inspiring and triumphant`

**SOUND** (sirf native-audio tools mein — Muse-native aur Veo; silent tools mein is slot ko chhor do aur music baad mein lagao, section 4 dekho):
- `with quiet piano`
- `with upbeat electronic music`
- `with gentle rain sounds`
- `with dramatic orchestral swell`
- `with soft ambient wind`

**QUALITY** (1–3 phrases, aakhir mein):
- `high detail`
- `film grain`
- `photorealistic`
- `24fps`
- `sharp focus, clean composition`

### Prompt Amplifier — kamzor prompt ko Formula se rebuild karo

Koi bhi ek-line prompt mile to ye 4 steps lagao:

1. **Weak prompt lo** — jaisa user ne likha, waisa.
2. **Har slot bharo** — jo slot missing hai, user se poochho ya sensible default lo aur user ko batao ke tum ne kya assume kiya.
3. **Slots ko order mein joro** — ek paragraph, comma-separated, STYLE pehle.
4. **Negative prompt alag likho** — jo nahi chahiye (file 02 ke negative prompts se lo).

### Before / After — Example 1: Anime

**BEFORE (weak):**
```
anime boy fighting
```
Masla: Style vague hai (kaun sa anime?), subject mein koi tafseel nahi, action generic hai, camera/lighting/mood kuch nahi.

**AFTER (Formula se):**
```
Shonen anime style, young swordsman with silver hair and a torn blue jacket, drawing a glowing katana on a rainy rooftop at night, fast camera pan, neon night glow reflecting on wet tiles, intense and dramatic, with dramatic orchestral swell, high detail, bold outlines
```
Negative: `3D render, realistic, blurry face, extra fingers, static pose`
Slots: STYLE = Shonen anime · SUBJECT = swordsman · ACTION = drawing katana · CAMERA = fast pan · LIGHTING = neon night · MOOD = intense · SOUND = orchestral · QUALITY = high detail.

### Before / After — Example 2: Faceless Short

**BEFORE (weak):**
```
video about saving money
```
Masla: Ye topic hai, visual nahi. Model ko pata nahi kya dikhana hai.

**AFTER (Formula se):**
```
Clean motion graphics style, glass jar on a wooden table slowly filling with glowing golden coins, coins dropping in one by one, slow dolly-in, soft window light, inspiring and triumphant, with upbeat electronic music, high detail, smooth motion
```
Negative: `realistic footage, messy, cluttered, cartoon characters, text on screen`
Slots: STYLE = motion graphics · SUBJECT = glass jar + coins · ACTION = coins dropping in · CAMERA = slow dolly-in · LIGHTING = soft window light · MOOD = inspiring · SOUND = upbeat electronic · QUALITY = high detail.
Note: Faceless Short mein visual sirf background hai — asal message voice + captions mein hota hai (Workflow v2, section 3).

### Before / After — Example 3: Product Ad

**BEFORE (weak):**
```
shoes ad
```
Masla: Kaun se shoes? Kya ho raha hai? Kahan? Kuch nahi likha.

**AFTER (Formula se):**
```
Cinematic realistic video, sleek white and orange running shoe floating above a reflective studio floor, laces tying themselves in mid-air, slow orbit camera, dramatic rim lighting with orange accent light, energetic and premium, with upbeat electronic music, photorealistic, shallow depth of field
```
Negative: `cartoon, daylight, people, text, logo`
Slots: STYLE = cinematic realistic · SUBJECT = running shoe · ACTION = laces tying themselves · CAMERA = slow orbit · LIGHTING = rim lighting · MOOD = energetic premium · SOUND = upbeat electronic · QUALITY = photorealistic.

---

## 2. Clip-Consistency System — har clip mein ek jaisa character aur style

**Masla (file 03 section 6 se):** AI video ka sab se bara masla — har clip mein character ka chehra, kapre ya style badal jata hai. Ye system us ka hal hai: 4 parts, hamesha ikathe use karo.

### Part 1 — Style-Lock Sheet (har project ki pehli cheez)

Project shuru karne se pehle ye sheet banao aur har prompt mein is ke phrases **word-for-word** copy karo:

```
PROJECT: [naam, e.g. "Aya ki kahani — Episode 1"]
STYLE-LOCK (har prompt ke pehle words): Shonen anime style, bold outlines, vibrant colors
PALETTE (3 colors, hamesha yehi): deep blue, gold, warm orange
LIGHTING-LOCK: golden-hour light
CAMERA DEFAULT: slow dolly-in (jab tak scene kuch aur na maange)
ASPECT: 9:16 (Shorts) / 16:9 (YouTube)
CHARACTER-BLOCK: dekho neeche (Part 2)
```

**Rule:** Sheet mein likha phrase badla to wo naya project hai — purane clips se match nahi karega.

### Part 2 — Character-Block Template (copy-paste, kabhi reword mat karo)

```
[CHARACTER-BLOCK — har prompt mein word-for-word copy karo]
A young man, 25 years old, short black hair, round glasses, red hoodie, friendly smile, slim build
```

**Rules:**
- Block mein **sirf wohi** likho jo har clip mein same rehna hai: umar, baal, chehra, kapre, jism, expression.
- Block ko kabhi "behtar" banane ke liye reword mat karo — har reword ek naya chehra banata hai.
- Agar outfit ya look badalna hai to **naya block + version number** banao (`CHARACTER-BLOCK v2`) aur sheet mein likho ke v2 kis scene se shuru hota hai.
- Block ko Master Formula ke SUBJECT slot mein daalo.

### Part 3 — Image-First Workflow (sab se reliable tareeqa)

Text-to-video se shuru mat karo. Ye order follow karo:

1. **Reference image banao** — Muse image generation se (ek request mein max 4 images): 1 hero reference (front view, full character) + 3 supporting (side angle, ek expression, ek outfit detail).
2. **Har clip image-to-video se banao** — usi hero reference image se. Har clip ke prompt mein style-lock phrase + character-block bhi likho (image akeli kaafi nahi).
3. **Muse-native mein `snapshot_id` use karo** — pehli generation ko reference karke visual context agle clips mein carry karo (file 09 section 1).
4. **Har naye clip se pehle reference image dobara do** — model ko "yaad" nahi rehta; har generation fresh hoti hai.

### Part 4 — Seed Discipline + Continuity Checklist

**Seed discipline:**
- Jahan tool seed deta hai (Kling, Runway), **ek hi seed** har clip mein reuse karo aur us seed ko project sheet mein likh lo.
- Muse-native mein seed nahi hai — wahan `snapshot_id` + reference image hi seed ka kaam karte hain.
- Seed/snapshot badla to consistency dobara se banani paregi — is liye inhe project notes mein likhna zaroori hai.

**Continuity checklist — har clip generate karne se pehle tick karo:**

- [ ] Outfit character-block jaisa hai?
- [ ] Baal (style + color) same hain?
- [ ] Background/palette style-lock sheet jaisa hai?
- [ ] Lighting lighting-lock jaisa hai?
- [ ] Camera direction pichle clip se match karti hai? (character left ja raha tha to achanak right nahi)
- [ ] Time of day same hai? (din ki scene mein achanak raat nahi)
- [ ] Scale/proportions same hain? (character achanak bara/chhota nahi)

**Drift fix ladder (agar phir bhi chehra badal jaye):**
1. Wahi prompt dobara generate karo (retry — aksar doosri baar theek ho jata hai).
2. Reference image dobara do + character-block prompt ke shuru mein le aao.
3. Clip chhota karo ya chehre se door shot lo (2–3 sec, wide shot — drift kam nazar aata hai).
4. Problem shot ko cut karo ya B-roll se replace karo — ek kharab clip poori video kharab karta hai.

---

## 3. Faceless Shorts Master Workflow v2

Ye file 07 (a) ka improved version hai. 07 (a) ke 6 steps wahi hain — v2 un mein 4 cheezein add karta hai: hook bank, retention structure, quality gate, aur speed-run variant.

### (a) Hook Formula Bank — 5 hook types (pehle 2 second ke liye)

Hook bolne **aur** screen text dono mein aana chahiye. Ek type chuno:

| # | Type | Formula | Example (Roman Urdu) |
|---|---|---|---|
| 1 | Shock number | "[Number] [cheezein] jo [hairat]" | "Ye 3 tools FREE hain — aur 99% log inhe nahi jante" |
| 2 | Mistake callout | "Ye ghalti [kaun] karta hai" | "Ye ghalti har beginner karta hai — tum bhi?" |
| 3 | Promise / result | "[Waqt] mein [nateeja]" | "30 din mein pehla Short banane ka poora tareeqa" |
| 4 | Question | "Kya tum bhi [khwahish]?" | "Kya tum bhi bina face dikhaye video banana chahte ho?" |
| 5 | Story / open loop | "Maine [kya kiya] — ye raha [kaise]" | "Maine apna pehla Short 2 ghante mein banaya — ye raha tareeqa" |

**Hook rules:** Hook 8 words se zyada lamba nahi. Hook mein "aaj hum baat karenge" jaisa intro kabhi nahi — seedha point par aao.

### (b) Retention Structure — visual change har 3–5 second

07 (a) ka rule wahi hai (har 3–5 sec mein visual change) — v2 us ke liye **pattern-interrupt list** deta hai. Jab bhi 4 second se zyada ek hi visual chal raha ho, is list se ek interrupt lagao:

1. **Zoom punch** — 0.2 sec tez zoom-in (ek beat par)
2. **Text pop** — ek key word screen par bara kar ke dikhao
3. **SFX hit** — whoosh/pop (section 4)
4. **B-roll cut** — naya clip ya stock footage
5. **Color flash** — ek frame ka color accent (brand color)
6. **Speed ramp** — 0.5 sec slow-mo phir normal
7. **Question on screen** — "Tum kya karte?" jaisa text
8. **Countdown number** — "Point 2/3" dikhao
9. **Split screen** — pehle/baad comparison
10. **Reaction image** — meme-style expression (copyright-free)

**Rule:** Ek Short mein 2–3 interrupts kaafi hain — har 3 second mein interrupt lagana video ko pareshan kar deta hai.

### (c) 10-Point Quality Gate — export se pehle (sab tick hone chahiye)

- [ ] 1. Hook pehle 2 sec mein hai (bola + screen text)?
- [ ] 2. Captions on hain aur proofread hue hain?
- [ ] 3. Music voice se halki hai (20–25%)?
- [ ] 4. Visual change har 3–5 sec mein hai?
- [ ] 5. Koi clip 10 sec se zyada static nahi?
- [ ] 6. Text safe area ke andar hai (kinaron se door)?
- [ ] 7. Audio levels consistent hain (koi clip achanak tez/halki nahi)?
- [ ] 8. CTA end mein hai (subscribe/follow/comment)?
- [ ] 9. Thumbnail + title ready hain?
- [ ] 10. Copyrighted music ya footage nahi hai?

**Rule:** Koi bhi point fail ho to export mat karo — pehle fix karo. (Poora scoring rubric section 5 mein hai.)

### (d) 30-Minute Speed-Run Variant (roz ek Short ke liye)

Jab waqt kam ho to full pipeline ki bajaye ye variant use karo:

```
0:00–5:00   Script — Muse se hook + 3 points ka draft lo, khud edit karo
5:00–10:00  Voice — CapCut free TTS (ya Muse TTS), ek take mein
10:00–20:00 Visuals — 4–5 clips: 3 stock footage (Pexels) + 1–2 AI clips
            (Master Formula se, style-lock sheet ke saath)
20:00–25:00 Captions + music — CapCut auto-captions, quick proofread,
            Suno ka pehle se bana track, volume 20–25%
25:00–30:00 Quality gate (10 points) + export 9:16 + upload
```

**Speed-run rules:** Ek hi style. Lip-sync nahi. Stock footage allowed hai. Captions auto + sirf ghaltiyan fix karo, design mat badlo. Agar 30 min mein na ho to scope chhota karo (2 points ki bajaye 3), waqt mat barhao.

---

## 4. Sound Design Layering Method — 3 layers, ek mix

**Tareeqa:** Sound ko 3 layers mein socho — har layer ka apna kaam hai, aur kabhi 2 layers ek saath loud nahi hoti.

| Layer | Kya hai | Volume | Kaam |
|---|---|---|---|
| **1. Voice bed** | Narration / TTS / dialogue | 100% (reference) | Asal message — sab se upar, sab se saaf |
| **2. Music bed** | Background music (Suno / royalty-free) | Voice ka **20–25%** | Mood — voice ke neeche, kabhi us se upar nahi |
| **3. SFX accents** | Whoosh, pop, ding, riser, impact | Short bursts, 60–80% | Beats — sirf visual moments par, chhote jhatke |

**Mixing rules:**
- Music **hamesha** voice ke neeche duck hoti hai (jab voice bole, music aur halki ho jaye).
- SFX sirf beats par lagao — har second SFX lagana shor ban jata hai.
- Aakhir mein poora mix loudness-normalize karo taake har video ka volume ek jaisa lage.

### ffmpeg mixing commands (REAL SYNTAX — 17 Nov 2026 ko TESTED, 5/5 PASS, dekho `tests/MASTER-TEST-RESULTS.md`)

> ⚠️ **Ye commands test karne wale hain** — parent agent inhe `tests/MASTER-TEST-PLAN.md` ke hisaab se chala kar verify karega. Syntax ffmpeg 8.1.2 (is machine par installed) ke liye likha gaya hai. Test se pehle inhe "verified" mat kaho.

**Step 1 — Music bed tayyar karo (volume 22% + fade in/out):**
```bash
ffmpeg -i music.mp3 -af "volume=0.22,afade=t=in:st=0:d=1,afade=t=out:st=28:d=2" music_bed.mp3
```
Note: `st=28` ka matlab hai fade-out 28 second par shuru — apni music ki length ke hisaab se badlo (length minus 2).

**Step 2 — Voice + music mix karo, music ko voice se duck karwao:**
```bash
ffmpeg -i voice.mp3 -i music_bed.mp3 -filter_complex "[1:a][0:a]sidechaincompress=threshold=0.02:ratio=8:attack=200:release=500[ducked];[0:a][ducked]amix=inputs=2:duration=first:normalize=0[a]" -map "[a]" -c:a aac mix.m4a
```
Samajh: `sidechaincompress` music ko tab dabata hai jab voice bol rahi hoti hai (voice sidechain hai, music dabne wali cheez hai). `threshold=0.02` = halki awaaz par bhi ducking shuru. `ratio=8` = dabna kaafi strong. `amix` dono ko milata hai.

**Step 3 — SFX accent ek khaas waqt par lagao (example: 5 second par whoosh):**
```bash
ffmpeg -i mix.m4a -i whoosh.mp3 -filter_complex "[1:a]adelay=5000:all=1,volume=0.7[sfx];[0:a][sfx]amix=inputs=2:duration=first:normalize=0[a]" -map "[a]" -c:a aac mix_sfx.m4a
```
Samajh: `adelay=5000` = SFX 5,000 ms (5 sec) delay ke baad bajega. Har SFX ke liye alag `adelay` value use karo. Ek se zyada SFX hon to command mein aur inputs add karo.

**Step 4 — Poora mix loudness-normalize karo (har video ek jaisa volume):**
```bash
ffmpeg -i mix_sfx.m4a -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:a aac -ar 48000 final_audio.m4a
```
Samajh: `I=-16` = -16 LUFS integrated loudness (YouTube/streaming speech ke liye standard). `TP=-1.5` = true peak -1.5 dB (clipping se bachao). `LRA=11` = loudness range.

**Step 5 — Final audio ko video par lagao:**
```bash
ffmpeg -i video.mp4 -i final_audio.m4a -c:v copy -c:a aac -shortest final.mp4
```
Note: Ye pattern file 09 mein tested hai (merge command) — sirf audio file nayi hai.

### Mood → SFX table (kab kaun sa SFX)

| Moment | SFX | Timing |
|---|---|---|
| Hook (pehle 2 sec) | Riser / whoosh | Hook ke pehle word par |
| Point reveal ("Point 1...") | Pop / ding | Number/text appear hote hi |
| Clip transition | Whoosh (halka) | Cut ke theek pehle |
| Emotional moment | Soft piano note / heartbeat | Pause ke dauraan |
| Action / impact | Impact hit / boom | Visual impact ke saath |
| Before CTA | Riser (tez hota hua) | CTA se 2 sec pehle |
| End / subscribe | Chime + riser | Aakhri frame par |
| Funny moment | Boing / record scratch | Punchline par |

**SFX kahan se:** Pixabay Sounds, Freesound, Zapsplat (free, attribution check karo), ya Suno se SFX-style short clips. File 06 mein tafseel hai.

---

## 5. Quality Rubric — har video ko 10 mein se score karo

Har video (Short ho ya long-form) ko export se pehle is rubric par score karo. Har point 0 ya 1. **Pass = 8/10 ya zyada.** 8 se kam ho to failing points fix karo, phir dobara score karo.

| # | Point | 1 milega jab... | Fail ho to one-line fix |
|---|---|---|---|
| 1 | Hook | Pehle 2 sec mein clear hook (bola + text) | Hook bank (section 3a) se naya hook lo, pehle frame par text lagao |
| 2 | Visual pace | Har 3–5 sec mein visual change | Pattern-interrupt list (section 3b) se 2 interrupts lagao |
| 3 | Captions | Captions on, proofread, parhne mein aasan | CapCut auto-captions dobara chalao, ghaltiyan haath se fix karo |
| 4 | Audio balance | Voice saaf, music 20–25%, koi clipping nahi | Section 4 ka mix dobara karo, music volume 0.22 par rakho |
| 5 | Style consistency | Ek style, character har clip mein same | Style-lock sheet + character-block check karo, drift wali clip dobara banao |
| 6 | Text safety | Text safe area ke andar, AI frames mein gibberish text nahi | Text editor/ffmpeg se lagao, AI se text generate mat karwao |
| 7 | Export settings | Platform ke hisaab se (Shorts: 9:16, 1080x1920, 30fps) | File 07 ki export cheat sheet se settings match karo |
| 8 | Originality | Apna angle — kisi aur ka copy nahi | Ek apni misal ya apna opinion add karo |
| 9 | CTA | End mein clear call to action (subscribe/comment/follow) | Aakhri 3 sec mein CTA text + voice dono mein daalo |
| 10 | Thumbnail + title | Dono ready, curiosity + keyword | Muse se thumbnail banao, title mein ek number + ek keyword rakho |

**Muse ka kaam:** Jab user video banaye to Muse khud is rubric par score karegi (jo cheezein check kar sakti hai — script, prompts, captions text, export settings) aur 8 se kam par fix list degi. Jo cheezein Muse dekh/sun nahi sakti (asal video playback), un par user se poochhegi ya frames nikaal kar check karegi. **Frame check rule (17 Nov 2026 ka lesson — A2 test mein 3rd hand artifact sirf aakhri scene mein nikla tha):** har clip ke 3s, 7s AUR 9s (aakhri 2 sec) frames dekho, sirf beech wale frames par bharosa mat karo. **Hand-count discipline:** character wale prompts mein haathon ki ginti saaf likho — e.g. "one hand holding magnifier, other hand on hip" — taake model teesra haath na bana de.

---

## Status

- Developed: 17 Nov 2026 — original methods, library (files 01–09) par bane hue.
- Testing: tested 17 Nov 2026 — video 2/3 clean PASS + A2 PARTIAL (toon clip ke aakhri scene mein 3rd hand artifact, user ne pakda, 9s frame se confirm hua; pehle "3/3 PASS" likha gaya tha — correct kar diya), ffmpeg mixing 5/5 PASS (`tests/MASTER-TEST-RESULTS.md`). Ek note: step 2 ki ducking command chali aur levels theek hain, lekin ducking ka asar asli voice+music par hi wazeh hoga (tone test mein dono tones constant thi).
- Limits: LIMITS.md aur file 09 wahi laagu hain — ye methods capabilities nahi badhate.

---

## 6. Higgsfield / Freefield se seekhe methods (20 Nov 2026)

Higgsfield ke models copy nahi ho sakte (unke servers par hain, zyada tar
third-party: ByteDance, Google, Kuaishou), lekin unke **methods** is file aur
`ai-video-master` skill mein aa gaye hain. Poori library:
`~/workspace/higgsfield/` (files 01–08).

### 6.1 Camera vocabulary (Cinema Studio 4.0 se)

Formula ke CAMERA slot mein move + lens + speed teeno likho:

- **Moves:** orbit/arc 360°, crane shot, dolly zoom, FPV drone dive, whip
  pan, slow push-in, tracking shot, low-angle hero shot, high-angle, Dutch
  angle, POV, rack focus.
- **Lens:** 35mm prime (natural), 85mm portrait (close-up, bokeh), 8mm wide
  (epic scale), telephoto compression (distant feel).
- **Aperture/DoF:** f/1.4 wide open (creamy background), deep focus.
- **Film look:** 35mm film grain, 8mm vintage, DV camcorder, clean modern.
- **Rule:** ek clip = ek camera move (Muse-native limit). Freefield ka
  cinema-video 3 moves tak karta hai — wo Modal GPU par hai, yahan nahi.

### 6.2 Soul ID-style character consistency (bina training)

- Project start mein **character reference sheet**: front, three-quarter,
  profile, 2–3 expressions (image-first workflow).
- Fixed character-block word-for-word + drift locks har prompt mein.
- Last-frame chaining (clip N ka aakhri frame → clip N+1 ka image input).
- Naye scene se pehle reference set review karo; pehle 1–3 images se test
  clip (Soul Cast jaisa rapid prototype), phir poora scene.

### 6.3 Character replacement (recast approach)

- Muse ke built-in tools se nahi hota. Raaste: **(1)** Freefield `recast`
  (SCAIL-2 + SAM 3.1 tracking) — Modal free GPU par; **(2)** Higgsfield
  Genjutsu object-swap — paid API, connector `custom.higgsfield` ready hai.
- Inputs: source clip 4–30s + character reference image(s).
- Deploy guide: `~/workspace/higgsfield/08-modal-deploy-guide.md`.

### 6.4 Freefield apps (Modal GPU par)

`motion-transfer`, `genjutsu`, `cinema-video` (33 camera moves),
`dub`/`speak`/`talking` (lip-sync), `music`/`sfx`, `extend-video`. Ye sab
Modal ke GPU par chalte hain — Muse ki machine par GPU nahi hai.
