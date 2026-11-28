# 03 — Animation & Effects (Motion, Camera, VFX, Consistency)

> Ye file batati hai ke clip ke **andar** motion kaise control karein — camera kahan jaye, kya hile, kya na hile, aur character har clip mein ek jaisa kaise lage.

## 1. Camera moves (prompt mein likhne wale words)

AI video tools prompt mein camera instructions samajhte hain. Ye words har tool (Veo, Kling, Runway) mein kaam karte hain:

| Camera move | Prompt words | Kab use karein |
|---|---|---|
| Dolly-in (aage) | `slow dolly-in`, `camera pushes in` | Drama, focus, reveal |
| Dolly-out (peeche) | `slow dolly-out`, `camera pulls back` | Scale dikhana, ending shot |
| Pan (side) | `slow pan left/right` | Landscape, scene dikhana |
| Tilt (upar/neeche) | `tilt up`, `tilt down` | Height, reveal |
| Tracking (saath chalna) | `tracking shot following [subject]` | Chalta hua character |
| Orbit (ghoomna) | `camera orbits around [subject]` | Product showcase, hero shot |
| Aerial / drone | `aerial drone shot`, `bird's-eye view` | Location, epic scale |
| Zoom | `slow zoom in/out` | Tension (in) ya context (out) |
| Static | `static camera, locked-off shot` | Interviews, dialogue, jab motion nahi chahiye |
| Handheld | `handheld camera, slight shake` | Realistic, documentary feel |
| FPV | `first-person view, FPV drone` | Action, immersive |

**Rule:** Ek clip mein **ek hi** camera move likho. Do moves likhe to model confuse ho jata hai ("dolly-in AND orbit" — ek bhi theek nahi hoga).

## 2. Motion control — kya hile, kya na hile

### Motion brush (Runway)
- Runway mein image par **paint** karke batao ke kaun sa hissa hile aur kis direction mein. Example: baadal right jayein, paani neeche behey, character static rahe.
- **5 directions** tak alag-alag set kar sakte ho. Camera motion bhi alag se set hoti hai.
- Best use: landscape photos ko zinda karna, product shots mein sirf ek cheez hilana.

### Motion strength / creativity settings
- Zyada tools mein **motion amount** slider hota hai (Kling: Creativity/Relevance; Runway: Motion slider).
- **Kam motion (1–3):** Portrait, dialogue, subtle movement — artifacts kam aate hain.
- **Zyada motion (7–10):** Action scenes — lekin chehre/morphing ke artifacts zyada aate hain.
- **Rule:** Pehle kam motion se test karo, phir barhao.

### Kya likhna, kya nahi
- **Likho:** Kaun hile, kaise hile, kitni tez. `The woman slowly turns her head toward camera, hair swaying gently in the breeze.`
- **Mat likho:** Bahut zyada actions ek saath. `He runs, jumps, spins, waves and laughs` — model ek bhi theek nahi karega. **Ek clip = ek action.**

## 3. Keyframe animation (start frame → end frame)

- **Kling, Hailuo H3, Pika Pikaframes** mein pehli aur aakhri frame de sakte ho.
- **Pikaframes:** 25 sec tak ke clips, keyframes ke beech smooth transitions.
- **Workflow:** Pehli frame = scene ka start (Muse se image banao), aakhri frame = scene ka end. Model beech ka motion bhar deta hai.
- **Best use:** Scene transitions, character ka ek pose se doosre pose mein jana, camera ka ek angle se doosre angle mein jana.

## 4. Morphing / transitions

- **Morph:** Ek cheez ka doosri mein badalna (e.g., caterpillar → butterfly, din → raat). Start+end frame se best hota hai.
- **AI transitions (CapCut/Runway):** Clip ke beech smooth morph — ek scene doosre mein ghul jata hai.
- **Classic transitions (editor mein):** Cut, fade, dissolve, wipe, zoom transition, whip pan, match cut (ek shape se doosri same shape — e.g., gol suraj → gol ghari).
- **Rule:** Shorts mein transitions **tez** rakho (0.2–0.5 sec). Lambi transitions bore karti hain.

## 5. VFX (visual effects)

