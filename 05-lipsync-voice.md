# 05 — Lip-Sync & Voice (Bolte Hue Chehre, Awaaz, Dubbing)

> "Perfect lip-sync" ka matlab samjho: munh ki movement awaaz ke **har syllable** se match kare, chehre ke expressions natural lagein, aur koi robotic feel na ho. Ye aaj ke tools se **short clips mein achha** hota hai, lambi videos mein abhi bhi mushkil hai. Is file mein haqeeqat + tareeqa dono hain.

## 1. Lip-sync tools (Nov 2026, prices taqreeban)

| Tool | Kya karta hai | Free tier | Paid shuru | Best for |
|---|---|---|---|---|
| **Sync Labs** (sync.so) | Video + audio → lip-synced video (API + Studio) | 3 generations/mo | Hobbyist ~$5/mo + ~$0.025–0.05/sec | Developers, volume work, sab se accurate |
| **HeyGen** | Avatars + Video Translate (175+ languages) + Lip Sync API | 3 videos/mo (1 min tak), watermarked | Creator ~$29/mo ($24 annual) | Marketing avatars, dubbing poori video ka |
| **Hedra** (Character-3) | Ek photo + audio → bolta hua character (10 min tak ek generation) | 100 credits | Basic ~$15/mo (1,500 credits) | Portrait/character animation, toon characters |
| **D-ID** | Talking photo (image + audio → video) | Limited | Lite ~$4.70/mo (personal); Pro ~$16/mo annual | Sasti talking-head videos |
| **Magic Hour** | Lip-sync + face swap + talking photos, ek workspace | 3 daily syncs, no signup | ~$10–12/mo (annual) | All-round creators |
| **Kling 4.0 / 3.0 Omni** | Native lip-sync video generation mein built-in | Free credits (file 01) | File 01 dekho | AI-generated bolte hue characters |
| **Pika** (Pikaformance) | Pika 2.5 ka lip-sync add-on | Free credits | File 01 dekho | Pika clips mein lip-sync |
| **Wav2Lip** | Open-source lip-sync model | Free (code) | Free (apna GPU chahiye) | Research/personal use ONLY (commercial nahi) |
| **MuseTalk 1.5** | Open-source, Tencent ka model | Free (code) | Free (apna GPU chahiye) | Commercial use allowed (MIT license) |

### Detail: Sync Labs (sab se accurate API)
- Models: lipsync-1.9 (~$0.025/sec), lipsync-2 (~$0.04–0.05/sec), lipsync-2-pro (~$0.067–0.083/sec), sync-3 4K (~$0.107–0.133/sec).
- Ek finished minute ka kharcha: ~$1.50 (basic) se ~$8 (4K pro) tak.
- Plans: Hobbyist $5/mo (1-min cap), Creator $19/mo (5-min cap, no watermark), Growth $49/mo (10-min), Scale $249/mo (30-min).
- sync-3 side angles aur munh ke saamne haath (occlusions) bhi handle karta hai — purane models nahi karte the.
- Wav2Lip banane wali team ka product hai.

### Detail: HeyGen
- **Video Translate:** Video upload karo, 175+ languages mein dub ho jati hai, munh nayi zabaan se sync hota hai. Script proofread karne ka step bhi hai.
- **Lip Sync API:** Speed mode ~$0.84/min (front-facing, ek speaker); Precision ~$1.74/min (side profiles, speaker switches, occlusions).
- Plans: Free 3 videos/mo; Creator $29/mo (600 credits, 1080p); Pro $49/mo (4K); Business $149/mo.
- Audio-only dubbing 2 credits/min; lip-sync ke saath translation 5 credits/min.

### Detail: Hedra Character-3
- Ek portrait + ek recording = bolta hua character, blinks aur head tilts ke saath. **10 minute tak ek generation** — is category mein sab se lamba.
- API: ~$0.025/sec (540p), $0.05/sec (720p), $0.0625/sec (1080p).
- Plans: Basic $15/mo (1,500 credits), Creator $30/mo (5,400), Professional $75/mo (14,400). Credits roll over nahi hote.
- Animated/toon characters ke liye khaas acha hai.

### Detail: Wav2Lip vs MuseTalk (open-source, GPU chahiye)
- **Wav2Lip:** 2020 ka famous research model. Free hai lekin README mein **personal/research/non-commercial only** likha hai — commercial videos ke liye use nahi kar sakte. GPU chahiye.
- **MuseTalk 1.5:** Tencent Music ka model. **MIT license — commercial use allowed**, no minute cap, no watermark. GPU chahiye (Tesla V100 par 30 fps report hua).
- **Is machine par dono nahi chalte** (GPU nahi hai — LIMITS.md). GPU rent karni hogi (cloud) ya hosted API use karni hogi.

## 2. "Perfect lip-sync" ke liye kya chahiye (checklist)

Lip-sync ki quality **input** par depend karti hai — ganda input = ganda output, chahe tool kitna bhi acha ho:

