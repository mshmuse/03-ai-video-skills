# 01 — Video Generation Tools (Text-to-Video / Image-to-Video)

> Saari prices US dollars, **taqreeban (approximate), November 2026** ki hain. Credit systems ki wajah se "ek clip ki keemat" duration, resolution aur audio par depend karti hai — table mein di gayi rakam planning guide hai, contract nahi. Paisa kharch karne se pehle official pricing page par verify karo.

## ⚠️ SORA BAND HO GAYA HAI — pehle ye parho

**OpenAI Sora (Sora 2 / Sora 2 Pro) ab nahi hai:**
- Sora app aur website **26 April 2026** ko band hui
- Sora 2 API **24 September 2026** ko khatam hui (ab har API call 410 Gone error deti hai)
- OpenAI ne developers ko 24 March 2026 ko deprecation notice diya tha; koi replacement model announce nahi hua

Is ka matlab: jo bhi purana tutorial, YouTube video ya "best AI video tools" list Sora recommend karti hai, wo **out of date** hai. Koi bhi website jo aaj bhi "Sora generation" bech rahi hai, wo asal Sora nahi chala rahi. Apna workflow Sora par mat banao — neeche wale live tools mein se chuno.

(Sora ki aakhri API rates record ke liye: sora-2 $0.10/sec 720p; sora-2-pro $0.30–$0.70/sec — ab ye sirf tareekh hai, koi live option nahi.)

## Ek nazar mein comparison

| Tool | Current model (Nov 2026) | Free tier | Paid shuru | Max clip | Max res | Native audio? |
|---|---|---|---|---|---|---|
| **Google Veo** (Flow/Gemini) | Veo 3.1 | 50 Flow credits/roz | ~$4.99/mo (AI Plus) | 8 sec (extendable) | 1080p (4K Ultra) | **Haan** — dialogue, ambient, SFX ek saath |
| **Kling** | Kling 4.0 | 66 credits (neeche note) | ~$8.80/mo Standard | **30 sec** (extend 2 min) | **4K native** | **Haan** — stereo audio + lip-sync |
| **Runway** | Gen-4.5 | 125 credits, ek dafa | ~$15/mo ($12 annual) | 10 sec | 720p native (4K upscale) | Nahi (silent; music/voice alag se) |
| **Pika** | Pika 2.5 | 80 credits/mo, 480p | ~$10/mo ($8 annual) | 10 sec (Pikaframes 25 sec) | 1080p | Juzwi (auto SFX 480p par) |
| **Hailuo** (MiniMax) | H3 / Hailuo 2.3 | Daily free credits | ~$14.99/mo | 15 sec (H3) | 1080p / 2K | Nahi |
| **Luma** | Ray3.2 | Haan, watermarked 480p | ~$9.99/mo Lite | 5 sec (extendable; 10–16 sec bhi report hue) | 1080p | Ray3.x mein native audio add hua |
| **Seedance** (ByteDance) | Seedance 2.5 | Daily credits (Dreamina) | ~69 RMB/mo (Dreamina) | 4–30 sec | 4K | Haan |

**Retry ka kharcha mat bhoolo:** Practitioner reports ke mutabiq ek usable clip ke liye aam tor par **3–6 attempts** lagte hain (character drift, ghalat motion, artifacts). Har failed attempt bhi credits khata hai. Budget banate waqt sticker price ko **3.5x** se multiply karke socho.

---

## Google Veo 3.1 — sab se realistic, audio ke saath

- **Kya hai:** Google ka flagship video model, **Google Flow** (AI filmmaking studio) aur Gemini app ke andar milta hai. Teen tiers: Lite, Fast, Standard (Flow mein "Quality").
- **Best at:** Realistic cinematic clips jahan **dialogue + ambient sound + effects ek hi generation mein** chahiye. Shorts ke liye sab se strong free-to-start option.
- **Limits:** Clip sirf **4, 6 ya 8 second** — is se lamba nahi (extend kar sakte ho). Quality model sirf paid plans par.
- **Free tier:** Har Google account ko **50 Flow credits roz** — Lite clips (10 credits) ya Fast clips (20 credits) ke liye kaafi. Quality clip (100 credits) free tier se nahi banta.
- **Paid (taqreeban):**
  - Google AI Plus ~$4.99/mo — 200 credits/mo (~20 Lite / 10 Fast / 2 Quality clips)
  - Google AI Pro ~$19.99/mo — 1,000 credits/mo (~10 Quality clips)
  - Google AI Ultra ~$99.99/mo — 10,000 credits; top Ultra ~$199.99/mo — 25,000 credits
  - Quality clip Pro plan par ~$2 ka parta hai; Lite ~$0.20, Fast ~$0.40
