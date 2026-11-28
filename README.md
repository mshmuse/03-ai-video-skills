# AI Video Skills Library — Muse ke andar

User ne kaha (17 Nov 2026): AI se video banane wale **saare** skills Muse ke andar install karo — har type ki generation, fonts, text, styles, animation, effects, anime (all types), animated (all types), toons (all types), perfect sound attach, perfect voice lip-sync, music, situation se match karte backgrounds, aur mazeed premium/unique detailing skills.

Ye folder us library ka ghar hai. Muse yahan se parh kar user ko Roman Urdu mein AI video banana sikha sakti hai.

**Zaroori usool:** Ye library sirf taleem (education) ke liye hai. Koi bhi tool ya technique viral hone ya paisa kamane ki guarantee nahi deta. Muse kabhi user ko paid plan khareedne ya account banane ke liye nahi kahegi jab tak user khud na poochhe — free options pehle bataye jayenge. Copyrighted gaane ya kisi aur ka content chori karke use karna is library mein nahi sikhaya jata.

## Sab se pehle: 3 badi sachaiyan (Nov 2026)

1. **Sora band ho gaya hai.** OpenAI ne Sora app 26 April 2026 ko band kar diya aur Sora API 24 September 2026 ko khatam kar diya. Jo purana tutorial Sora use karne ko kehta hai, wo out of date hai — us par workflow mat banao. (File 01 mein tafseel.)
2. **AI video abhi bhi chhote clips ka khel hai.** Top tools bhi ek baar mein 5–30 second ke clips banate hain. Lambi video in clips ko jor kar banti hai — is liye editing aur assembly (ffmpeg, CapCut) utni hi zaroori hai jitni generation.
3. **"Perfect" lip-sync aur "perfect" sound ke liye external tools chahiye.** Is machine par na GPU hai na heavy models chalte hain (file LIMITS.md). Muse khud ~10 second ke clips bana sakti hai (file 09), lekin kisi khaas gaane ya awaaz ko kisi video par attach/lip-sync nahi kar sakti.

## Files (index)

| File | Kya hai |
|---|---|
| `01-video-generation.md` | Text-to-video / image-to-video tools: Veo 3.1, Kling 4.0, Runway Gen-4.5, Pika 2.5, Hailuo, Luma, Seedance — prices, limits, kis kaam ke liye kaun sa behtar |
| `02-styles.md` | Har style family: realistic, anime (shonen, shojo, Ghibli-style, cyberpunk), cartoon/toon, claymation, pixel art, watercolor, motion graphics — har ek ka copyable prompt template |
| `03-animation-effects.md` | Animation techniques, camera moves, transitions, VFX, slow-mo, consistent character ke tareeqe |
| `04-text-fonts-captions.md` | Video fonts, kinetic typography, auto-captions (CapCut, Submagic, OpusClip), title cards, SRT/ASS + ffmpeg workflow |
| `05-lipsync-voice.md` | Lip-sync tools (Sync Labs, HeyGen, Hedra, D-ID, Wav2Lip), voice cloning + TTS (ElevenLabs), dubbing, aur "perfect lip-sync" ki haqeeqat |
| `06-music-sound-backgrounds.md` | AI music (Suno, Udio), sound effects, mood ke hisaab se background music table, mixing basics, copyright warnings |
| `07-workflows.md` | End-to-end pipelines: Faceless Shorts, long-form YouTube, anime/toon episode, editing (CapCut / DaVinci Resolve / Premiere) + export settings |
| `08-prompt-library.md` | 30+ copyable prompts — har style aur situation ke liye, negative-prompt tips ke saath |
| `09-muse-capabilities.md` | Muse khud kya kar sakti hai: native video clips, images, TTS, aur ffmpeg se asal assembly |
| `10-master-skills.md` | **Master Skills (khud develop kiye hue):** Master Prompt Formula, Clip-Consistency System, Faceless Shorts Workflow v2, Sound Layering Method, Quality Rubric |
| `11-premium-prompts.md` | **12 premium prompts** — Master Formula se rebuilt (3 anime, 3 toon, 3 faceless shorts, 3 cinematic ads), har ek mein slots + negative prompt + best tool |
| `LIMITS.md` | Imandaar limits: no GPU, no heavy local models, kya yahan nahi ho sakta |
| `tests/` | ffmpeg functional test — asal chala kar verify kiya hua (TEST-RESULTS.md mein commands + results) + Master Skills ka test plan (MASTER-TEST-PLAN.md) |

**Custom skill:** `~/workspace/custom-skills/ai-video-master/` — Muse ka apna skill (`SKILL.md` + `skill.yaml`), jo har AI video task par Master Skills ko default method banata hai.

## Master Skills (khud develop kiye hue — 17 Nov 2026)

User ne kaha: "khud se skills in se behtar develop karo — sab se best." Is ka jawab files 10–11 aur `ai-video-master` custom skill hain.

**Researched vs Original ka farq:**
- **Files 01–09 = researched** — web se jama ki gayi maloomat (tools, styles, prices, workflows). Ye batati hain ke duniya mein kya maujood hai.
- **Files 10–11 = original** — Muse ne khud develop kiye hue frameworks, library ki maloomat par bane hue. Ye batate hain ke kaam **kaise** karna hai:
  - **Master Prompt Formula** — 8 slots ka ordered architecture (STYLE → SUBJECT → ACTION → CAMERA → LIGHTING → MOOD → SOUND → QUALITY) + Prompt Amplifier (kamzor prompt ko rebuild karne ka tareeqa)
  - **Clip-Consistency System** — style-lock sheet, character-block template, image-first workflow, seed discipline, continuity checklist
  - **Faceless Shorts Workflow v2** — hook formula bank (5 types), retention structure + pattern-interrupt list, 10-point quality gate, 30-minute speed-run
  - **Sound Design Layering Method** — 3 layers (voice + music 20–25% + SFX accents) + ffmpeg mixing commands
  - **Quality Rubric** — 10-point scoring, pass 8/10, har failing point ka one-line fix
  - **12 premium prompts** — Formula se rebuilt, file 08 ke copy nahi