1. **Saaf audio:** Background noise nahi, echo nahi, awaaz saaf. Mic ke kareeb record karo ya TTS use karo.
2. **Front-facing video:** Chehra seedha camera ki taraf. Side profile par accuracy girti hai (sirf Precision/sync-3 models handle karte hain).
3. **Ek speaker, ek chehra:** Ek waqt mein ek hi bolne wala. Do log ek saath bole to sync kharab hota hai.
4. **Munh dikhna chahiye:** Haath, mic ya mask munh ke saamne na ho. (sync-3 aur Precision is mein behtar hain.)
5. **Chhote clips:** 5–30 sec ke clips best hain. Lambi video ko **tukron mein** sync karo, phir joro.
6. **Achi lighting:** Andheri video mein face detection kharab hota hai.
7. **Audio-video pehle se roughly sync hon:** Agar audio 2 sec late hai to tool ko pehle align karo (editor mein), phir lip-sync karo.

**Haqeeqat check:** Aaj ka best lip-sync bhi **paas se dekhne par** kabhi kabhi pakra jata hai — halka delay, ya 'b/p/m' sounds par munh thora off. Shorts (chhota screen, tez pace) mein ye nazar nahi aata; lambi close-up videos mein aa sakta hai. "Perfect" ka daawa karne wali koi bhi service overpromise kar rahi hai.

## 3. Voice cloning + TTS (Text-to-Speech)

### ElevenLabs (industry standard, Nov 2026 prices taqreeban)

| Plan | Price/mo | Credits/mo | ~Speech | Khaas baat |
|---|---|---|---|---|
| Free | $0 | 10,000 | ~10 min | **No commercial license**, no cloning |
| Starter | ~$6 ($5 annual) | 30,000 | ~30 min | Commercial license, **Instant Voice Cloning**, Dubbing Studio |
| Creator | ~$22 | 121,000 | ~121 min | **Professional Voice Cloning** |
| Pro | ~$99 | 600,000 | ~600 min | 44.1kHz/192kbps API audio |
| Scale | ~$299 | 1,800,000 | ~1,800 min | 3 seats, team |
| Business | ~$990 | 6,000,000 | — | 10 seats, low-latency API |

- **Credit math:** ~1 credit = 1 character text; ~1,000 credits ≈ 1 minute speech. 10-min YouTube script (~1,200–1,500 words) ≈ 8,000–10,000 credits.
- **Instant Voice Cloning:** 10 sec minimum sample (1–2 min clean audio recommended). Starter se shuru.
- **Professional Voice Cloning:** 30+ min studio-quality recordings + identity verification. Creator plan se shuru. Broadcast-grade accuracy.
- **Eleven v4** (28 Sep 2026) flagship TTS model — expressive voices. Flash v2.5 API par ~50% sasta hai.
- **Credits roll over nahi hote** — mahine ke end par khatam.
- **Consent rule:** Kisi aur ki awaaz clone karne ke liye us ki ijazat chahiye — ElevenLabs isay enforce karta hai. Apni awaaz clone karo, kisi celebrity ki nahi.

### PlayHT
- TTS + voice cloning ka doosra bara naam. Pricing is research mein verify nahi hui — official page par check karo (taqreeban $30/mo range mein rehti hai, **unverified**).
- Conversational AI aur realistic voices ke liye jaana jata hai.

### Free / sasta TTS options
- **Muse khud:** TTS/voice notes bana sakti hai (file 09) — chhote scripts ke liye kaafi.
- **Google Cloud TTS / Microsoft Azure TTS:** Free tiers hain (monthly character limits ke saath).
- **Coqui TTS / Piper:** Open-source, local chalte hain (halke models CPU par bhi chal sakte hain — lekin is machine ki RAM kam hai, test karke dekho).
- **CapCut TTS:** Editor ke andar free text-to-speech (basic voices).

## 4. Dubbing (ek zabaan se doosri)

- **HeyGen Video Translate:** Sab se aasan — video do, dubbed + lip-synced video lo (175+ languages).
- **ElevenLabs Dubbing Studio:** Audio dubbing, voice clone ke saath (tumhari awaaz, doosri zabaan).
- **Manual tareeqa:** Script translate karo (Muse kar sakti hai) → TTS se nayi zabaan mein audio banao → Sync Labs/HeyGen se lip-sync karo.
- **Roman Urdu → Urdu script ya English:** Faceless Shorts ke liye ye combo kaam karta hai — ek video, teen audiences.

## 5. Voice + lip-sync workflow (step by step)

```
1. Script likho (Muse se ya khud)
2. Audio banao — apni awaaz record karo, ya ElevenLabs TTS, ya Muse TTS
3. Audio saaf karo — noise remove (CapCut / Audacity free)
4. Character video banao — Hedra (photo+audio) ya Kling (native lip-sync)
   YA: pehle video banao, phir Sync Labs se audio sync karo
5. Check karo — munh aur awaaz ka match dekho (0.1 sec delay bhi fix karo)
6. Music/SFX add karo (file 06) — awaaz ke neeche music halka rakho (ducking)
7. Captions lagao (file 04) — Shorts mein captions zaroori hain
8. Export karo (file 07 ke settings)
```