- **API (developers):** Lite ~$0.05/sec (720p, audio ke saath), Fast ~$0.10/sec (1080p), Standard ~$0.40/sec (1080p), 4K ~$0.60/sec.
- **Note (unverified, ek source se):** Veo 3.1 Fast aur Quality 5 December 2026 ko Flow se retire hone ki khabar hai — Flow use karte ho to is date ke aas paas check kar lo.
- **Shorts ya long-form?** Shorts ke liye behtareen (8 sec clips + native audio). Long-form ke liye clips jorne parte hain — mehnga par sakta hai.

## Kling 4.0 — sab se lambi clips, 4K, lip-sync ke saath

- **Kya hai:** Kuaishou (Kwai app wali company) ka model. Nov 2026 ka flagship **Kling 4.0** hai; **Kling 3.0 Omni** bhi live hai (15 sec, lip-sync).
- **Best at:** Sab se lambi single clips (**3–30 second**), extension se **2 minute tak**; realistic motion aur physics; native audio + **built-in lip-sync** (bolta hua character).
- **Specs:** 720p/1080p/4K native, 10-bit HDR (1080p/4K), 24 fps, aspect ratios 16:9, 9:16, 1:1, 21:9. Text-to-video, image-to-video, start+end frame, multi-shot (6 shots tak ek request mein).
- **Free tier:** Basic account ko **66 credits** — sources mein ikhtilaaf hai ke ye **roz** milte hain ya **mahine** mein (66/month, 31 din valid — ye version zyada sources mein hai). Free output watermarked, 720p tak, personal use only.
- **Paid (taqreeban):**
  - Standard ~$8.80/mo (pehla mahina $6.99; annual ~$6.60/mo) — 660 credits, 4K, commercial use, no watermark
  - Pro ~$32.56/mo — 3,000 credits
  - Premier ~$181.99/mo — 18,000 credits
  - 5 sec 1080p audio ke saath ~75 credits (~$1 Standard plan par)
- **Shorts ya long-form?** Dono. 30 sec clips + extension ki wajah se long-form ke liye bhi sab se practical. Shorts ke liye 9:16 + native audio ka combo strong hai.

## Runway Gen-4.5 — filmmaker ka toolkit, control sab se zyada

- **Kya hai:** Runway ka flagship model + full editor: camera controls, motion brush, inpainting, Aleph (video editing model), aur teesre-party models (Kling bhi Runway ke andar milta hai).
- **Best at:** Creative control — camera moves, kisi cheez ko paint karke hilana (motion brush), style-consistent shots. Editors ke liye sab se complete toolkit.
- **Limits:** **Silent output** — native audio nahi (music/voice alag paid feature). Max clip **10 sec**, native **720p** (4K sirf upscale hai, native nahi).
- **Free tier:** **125 credits ek dafa** (kabhi refresh nahi hote), watermarked. **Gen-4.5 free plan par bilkul nahi milta** — sirf purane models.
- **Paid (taqreeban):**
  - Standard ~$15/mo ($12 annual) — 625 credits/mo = ~52 sec Gen-4.5
  - Pro ~$35/mo ($28 annual) — 2,250 credits = ~187 sec
  - Max ~$95/mo ($76 annual) — 9,500 credits = ~791 sec, credits 1 mahina roll over
  - Gen-4.5 = 12 credits/sec; Gen-4 Turbo = 5 credits/sec (sasta, testing ke liye)
- **Note:** Purana **Unlimited plan 1 June 2026 ko band** ho gaya; legacy users 30 Nov 2026 ko Max par move ho jate hain. Jo guide abhi bhi Unlimited dikhaye, wo stale hai.
- **Shorts ya long-form?** Shorts ke liye acha (control + quick iteration). Long-form ke liye mehnga — 10 sec cap aur silent output ki wajah se assembly zyada karni parti hai.

## Pika 2.5 — fun effects aur social clips

- **Kya hai:** Pika Labs ka model. **Pikaffects** (squash, melt, explode, inflate — ek click mein meme effects), **Pikaframes** (keyframes se image-to-video), **Pikaformance** (lip-sync add-on).
- **Best at:** Social/meme content, playful effects, toon-style clips. Beginners ke liye sab se friendly.
- **Limits:** Audio sirf juzwi (auto SFX 480p par); baaki silent + Pikaformance lip-sync.
- **Free tier:** Basic 80 credits/mo, **480p only**, watermark.
- **Paid (taqreeban):** Standard ~$10/mo ($8 annual) — 700 credits; Pro ~$35/mo ($28 annual) — 2,300 credits; Fancy ~$95/mo ($76 annual) — 6,000 credits. 5 sec clip: 12 credits (480p), 20 (720p), 40 (1080p).
- **Clip length:** 5–10 sec; Pikaframes se **25 sec tak** keyframed clips.
- **Shorts ya long-form?** Shorts/memes ke liye best. Long-form ke liye nahi.

## Hailuo / MiniMax (H3, Hailuo 2.3) — budget realism, physics

