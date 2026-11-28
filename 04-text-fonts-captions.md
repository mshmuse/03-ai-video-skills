# 04 — Text, Fonts & Captions

> **Golden rule:** Video ke andar text **AI se generate mat karwao** — AI video models text aksar gibberish banate hain. Text hamesha **editor (CapCut/DaVinci) ya ffmpeg** se lagao. Is file mein dono tareeqe hain.

## 1. Video fonts — kaun sa font kab?

| Font style | Kab use karein | Examples (free) | Feel |
|---|---|---|---|
| **Bold display** | Shorts hooks, titles, thumbnails | Montserrat Bold, Anton, Bebas Neue, Oswald | Strong, attention-grabbing |
| **Handwritten** | Personal vlogs, casual, kids | Caveat, Patrick Hand, Kalam | Friendly, human |
| **Serif (classic)** | Documentary, luxury, finance | Playfair Display, Merriweather, Lora | Trustworthy, premium |
| **Sans clean** | Explainers, tech, corporate | Inter, Roboto, Poppins | Modern, readable |
| **Kinetic / bold rounded** | Comedy, gaming, energetic | Bungee, Luckiest Guy, Fredoka | Fun, loud |
| **Monospace** | Tech, coding, hacker vibe | JetBrains Mono, Space Mono | Techy |
| **Urdu/Arabic script** | Urdu captions | Noto Nastaliq Urdu, Gulzar | (Roman Urdu captions ke liye Latin fonts hi kaafi hain) |

**Font rules:**
- Ek video mein **max 2 fonts** (ek titles ke liye, ek body/captions ke liye).
- Shorts mein font **bara** rakho — mobile par chhota text parha nahi jata.
- Text ke peeche **shadow ya outline** zaroor lagao (white text + black outline sab se readable).
- **Safe area:** Text screen ke kinaron se door rakho — TikTok/Shorts ke buttons text chhupa dete hain.

**Free font sources:** Google Fonts (fonts.google.com — sab free, commercial use OK), DaFont (license check karo — kuch sirf personal use ke liye hote hain).

## 2. Kinetic typography (hilta hua text)

- Text jo awaaz ke saath **word-by-word** appear hota hai — Shorts ka sab se popular style.
- **Kaise:** CapCut/Submagic mein auto-captions ke saath animated templates; ya DaVinci Resolve/Premiere mein manual keyframes.
- **Best practices:**
  - Ek waqt mein **2–4 words** dikhao (poora sentence nahi)
  - Important word ko **color ya size** se highlight karo (e.g., "FREE" peela)
  - Text awaaz se **sync** hona chahiye — 0.1 sec ka delay bhi bura lagta hai
  - Font size consistent rakho — bar bar size badalna unprofessional lagta hai

## 3. Auto-caption tools (Nov 2026, prices taqreeban)

| Tool | Best for | Free tier | Paid shuru | Notes |
|---|---|---|---|---|
| **CapCut** | Free captions + full editor | Haan — auto captions free | Pro ~$19.99/mo (ek source $23.99 bhi batata hai — verify karo) | Mobile/desktop/web; auto captions 1 click; animated presets |
| **Submagic** | Caption-first Shorts | "Try for free" (limits unpublished) | Starter ~$19/mo ($12 annual) — 45 credits = 15 videos (2 min tak) | 35+ animation templates, 50+ languages, AI B-roll, hook titles |
| **OpusClip** | Lambi video → captioned Shorts | 60 credits/mo, watermarked, no editing, clips 3 din tak exportable | Starter ~$15/mo (150 credits); Pro ~$29/mo ($14.50 annual) | Long video paste karo, clips + captions auto; virality score |
| **Captions (app)** | Mobile-first | 1 caption template free | Max ~$24.99/mo (iOS) | Phone par tez editing |
| **VEED / Kapwing** | Browser editing | Limited free | Paid plans (verify karo) | Browser mein, install nahi chahiye |

