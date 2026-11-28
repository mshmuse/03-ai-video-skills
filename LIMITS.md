# LIMITS.md — Imandaar Limits (Kya Yahan Nahi Ho Sakta)

> Ye file jaan boojh kar pehle parhne ke liye hai jab bhi koi cheez "kyun nahi ho rahi" lage. Limits chhupane se waqt zaya hota hai — saaf likhna behtar hai.

## 1. Hardware limits (is machine ki haqeeqat)

- **GPU: NAHI HAI.** Is machine par koi graphics card nahi hai — sirf **4 shared CPUs** hain.
- **RAM: ~1 GB free** (total ~8 GB, zyada tar use mein). Heavy kaam ke liye jagah nahi hai.
- **Is ka matlab:** Jo bhi AI model GPU maangta hai, wo yahan nahi chalega — chahe wo free/open-source hi kyun na ho.

## 2. Heavy local video models — YAHAN NAHI CHALTE

Ye models download karke local chalane ka khayal aaye to **mat karo** — is machine par realistic nahi hain:

| Model | Kya hai | Kyun nahi chalta yahan |
|---|---|---|
| **Wan 2.2 / 3.0** (Alibaba) | Open text/image-to-video | GPU chahiye (H100 jaisa); multi-GB weights; CPU par ek clip mein ghante lagenge |
| **HunyuanVideo 1.5** (Tencent) | Open video model | GPU chahiye (halki GPU par bhi, phir bhi GPU) |
| **CogVideoX** (Zhipu) | Open video model | GPU chahiye; weights kai GB |
| **Wav2Lip** (local inference) | Open-source lip-sync | GPU chahiye; CPU par bahut slow |
| **MuseTalk 1.5** (local) | Open-source lip-sync | GPU chahiye |
| **ACE-Step 1.5** (local music) | Open-source music | GPU chahiye |
| **Stable Diffusion video models** | Open image-to-video | GPU chahiye |

**Rule: Multi-GB model weights download mat karo.** Na jagah hai, na GPU hai, na waqt. Agar in models ka kaam hai to:
- **Cloud GPU rent karo** (RunPod, Vast.ai, Replicate, fal.ai — pay-per-use, H100 ~$1–7/ghanta taqreeban, verify karo), ya
- **Hosted API use karo** (Kling, Veo, Runway — file 01), jo browser mein chalte hain.

## 3. Lip-sync — arbitrary voice + arbitrary video

- Kisi bhi awaaz ko kisi bhi video par lip-sync karna **is machine par nahi ho sakta** (GPU nahi hai, aur Muse ke paas lip-sync tool nahi hai).
- Hal: **Sync Labs, HeyGen, Hedra** jaisi hosted services (file 05) — browser/API se kaam hota hai, local GPU nahi chahiye.
- "Perfect" lip-sync ka daawa koi bhi tool poora nahi karta — file 05 mein checklist parho.

## 4. Copyrighted music — fetch ya attach nahi ho sakta

- Muse koi copyrighted gaana dhoondh, download ya attach nahi kar sakti.
- Kisi famous gaane ko video mein lagana copyright strike la sakta hai — file 06 mein safe options hain (Suno, royalty-free libraries).

## 5. Muse ki apni limits (file 09 se mukhtasar)

- Video clips **~10 sec** tak, **max 6 per message**
- **Audio input nahi** — koi khaas gaana/awaaz attach nahi kar sakti
- **Lip-sync control nahi**
- Images **max 4 per request**
- Video **dekh** nahi sakti, audio **sun** nahi sakti (frames/transcript workaround hai)

## 6. Tools jo band ho gaye (dead tools)

- **Sora (OpenAI):** App 26 April 2026 ko band, API 24 September 2026 ko khatam. Koi bhi Sora workflow mat banao.
- **Udio downloads:** Oct 2025 se band — Udio se bana gaana video mein use nahi kar sakte.
- **Runway Unlimited plan:** 1 June 2026 ko band (Max ne replace kiya).
- **Veo 3 (original):** Gemini API se 30 June 2026 ko retire (Veo 3.1 current hai).

## 7. Prices aur availability — hamesha verify karo

- Is library ki saari prices **November 2026, taqreeban** hain. AI video tools apni prices aur plans **hafte mein** badal dete hain.
- Koi bhi paisa kharch karne se pehle official pricing page kholo aur verify karo.
- Jahan sources mein ikhtilaaf tha, file mein likh diya hai (Kling free credits daily vs monthly; Luma ke tiers; CapCut Pro ki price).

## 8. Kya phir bhi yahan se ho sakta hai? (positive list)

- ✅ Muse se 10-sec clips + images + TTS
- ✅ ffmpeg se poori assembly (merge, text, subtitles, concat, trim) — **tested aur verified**
- ✅ Scripts, prompts, storyboards, SRT files likhna
- ✅ Workflows plan karna aur step-by-step guide karna
- ✅ External tools (Kling, Veo, Suno, ElevenLabs) ke liye tayyari — user unhe browser mein chalata hai, Muse yahan se assist karti hai

Limits ka matlab ye nahi ke kuch nahi ho sakta — matlab ye hai ke **kaam ka sahi tareeqa** samajhna zaroori hai: generation bahar (hosted tools), assembly aur planning yahan (Muse + ffmpeg).
