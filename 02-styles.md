# 02 — Styles (Har Style Family + Prompt Templates)

> Har style ke saath ek **copyable prompt template** hai. Template mein `[brackets]` wali jagah apni cheez se badlo. Style words prompt ke **shuru** mein likho — models pehle words ko zyada wazan dete hain. Negative prompt (jo nahi chahiye) wahan likho jahan tool support karta hai (Kling, Runway mein negative prompt field hota hai; Veo mein prompt mein "no..." likhna parta hai).

## Style kaise choose karein (quick guide)

| Style | Kis ke liye best | Best tools |
|---|---|---|
| Realistic / cinematic | Faceless finance, news, documentary, product ads | Veo 3.1, Kling 4.0, Hailuo |
| Anime | Story videos, action, emotional shorts | Kling 4.0, Pika 2.5 |
| 3D cartoon (Pixar-style) | Kids content, explainer, brand mascot | Kling 4.0, Runway |
| 2D cartoon / toon | Comedy, explainer, kids | Pika 2.5, Kling 4.0 |
| Claymation / stop-motion | Unique look, artistic shorts | Kling 4.0, Runway |
| Motion graphics | Data, finance, tech explainers | Runway, CapCut templates |
| Pixel art | Gaming, retro, nostalgia | Kling 4.0, Pika 2.5 |
| Watercolor / oil painting | Poetry, art, emotional | Kling 4.0, Runway |

---

## 1. Realistic / Cinematic

**Look:** Asli camera footage jaisa — natural light, depth of field, film grain.
**Template:**
```
Cinematic realistic video, shot on 35mm film, shallow depth of field, natural golden-hour lighting, [subject + action], [location], slow dolly-in camera movement, film grain, 24fps, photorealistic
```
**Negative prompt:** `cartoon, anime, CGI, plastic skin, oversaturated, fisheye, shaky cam`
**Tips:**
- Camera words add karo: `close-up`, `wide shot`, `aerial drone shot`, `tracking shot`
- Lens words: `85mm lens`, `anamorphic`, `bokeh background`
- Lighting words: `golden hour`, `neon night`, `soft window light`, `dramatic rim light`

## 2. Anime — Shonen (action)

**Look:** Dragon Ball / Naruto / Jujutsu Kaisen jaisa — bold lines, tez action, energy effects, speed lines.
**Template:**
```
Shonen anime style, dynamic action scene, [character description] performing [action], dramatic speed lines, glowing energy aura, bold outlines, vibrant colors, intense expression, fast camera pan, 2D anime, high detail
```
**Negative prompt:** `3D render, realistic, blurry face, extra fingers, deformed hands, static pose`

## 3. Anime — Shojo (romantic / soft)

**Look:** Soft colors, bara aankhen, flowers/sparkles, emotional close-ups.
**Template:**
```
Shojo anime style, soft pastel colors, [character] [emotional moment], sparkling eyes, falling cherry blossom petals, gentle breeze moving hair, dreamy soft-focus background, delicate line art, romantic atmosphere
```
**Negative prompt:** `dark, gritty, harsh shadows, realistic, 3D`

## 4. Anime — Ghibli-style (whimsical / nature)

**Look:** Studio Ghibli jaisa — hand-painted backgrounds, lush nature, slow peaceful motion, warm nostalgia. (Note: "Ghibli" naam likhne se kuch tools style block kar sakte hain — "whimsical hand-painted anime" likhna safe hai.)
**Template:**
```
Whimsical hand-painted anime style, lush green countryside, [character] walking through [place], fluffy clouds drifting, warm sunlight through trees, detailed painted background, gentle slow camera movement, nostalgic peaceful mood
```
**Negative prompt:** `CGI, 3D render, dark, cyberpunk, fast cuts`

## 5. Anime — Cyberpunk

**Look:** Neon city, rain, dark mood, futuristic tech — Akira / Cyberpunk Edgerunners vibe.
**Template:**
```
Cyberpunk anime style, neon-lit rainy city street at night, [character] in [futuristic outfit], glowing holographic signs, reflections on wet pavement, dramatic rim lighting, cinematic wide shot, moody atmosphere, detailed background
```
**Negative prompt:** `bright daylight, pastel, cartoon, low detail`

## 6. Cartoon / Toon — 2D Classic

**Look:** Classic 2D cartoon — bold outlines, flat colors, exaggerated expressions.
**Template:**
```
2D cartoon animation style, bold black outlines, bright flat colors, [character] with exaggerated funny expression, [action], squash and stretch motion, playful background, cel animation look
```
**Negative prompt:** `realistic, 3D, photographic, dark, muted colors`

## 7. 3D Cartoon — Pixar-style