**CapCut auto captions ka tareeqa (free):**
1. Video CapCut mein kholo → Text tab → Auto captions → language chuno → Generate
2. Text edit karo (AI aksar naam/numbers ghalat likhta hai — **hamesha proofread karo**)
3. Style chuno (font, color, animation) → Export

**OpusClip ka tareeqa (long → shorts):**
1. YouTube link ya video file paste karo
2. AI khud best moments dhoondh kar Shorts banata hai, captions ke saath
3. Virality score dekh kar best clips chuno

## 4. Title cards aur lower thirds

- **Title card:** Video ke shuru mein 2–3 sec ka full-screen title (video ka naam + episode number). DaVinci/CapCut mein template banao, har video mein reuse karo.
- **Lower third:** Neeche left/right mein naam ya info (e.g., "UR SOHAIB — AI Creator"). 3–5 sec dikhao, phir hata do.
- **Hook text:** Shorts ke pehle 1 sec mein **bara text** — yehi decide karta hai ke viewer rukega ya scroll karega. Example: "Ye AI tool FREE hai!" — text + bolna dono.
- **Branding:** Har video mein wohi colors, wohi font, wohi logo position — brand pehchan banti hai.

## 5. Subtitles: SRT / ASS workflow + ffmpeg (is machine par tested)

### SRT file kya hai?
Simple text file — number, time, text:
```
1
00:00:00,500 --> 00:00:02,500
UR SOHAIB - AI Video Skills

2
00:00:02,500 --> 00:00:05,000
Ye test clip ffmpeg se bani hai
```

### Subtitles video mein burn karna (ffmpeg — tested ✅)
```bash
ffmpeg -i input.mp4 -vf "subtitles=captions.srt:force_style='FontName=DejaVu Sans,FontSize=20,PrimaryColour=&HFFFFFF&,OutlineColour=&H80000000&,BorderStyle=1'" -c:a copy output.mp4
```
Ye command is machine par **asal chala kar verify** hui hai (`tests/TEST-RESULTS.md` — Step 2).

### Text overlay lagana (ffmpeg — tested ✅)
```bash
ffmpeg -i input.mp4 -vf "drawtext=fontfile=/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf:text='UR SOHAIB':fontsize=64:fontcolor=white:borderw=2:bordercolor=black:x=(w-text_w)/2:y=60" -c:a copy output.mp4
```
- `x=(w-text_w)/2` = center; `y=60` = upar se 60px
- Font badalna ho to `fontfile=` ka path badlo (Google Fonts se download karke use kar sakte ho)

### ASS subtitles (advanced styling)
- ASS format mein per-word color, position, animation possible hai (karaoke-style captions).
- Aegisub (free software) se ASS file banao, phir ffmpeg se burn karo:
```bash
ffmpeg -i input.mp4 -vf "ass=styled.ass" -c:a copy output.mp4
```
- Word-by-word highlight ke liye ASS mein `\k` (karaoke) tags use hote hain.

### Subtitles ko soft (toggleable) rakhna
- Agar subtitles burn nahi karne (viewer on/off kar sake), to SRT ko MP4 mein stream ke tor par add karo:
```bash
ffmpeg -i input.mp4 -i captions.srt -c copy -c:s mov_text output_with_subs.mp4
```
- YouTube par upload karte waqt SRT file alag se bhi upload kar sakte ho (YouTube Studio → Subtitles).

## 6. Text ke aam ghaltiyan

| Ghalti | Hal |
|---|---|
| Text bahut chhota | Mobile par test karo — agar phone par parha na jaye to bara karo |
| Text kinaron par (buttons ke neeche) | Safe area: upar/neeche 15% khaali rakho |
| Ek screen par bahut text | Max 2 lines, 2–4 words per caption chunk |
| AI captions bina proofread ke | Naam, numbers, Roman Urdu words AI aksar ghalat likhta hai — hamesha check karo |
| Font har video mein badalna | Brand ke 2 fonts fix karo |
| Text aur background ka color same | Contrast check karo; outline/shadow lagao |