- **Kya hai:** MiniMax ka Hailuo. Strong prompt adherence, natural camera movement, **physics** (paani behna, kapra hilna, baal hawa mein) aur micro-expressions mein strong.
- **Best at:** Realistic clips saste mein; character/portrait animation; stylized motion.
- **Limits:** **No native audio** — dialogue/SFX ke liye MiniMax Audio ya bahar se audio lagana parta hai.
- **Paid (taqreeban):** Standard ~$14.99/mo (1,000 credits); Pro ~$54.99/mo (4,500); Master ~$119.99/mo (10,500). Clips 15–80 credits (model + resolution ke hisaab se). Aksar discounts chalte hain.
- **Free tier:** Daily free credits (rakam sources mein mukhtalif).
- **Clip length:** 6–10 sec (Hailuo 2.3); H3 **5–15 sec**, 2K tak, first+last frame support.
- **Shorts ya long-form?** Shorts ke liye value pick. API per-second sab se sasta (~$0.015–0.045/sec).

## Luma Dream Machine (Ray3.2) — tez, filmic, keyframe control

- **Kya hai:** Luma Labs ka Dream Machine, Ray3.2 model. Storyboard mode, image-to-video, frame-level keyframe control, HDR export (higher plans).
- **Best at:** Tez concepting, storyboards, filmic short clips. Interface sab se clean.
- **Limits:** Har generation **5 sec** tak (last frame se extend karke jora jata hai); kuch sources 10/12/16 sec bhi batate hain — **unverified**. Free plan 480p + watermark.
- **Paid (taqreeban, sources mein thora ikhtilaaf):** Lite ~$9.99/mo (3,200 credits, non-commercial, watermarked); Plus ~$29.99/mo (10,000 credits, commercial, HDR); Unlimited ~$94.99/mo (relaxed-mode unlimited). Kuch sources Pro $90/mo aur Ultra $300/mo bhi batate hain — ye agent tools wale tiers lagte hain.
- **Shorts ya long-form?** Shorts/concepts ke liye. 5 sec cap ki wajah se lambi video ke liye extensions ka kaam zyada hai.

## Seedance 2.5 (ByteDance) — naya challenger

- **Kya hai:** ByteDance ka model, Dreamina platform par. Artificial Analysis leaderboard par top-rated (Seedance 2.0 Elo ~1225). June 2026 mein announce hua.
- **Specs (kam verify hue):** 4–30 sec clips, 4K tak, native audio. Dreamina ~69 RMB/mo.
- **Verdict:** Promising lekin **kam verified** — English sources mein tafseel kam hai. Try karne se pehle current reviews check karo.

## Open-source local models (GPU chahiye — is machine par NAHI chalte)

- **Wan 2.2 / Wan 3.0** (Alibaba) — text/image-to-video, lambi clips; free lekin **GPU zaroori** (H100 rental ~$0.50–0.60 per 5 sec 720p clip).
- **HunyuanVideo 1.5** (Tencent) — halki GPU par bhi chal sakta hai (relatively), phir bhi GPU chahiye.
- **CogVideoX** (Zhipu) — open weights, GPU chahiye.
- In sab ke liye **LIMITS.md** parho — is machine par ye realistic nahi hain.

## Kaun sa tool kis kaam ke liye? (verdict, Nov 2026)

| Kaam | Pehli pasand | Kyun |
|---|---|---|
| **Faceless Shorts** (rozana clips) | Kling 4.0 ya Veo 3.1 | Native audio + lambi clips (Kling 30s); Veo ka free daily credit |
| **Cinematic realistic** | Veo 3.1 Quality | Sab se realistic + ek pass mein dialogue/sound |
| **Bolte hue characters** | Kling 4.0 (native lip-sync) ya Hedra (file 05) | Lip-sync built-in |
| **Anime / toon** | Kling ya Pika 2.5 | Style adherence achi; Pika effects ke liye |
| **Memes / fun effects** | Pika 2.5 | Pikaffects one-click |
| **Budget / sasta** | Hailuo ya Veo Lite | Sab se kam per-second cost |
| **Pro editing + control** | Runway Gen-4.5 | Camera control, motion brush, Aleph |
| **Long-form (10+ min)** | Kling 4.0 (extension) | 30s clips + 2 min extension; baaki sab ko bahut zyada clips chahiye |
| **Free se shuru karna** | Veo Flow (50 credits roz) + Kling free | Dono ke daily/monthly free credits; watermark yaad rakho |

## Image-to-video vs text-to-video

- **Text-to-video (T2V):** Sirf prompt likho. Tez, lekin character/look har baar badal sakta hai.
- **Image-to-video (I2V):** Pehle image banao (Muse se ya Midjourney se), phir usay hilao. **Consistent character ke liye I2V behtar hai** — pehle character ka look lock karo, phir usi image se har clip banao. (Tafseel file 03 mein.)
- **Start + End frame:** Kling aur Hailuo mein pehli aur aakhri frame dono de sakte ho — motion ka start aur end control mein rehta hai.