**Look:** Big eyes, soft 3D render, expressive faces, warm lighting. ("Pixar" naam ki jagah "3D animated film style" likho — brand naam se block ho sakta hai.)
**Template:**
```
3D animated film style, cute character with big expressive eyes, soft studio lighting, [character] [action], detailed fur/fabric texture, warm color palette, shallow depth of field, high-quality 3D render, charming and heartwarming
```
**Negative prompt:** `2D, flat, realistic human, scary, dark`

## 8. Claymation / Stop-motion look

**Look:** Mitti ke puppets, haath se bana hua feel, thora jerky motion (jo is style ki pehchan hai).
**Template:**
```
Claymation stop-motion style, handmade clay character, visible fingerprints texture, [character] [action], miniature handcrafted set, warm practical lighting, slight frame-by-frame motion, charming handmade feel
```
**Negative prompt:** `smooth CGI, realistic, 2D anime, glossy`
**Tip:** Stop-motion ke liye frame rate kam rakho (12 fps jaisa) — smooth motion is style ko kharab karta hai.

## 9. Pixel Art

**Look:** Retro 8-bit / 16-bit game style.
**Template:**
```
Pixel art animation, 16-bit retro game style, [character/scene], limited color palette, chunky pixels, side-scrolling game background, chiptune mood, nostalgic arcade feel
```
**Negative prompt:** `smooth, realistic, 3D, high detail, photographic`

## 10. Watercolor

**Look:** Painted, soft edges, colors behte hue.
**Template:**
```
Watercolor animation style, soft bleeding colors, hand-painted texture, [subject] [action], paper grain visible, dreamy pastel palette, gentle flowing motion, artistic and poetic
```
**Negative prompt:** `sharp lines, CGI, realistic, neon, dark`

## 11. Oil Painting / Classical Art

**Look:** Van Gogh / classical painting jaisa — visible brushstrokes, rich colors.
**Template:**
```
Oil painting animation style, thick visible brushstrokes, [subject] in the style of classical impressionist painting, swirling sky, rich textured colors, dramatic lighting, painterly motion
```
**Negative prompt:** `photographic, flat, cartoon, modern, neon`

## 12. Paper Cutout / Collage

**Look:** Kaagaz ke tukron se bana hua, layered, playful.
**Template:**
```
Paper cutout collage animation style, layered colored paper shapes, [subject], visible paper texture and shadows between layers, playful handmade motion, bright craft-paper colors
```
**Negative prompt:** `3D render, realistic, smooth gradients, photographic`

## 13. Motion Graphics

**Look:** Clean shapes, text aur icons animate hote hue — finance/tech explainers ke liye.
**Template:**
```
Clean motion graphics style, smooth animated shapes and icons, [topic/data] visualized with animated charts and bold typography, modern flat design, brand colors [colors], professional explainer video look, smooth easing transitions
```
**Negative prompt:** `realistic footage, messy, cluttered, dark`
**Note:** Motion graphics aksar AI video se behtar **CapCut / After Effects / DaVinci Resolve** mein bante hain (file 07). AI se background ya elements banao, text/animation editor mein karo.

## 14. Whiteboard Animation

**Look:** Haath se draw hota hua whiteboard — explainer videos ke liye classic.
**Template:**
```
Whiteboard animation style, hand drawing [subject] with black marker on white background, sketch lines appearing in real time, simple clean illustrations, educational explainer feel
```
**Negative prompt:** `colors, realistic, 3D, dark background`
**Note:** Whiteboard ke liye dedicated tools (VideoScribe, Doodly) bhi hain — AI video se bhi possible hai lekin haath-drawn feel ke liye dedicated tool behtar ho sakta hai.

## 15. Horror / Dark Cinematic

**Look:** Dark, fog, flickering light, tension.
**Template:**
```
Dark horror cinematic style, foggy abandoned [location], flickering dim light, [creepy subject], slow creeping camera movement, desaturated cold colors, film grain, unsettling atmosphere, shadows moving
```
**Negative prompt:** `bright, colorful, cheerful, cartoon, clean`

## 16. Sci-fi / Space

**Look:** Futuristic, space, holograms, sleek tech.
**Template:**
```
Sci-fi cinematic style, futuristic [spaceship/city/character], glowing holographic interfaces, deep space background with stars, sleek metallic surfaces, dramatic blue and orange lighting, epic wide shot
```
**Negative prompt:** `medieval, cartoon, earthy, low tech`

---

## Style consistency ke 3 golden rules

1. **Ek style, ek project:** Ek video mein style mat badlo — audience confuse hoti hai. Agar badalna hai to scene change ke saath badlo.
2. **Style words har prompt mein repeat karo:** Har clip ke prompt mein wohi style phrase likho ("Shonen anime style, bold outlines..."). Ek clip mein bhool gaye to wo clip alag lagegi.
3. **Image-to-video use karo:** Pehle ek reference image banao (Muse se ya kisi image tool se), phir usi image se har clip generate karo. Character ka chehra, kapre aur colors consistent rehte hain. (File 03 mein full method.)
