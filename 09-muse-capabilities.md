# 09 — Muse Capabilities (Muse Khud Kya Kar Sakti Hai)

> Ye file `~/docs/media.md` (is machine par parha gaya) aur asal ffmpeg test par based hai. Muse ki apni capabilities aur external tools ki capabilities alag hain — dono ko mix mat karo.

## 1. Native video generation (Muse Video)

- **Kya:** Muse text ya image prompt se **~10 second** ke video clips bana sakti hai (Meta ka Muse Video model).
- **Length:** Har clip **~10 second** — ye controllable nahi hai. Lambi video chahiye to multiple clips bana kar jorne parte hain.
- **Limit per message:** Ek user message par **max 6 clips**. 6 se zyada chahiye to user ko batana ke ek baar mein sirf 6 ban sakte hain.
- **Input:** Text descriptions aur images (prompt ke tor par). **Ordered images + text** bhi support hai — sequence de sakte ho, aur pehli generations ko `snapshot_id` se reference karke visual context carry kar sakte ho.
- **Sound:** Clips ke saath **synthesized sound** aati hai. Text mein mood describe kar sakte ho ("upbeat electronic music", "quiet piano") — tool matching sound generate karta hai.
- **Audio input NAHI:** Video tool **audio input nahi leta**. "Is gaane par video banao" ya "ye audio attach karo" — ye request poori nahi ho sakti.
- **Lip-sync control NAHI:** Kisi awaaz ko kisi chehre par sync karne ka koi control nahi hai.
- **Output:** Fresh generation hoti hai — user ke storyboard ka frame-exact animation nahi hota.
- **Best use:** Short clips (10 sec), thumbnails ke liye first frames, concept tests, Shorts ke liye raw clips jin par baad mein voice/music ffmpeg ya editor se lagayi jaye.

## 2. Image generation (Muse Image)

- **Limit:** Ek chat request mein **max 4 images**.
- **Use:** Thumbnails, character reference images (file 03), first frames for image-to-video, title card backgrounds, style test images.
- **Real people:** Kisi asli shakhs ki tasveer ke liye us ki photo chahiye (stored profile photo ya user ki di hui). Public figure ke liye photo zaroori nahi. Result naya image hota hai, exact likeness nahi.
- **Note:** Deck ya artifact ke andar bani images is limit mein count nahi hoti.

## 3. Spoken audio / TTS (spoken-audio skill)

- Muse **text-to-speech** audio bana sakti hai: voice notes, narration, podcast-style audio (multiple voices).
- **Voice note limit:** Automatic voice-note path ~8 MB tak (lambi recordings ko split karna parta hai).
- **Transcription:** User ke bheje hue voice notes ya linked channels ki audio transcribe kar sakti hai.
- **Song identification NAHI:** "Ye kaun sa gaana hai?" — is ka koi tool path nahi hai. Gaane ke baare mein web research (artist, release date, streaming links) ho sakti hai.
- **Recorded music attach NAHI:** Muse koi recorded gaana retrieve ya attach nahi kar sakti.

## 4. ffmpeg — asal assembly work (IS MACHINE PAR TESTED ✅)

ffmpeg 8.1.2 is machine par installed hai (`/usr/bin/ffmpeg`, ffprobe bhi maujood). Neeche wale kaam **asal chala kar verify** hue hain — `tests/TEST-RESULTS.md` mein poori tafseel hai:

| Kaam | Status | Test |
|---|---|---|
| 5-sec test video + tone audio → merge (MP4) | ✅ Pass | `merged.mp4` — 5.000s, h264 1280x720 + AAC |
| Text overlay ("UR SOHAIB") + subtitles burn | ✅ Pass | `text_overlay.mp4` — 5.000s, verified |
| 2 clips concat (3s + 3s) | ✅ Pass | `concat.mp4` — 6.023s, verified |

### Muse ke liye useful ffmpeg commands (tested patterns)

```bash
# Audio + video merge
ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac -shortest output.mp4

# Text overlay (drawtext)
ffmpeg -i input.mp4 -vf "drawtext=fontfile=/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf:text='UR SOHAIB':fontsize=64:fontcolor=white:borderw=2:bordercolor=black:x=(w-text_w)/2:y=60" -c:a copy output.mp4

# Subtitles burn (SRT)
ffmpeg -i input.mp4 -vf "subtitles=captions.srt" -c:a copy output.mp4

# Clips concat (pehle list.txt banao: file 'clip1.mp4' ...)
ffmpeg -f concat -safe 0 -i list.txt -c copy final.mp4

# Trim (10 sec se 25 sec tak ka hissa)
ffmpeg -i input.mp4 -ss 00:00:10 -to 00:00:25 -c copy trimmed.mp4

# Frames nikalna (har 1 sec par ek frame, images ke tor par)
ffmpeg -i input.mp4 -vf fps=1 frame_%03d.png

# Thumbnail nikalna (5 sec wali frame)
ffmpeg -i input.mp4 -ss 00:00:05 -vframes 1 thumbnail.jpg

# Vertical 9:16 banana
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy vertical.mp4

# Video ka info dekhna (verify karne ke liye)
ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_type,codec_name,width,height input.mp4
```

**Fonts:** DejaVu Sans / DejaVu Sans Bold is machine par installed hain (`/usr/share/fonts/truetype/dejavu/`). Google Fonts se koi bhi free font download karke `fontfile=` mein us ka path de sakte ho.

## 5. Muse kya NAHI kar sakti (saaf list)

| Request | Kyun nahi |
|---|---|
| 10 sec se lamba ek clip | Model ki limit hai |
| Ek message mein 6 se zyada clips | Limit hai |
| Koi khaas gaana video par lagana | Video tool audio input nahi leta |
| Kisi awaaz ko chehre par lip-sync karna | Lip-sync control nahi hai |
| Video dekhna / audio sunna | Muse playback nahi dekh/sun sakti (frames nikal kar ya transcribe karke workaround hai) |
| Heavy local video models chalana | GPU nahi hai (LIMITS.md) |
| Copyrighted music dhoondhna/attach karna | Koi tool path nahi |
| Sora se video banana | Sora band ho gaya hai (file 01) |

## 6. Muse + external tools ka best combo

Muse akeli poori video nahi bana sakti — lekin **combo** powerful hai:

```
Muse karti hai:                    User / external tools karte hain:
- Script likhna                    - Kling/Veo se clips generate karna
- Prompts likhna (file 08)         - ElevenLabs se voice
- 10-sec clips generate karna      - Suno se music
- Thumbnails / reference images    - Sync Labs/Hedra se lip-sync
- ffmpeg assembly (merge, text,    - CapCut/DaVinci mein final edit
  subtitles, concat, trim)
- SRT subtitles likhna
- TTS voice notes
```

Yehi combo Faceless Shorts pipeline (file 07a) mein use hota hai.