| Effect | Kaise karein | Best tool |
|---|---|---|
| Particles (barish, barf, sparkles, embers) | Prompt mein likho: `rain falling`, `embers floating`; ya editor mein overlay | Prompt (Kling/Veo) ya CapCut overlay |
| Glitch | Prompt: `glitch effect, RGB split, digital distortion`; ya editor effect | CapCut / Premiere |
| Speed ramp | Editor mein: normal → slow-mo → normal (action moments par) | CapCut / DaVinci Resolve |
| Zoom punch | Editor mein: tez zoom-in ek beat par | CapCut |
| Light leaks / lens flare | Prompt ya overlay | Prompt ya CapCut overlay |
| Face/hair motion | Prompt mein specifically: `hair flowing in wind, subtle facial expression change, blinking` | Kling / Hailuo (micro-expressions mein strong) |
| Fire / smoke / water | Prompt mein; physics ke liye Hailuo best | Hailuo / Kling |
| Green screen / background remove | CapCut auto background removal; Runway Green Screen | CapCut / Runway |

**Slow-mo ka tareeqa:**
- AI se slow-mo generate karna mushkil hai (models tez motion ko slow nahi karte achhe se).
- **Behtar tareeqa:** Normal clip banao, phir editor mein **speed 0.5x ya 0.25x** karo. Agar clip 60fps hai to slow-mo smooth lagega. AI tools se 60fps output maango jab slow-mo ka plan ho.

## 6. Consistent character (sab se bara masla, is ka hal)

AI video ka sab se bara masla: **har clip mein character ka chehra badal jata hai.** Hal:

### Method 1: Image-to-video (sab se reliable)
1. Pehle character ki **ek reference image** banao (Muse image generation se, ya kisi image tool se).
2. Har clip **usi image se** image-to-video mode mein banao.
3. Image ke saath prompt mein character describe karo (kapre, baal, rang — wohi words har baar).

### Method 2: Character sheet
1. Character ki 4–6 images banao: front, side, expressions, outfits.
2. Har generation mein in images ko reference ke tor par do (jahan tool support karta hai — Kling "Elements", Pika "ingredients", Runway "references").
3. **Character description ko copy-paste karo** — har baar naye words mat likho. Ek fixed description banao, jaise:
   > `A young man, 25, short black hair, round glasses, red hoodie, friendly smile`
   Yehi line har prompt mein wohi rahe.

### Method 3: Seed lock (jahan available)
- Kuch tools mein **seed number** hota hai — wohi seed use karne se similar output aata hai. Har tool mein nahi hota; jahan hai, use karo.

### Method 4: Face reference tools
- **Hedra Character-3:** Ek portrait + audio se consistent talking character (file 05).
- **Kling Elements:** Character/face reference upload karke consistent rakhna.
- **Runway References:** Character/object reference images.

### Kya phir bhi badlega?
- Haath, door se chehra, tez motion — in mein drift aata hi hai. In shots ko **chhota rakho** (2–3 sec) ya chehre se door rakho.
- Agar ek clip mein chehra bigar jaye to **dobara generate karo** — retry hi hal hai (budget mein 3.5x factor isi liye hai).

## 7. Common artifacts aur un ka hal

| Masla | Wajah | Hal |
|---|---|---|
| Chehra morph ho jata hai | Tez motion / lambi clip | Clip chhoti karo, motion kam karo, I2V use karo |
| Extra fingers / haath bigarte hain | AI ki classic kamzori | Haath frame se bahar rakho ya close-up mat lo |
| Background hilta hai jab nahi chahiye | Motion brush nahi use hua | Static background prompt mein likho: `static background, only [subject] moves` |
| Text gibberish ban jata hai | AI video mein text likhna mushkil | Video mein text mat generate karwao — **editor/ffmpeg mein text lagao** (file 04) |
| Flicker / shimmer | Frame-to-frame inconsistency | Motion kam karo; ya editor mein stabilize |
| Warped objects | Complex scene | Scene simple karo; ek subject rakho |

## 8. Frame rate aur motion smoothness

- **24 fps:** Cinematic feel (film jaisa). Most AI tools default 24 fps.
- **30 fps:** Standard video, YouTube ke liye theek.
- **60 fps:** Smooth motion, slow-mo ke liye best. Kuch tools mein paid option.
- **12 fps:** Stop-motion / retro feel ke liye.
- AI tools se zyada fps maangna credits zyada khata hai — sirf jab zaroorat ho tab lo.