**Imandaar had:** Ye methods nayi capabilities nahi dete — limits wahi hain (LIMITS.md, file 09). "Better" ka matlab hai tez aur pakke tareeqe, behtar prompt craft, aur quality-checked output.

**Testing:** Master Skills test ho chuke hain 17 Nov 2026 ko — video 2/3 clean PASS + A2 partial (toon clip ke aakhri scene mein 3rd hand artifact, user ne pakda), ffmpeg mixing 5/5 PASS (`tests/MASTER-TEST-RESULTS.md`). Sound ka mood sun kar verify nahi hua (Muse playback sun nahi sakti).

## Muse kya kar sakti hai, kya nahi (mukhtasar)

**Kar sakti hai:**
- ~10 second ke AI video clips banana (ek message mein max 6), text ya image prompt se, synthesized sound ke saath
- Images banana/edit karna (ek request mein max 4) — thumbnails, character sheets, first frames
- Voice notes / TTS audio banana (spoken-audio skill se)
- ffmpeg se asal assembly: audio+video merge, text overlay, subtitles, trim, concat, frames nikalna — **ye sab is machine par test ho kar verify ho gaya hai** (`tests/TEST-RESULTS.md`)

**Nahi kar sakti:**
- Koi khaas gaana ya audio file video par attach karna (video tool audio input nahi leta)
- Lip-sync control karna (kisi awaaz ko kisi chehre par sync karna)
- 10 second se lamba ek clip banana, ya ek message mein 6 se zyada clips
- Heavy local video models chalana (Wan, HunyuanVideo, CogVideoX) — GPU nahi hai
- Copyrighted music dhoondhna ya attach karna

Tafseel file 09 aur LIMITS.md mein hai.

## Seekhne ka order (suggested)

1. **09-muse-capabilities** — pehle samjho Muse khud kya kar sakti hai (taake expectations theek hon)
2. **01-video-generation** — kaun sa tool kis kaam ke liye, free tier kahan se shuru karein
3. **02-styles + 08-prompt-library** — style chuno aur prompt likhna seekho
4. **07-workflows (a) Faceless Shorts** — pehli poori video banao (UR SOHAIB site se jura hua)
5. **04-text-fonts-captions** — captions aur text se video professional banao
6. **06-music-sound-backgrounds** — sound aur music layer
7. **05-lipsync-voice** — awaaz aur lip-sync (advanced)
8. **03-animation-effects** — motion aur VFX se polish
9. **LIMITS.md** — jab bhi koi cheez "kyun nahi ho rahi" lage, yahan dekho

## Prices ke baare mein

- Saari prices **US dollars, taqreeban (approximate), November 2026** ki hain — public web sources se li gayi hain. Ye prices tezi se badalti hain; koi bhi paisa kharch karne se pehle tool ki official pricing page par verify karo.
- Jahan sources mein ikhtilaaf tha, wahan file mein likh diya hai (unverified/conflicting).
- Koi bhi price Muse ne khud tool khareed kar verify nahi ki — koi account, sign-up ya payment is library ke liye nahi hua.

## Sources (research, 17 Nov 2026)

- Video generation: aitoolsrecap.com, etunescafe.com, vidrush.ai, finexiah.com, airushx.com, brainyaitips.com, genmedialab.com, thepricer.org, aialleyway.com, camclo3d.com, cloudzero.com, testedintelligence.com, picto.video, pixmind.io, pixlrun.com
- Sora shutdown: hypeart.ai, spheron.network, infkey.com, edgewisely.com (OpenAI deprecation notice ka hawala)
- Lip-sync: alphatechresources.com, nereo.io, drpoetry.com, aireiter.com, premiuminfo.org
- Music: kevinwelter.com, thesaninfo.com, layer3labs.io, creativeainews.com, stork.ai
- Voice: blurstudio.ai, lilachbullock.com, aimagic.fun, bytetony.com, aitoolversus.com
- Captions: opus.pro, clips.tontria.com, lumiclip.ai, aitotrendtool.com
- Muse capabilities: `~/docs/media.md` (is machine par parha gaya)

## Status

- Library banayi gayi: 17 Nov 2026 — 11 files + tests folder, sab disk par verified.
- Research sirf web search aur page text se — koi account nahi banaya, koi payment nahi hui, koi model download nahi hua.
- ffmpeg functional test **asal chala kar verify** hua: 5s video+audio merge, text overlay + subtitles, 2 clips ka concat — sab pass (`tests/TEST-RESULTS.md`).
- Sora discontinued hai (April/Sep 2026) — is library mein Sora ko "dead tool" ke tor par likha gaya hai, recommended tool ke tor par nahi.
- **Master Skills developed + tested: 17 Nov 2026** — files 10–11 + `ai-video-master` custom skill, sab disk par verified. Video tests 2/3 clean PASS + A2 partial (toon clip ke aakhri scene mein 3rd hand artifact, user ne pakda — end-frame check + hand-count discipline method mein add hua), ffmpeg mixing 5/5 PASS (`tests/MASTER-TEST-RESULTS.md`).
