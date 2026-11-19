# FRAMES Guide

**HyperFrames — HeyGen ka free, open-source AI video editor**

Yeh short Hinglish guide **@baate.teri.meri** ke un logon ke liye hai jo Reel pe **FRAMES** comment karte hain. Isme likhe facts official HyperFrames / HeyGen pages se 17 November 2026 ko check kiye gaye hain. Plans aur limits change ho sakte hain — post karne se pehle official links zaroor dekho.

- Product: [hyperframes.heygen.com](https://hyperframes.heygen.com)
- AI video editor page: [hyperframes.heygen.com/tools/ai-video-editor](https://hyperframes.heygen.com/tools/ai-video-editor)
- Studio install: [hyperframes.heygen.com/studio-app](https://hyperframes.heygen.com/studio-app)
- Pricing: [hyperframes.studio/pricing](https://hyperframes.studio/pricing)
- Free agent: [hyperframes.heygen.com/guides/free-agents](https://hyperframes.heygen.com/guides/free-agents)
- GitHub (Apache 2.0): [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

---

## 1. HyperFrames kya hai?

HyperFrames HeyGen ka free, open-source AI video editor hai: aap plain words mein likhte ho kya badalna hai (jaise “cut the fumble, add a title”), ek AI agent woh edit ek real timeline pe banaata hai, aur aap usey haath se bhi theek kar sakte ho. Export aapke computer par hota hai — free, bina watermark.

---

## 2. Kya free hai, aur kya nahi?

### Free hai

- HyperFrames ka code, command line (CLI) aur browser editor **Apache 2.0** ke under free aur open source hain.
- **Apne computer par export:** free, kisi bhi length ka, **koi watermark nahi** — Free plan aur Pro, dono pe.
- CLI aur browser editor ke liye **account ki zaroorat nahi**.
- **Studio app** free hai, ek **free HeyGen account** se sign in karke.
- Free plan mein included: **AI voiceovers, captions, music aur sound effects**; **3 AI video clips** ek mahine mein (HeyGen ke video model se); **5 cloud exports** ek mahine mein; shuruat mein **5,000 credits**.
- Studio app ka built-in **HyperFrames agent** Free plan mein included hai (yeh aapke HyperFrames credits use karta hai).
- **OpenCode** free agent hai: **sign-in nahi**, free models chalata hai, aur Studio app ise aapke liye install karti hai.

### Free plan mein nahi / extra hai

- Cloud exports Free pe **5 / mahina**; Pro pe **unlimited**.
- AI video clips Free pe **3 / mahina**; Pro pe credits se.
- **Background removal** Studio app ke Free plan mein included nahi. Official page ke mutabik yeh **HyperFrames CLI** pe free hai; Pro pe computer par plus cloud mein unlimited.
- **Image and footage search**, **Reverse any video**, aur **make a video like one you love** — Free pe nahi, Pro pe hain.
- Inspiration library: Free pe **15**; Pro pe poori library.
- OpenCode ke alawa agents (jaise Claude Code, Codex, Grok) unki company ke account se bill hote hain.

### Pro

**HyperFrames Pro $25 per month** hai, **25,000 credits a month** ke saath. Isme top video, image, voice aur music models, unlimited cloud exports, aur upar wali Pro features aati hain. Official baat: **HyperFrames Pro, HeyGen ke apne plans se alag hai.** Latest limits: [hyperframes.studio/pricing](https://hyperframes.studio/pricing).

---

## 3. Route A — Aasan raasta: Studio app

Yeh sabse easy tarika hai. Code likhne ki zaroorat nahi. App **Mac** (Apple Silicon ya Intel), **Windows** (64-bit Intel/AMD; Windows on Arm official docs ke mutabik **same Windows download** ko Windows ki built-in emulation se chalata hai), aur **Linux** (64-bit, `.deb` ya AppImage) pe milti hai. Official install page **alag graphics card** list nahi karti.

### Official downloads

Pehle official site se hi download karo: [hyperframes.heygen.com](https://hyperframes.heygen.com)

- Mac (ek file, Apple Silicon + Intel): [hyperframes.studio/studio/download?os=mac](https://hyperframes.studio/studio/download?os=mac)
- Windows: [hyperframes.studio/studio/download?os=windows](https://hyperframes.studio/studio/download?os=windows)
- Linux (.deb, Debian / Ubuntu): [hyperframes.studio/studio/download?os=deb](https://hyperframes.studio/studio/download?os=deb)
- Linux (AppImage): [hyperframes.studio/studio/download?os=linux](https://hyperframes.studio/studio/download?os=linux)

Poori install guide: [hyperframes.heygen.com/studio-app](https://hyperframes.heygen.com/studio-app)

**Mac:** downloaded disk image kholo, **Install HyperFrames** pe double-click karo. Installer app ko Applications mein copy karta hai, aur check karta hai ki yeh sach mein HeyGen se hai (1–2 minute lag sakte hain). Jab **HyperFrames is in Applications** dikhe, **Open HyperFrames** choose karo.

**Linux (.deb):** jis folder mein file aayi ho, terminal mein:

```bash
sudo apt install ./HyperFrames-amd64*.deb
```

Phir app menu se HyperFrames kholo.

**Linux (AppImage):**

```bash
chmod +x HyperFrames-x86_64*.AppImage
./HyperFrames-x86_64*.AppImage
```

**Windows:** official Windows link se file lo, install / open karo, phir neeche wale sign-in steps follow karo. Agar unzip ya file type ko leke confusion ho, official install page follow karo — wahi source of truth hai.

### Free HeyGen account se sign in

Official install page ke mutabik, pehli baar survey ke baad jab aap kuch click karte ho, app sign-in maangti hai:

1. **Continue with HeyGen** choose karo. Browser mein **hyperframes.dev** khulega.
2. **10 minute** ke andar wahan sign in karo (free HeyGen account kaafi hai). Browser aapko app pe wapas bhejega, aur **You're in!** dikhega.

Agar time nikal jaye, phir se **Continue with HeyGen** dabao. Sign in ya out kabhi bhi **Settings > Account** se ho sakta hai.

### Free agent: OpenCode

1. **Connect an agent** mein **OpenCode** choose karo (Install, ya pehle se ho toh Use). App official installer chalaati hai — lagbhag ek minute.
2. OpenCode **free models** chalata hai, aur **sign-in ki zaroorat nahi**.
3. OpenCode **sirf Full access** ke saath chalta hai. Pehli baar app **Turn on Full access** poochegi. Official docs ke mutabik Full access agent ko kuch bhi install aur run karne deta hai, **bina checks ke**. Yeh setting baad mein **Settings > Agent** se dekh / badal sakte ho.

### Apni pehli edit, phir computer par export

1. **Make something** box mein likho aapko kya chahiye. Agar existing footage edit karni hai, **+** se apni clip add karo. Official page ke mutabik aap **MP4, MOV, WebM, M4V**, images (SVG including), aur audio add kar sakte ho.
2. Agent jo cheez chhoot gayi ho, pooch sakta hai; shots ko stills ki tarah dikha sakta hai aapke approve ke liye; phir edit **live preview** mein banata hai. Quickstart ke mutabik **Framey** (app ka small green guide) kuch sawaal poochta hai, storyboard dikhata hai, phir film build karta hai.
3. Change ke liye type karo, ya picture pe **Select**, **Draw** ya **Comment** use karo. Har change **Pending video edits** mein wait karta hai, jab tak aap unhe saath mein send na karo.
4. Details haath se theek karo: timeline khol ke clip ko **split, trim ya move** karo, ya **speed, volume aur fade** badlo. Har agent run ka apna **Undo** button hota hai.
5. **Export** choose karo, aur render **apne computer pe rakho** — yeh **default** hai. **MP4, WebM ya MOV** choose kar sakte ho, **1080p** pe, ya **4K** jab project fit kare. File aapke **Downloads** folder mein jaati hai. HyperFrames is local export pe watermark nahi lagata.

---

## 4. Route B — Bina account: CLI aur browser editor

Haan, app ke bagair bhi free edit ho sakti hai. HyperFrames **browser editor** kisi bhi project ko browser mein kholta hai — preview, design panel aur timeline ke saath — jab aapka agent terminal mein kaam karta hai. **Account ki zaroorat nahi.**

Zaroorat sirf itni hai:

- **Node.js 22 ya usse naya** ([nodejs.org](https://nodejs.org))
- **FFmpeg**

Check karne ke liye, terminal mein yeh chalao:

```bash
npx hyperframes doctor
```

FFmpeg ke liye official HyperFrames troubleshooting yeh kehti hai:

- Mac: `brew install ffmpeg`
- Linux: `sudo apt install ffmpeg`
- Windows: [ffmpeg.org/download.html#build-windows](https://ffmpeg.org/download.html#build-windows) se 64-bit build lo, uske `bin` folder ko PATH mein daalo, phir `ffmpeg -version` se check karo.

Phir yeh official commands chalao (`clip.mp4` ki jagah apni file ka path likho):

```bash
npx skills add heygen-com/hyperframes          # video skills for your agent
npx hyperframes init my-edit --video clip.mp4  # your clip, transcribed
cd my-edit
npx hyperframes preview                        # the browser editor
npx hyperframes render --output final.mp4      # MP4 on your computer
```

`npx skills add heygen-com/hyperframes` pe picker khule toh **Core Skills** choose karo — official docs ke mutabik yahi kaafi hai.

Local render aapke computer par hota hai. Official page ke ek example mein 10-second 1080p export bina sign-in, bina charge, aur kisi bhi frame pe watermark ke bina hua.

Agar kuch fail ho, project folder mein yeh teen commands chalao aur unka output save rakho:

```bash
npx hyperframes doctor
npx hyperframes lint
npx hyperframes check
```

---

## 5. 5 ready-to-copy prompts (Reel edits)

Inhe Studio ke **Make something** box mein, ya Route B pe apne agent ko, paste karo. In prompts ko official features ke around likha gaya hai: cuts/trims, word-by-word captions, titles / name tags, 9:16 reframe, aur music / sound effects. English isliye hai kyunki official examples bhi plain English use karte hain — aap names aur details badal sakte ho.

**1. Pauses kaato**

```
Cut the long pauses and leftover takes. Tighten this talking-head clip, but keep my original file whole. Don't change the meaning of what I said.
```

**2. Word-by-word captions**

```
Add captions on every word, styled and timed to the speech. Keep the footage itself unchanged.
```

**3. Title**

```
Add a bold title at the start, then a name tag when I appear. Design and animate them to match this clip.
```

**4. 9:16 reframe (Instagram Reels)**

```
Reframe this clip to 9:16 for Instagram Reels. Keep my face clearly in frame the whole time.
```

**5. Music**

```
Add background music under the voice, mixed quietly so the speech stays clear. Add a short sound effect when the title appears.
```

Ek saath bhi maang sakte ho, jaise: pauses kaato, har word pe captions lagao, start pe title do, 9:16 mein reframe karo, aur voice ke neeche music mix karo. Jo result aaye, timeline pe khud check karna — agla section padho kyun.

---

## 6. Isse kaam kaise lo? (seedhi, honest baat)

Kai local shops, restaurants, clinics aur creators ko regular Reels chahiye hote hain. Agar aap HyperFrames se unki footage ko clean Reels mein badalna seekh lo, toh aap yeh skill unhe service ke taur pe offer kar sakte ho.

Official FAQ ke mutabik HyperFrames ko **Apache 2.0** ke under commercial kaam mein use kiya ja sakta hai, us license ki conditions ke saath. Lekin jo media aap add karte ho — footage, music, fonts, logos — uska **apna license** rehta hai.

Koi guaranteed income, views, ya clients nahi hain. Yeh guide koi earning figure nahi batati.

Seedha shuru karne ka ek theek tareeka:

- Pehle 1 sample Reel banao, **sirf unke diye hue photos / clips se**, unki **permission** ke saath.
- Deliverables clearly bolo: pauses kaatna, captions, title, 9:16, music.
- Apni rate khud set karo. Yahan koi “sahi price” nahi likhi gayi.

**Sample message** — copy karke apna naam aur rate daalo:

> Namaste! Main Reels edit karta/karti hoon — pauses kaatna, word-by-word captions, title, 9:16 cut aur background music. Agar aap apna footage ya photos bhej dein, main 1 sample Reel bana ke dikha sakta/sakti hoon, sirf aapki permission se. Pasand aaye toh regular Reels ke liye baat kar lete hain. Meri rate: Rs. ____ per Reel. Koi guaranteed views ya sales nahi — clean, ready-to-post edit milegi.

---

## 7. Limits aur risks

- **Free aur local models weaker hote hain.** Official page ke mutabik yeh drafts aur social posts ke liye theek ho sakte hain; top paid models timing aur finish mein better hain. Local models slower bhi hote hain, isliye pehle short videos se shuru karo.
- **Agent aapki clip sun nahi sakta.** Woh transcript aur still frames se cut karta hai. Isliye uske best-take aur cut choices **hamesha khud check karo**, aur timeline pe theek karo.
- **Sirf wahi footage, music, fonts aur logos use karo jiske rights aapke (ya client ke) paas hain.** Doosre ke gaane, film clips, ya kisi ka chehra / brand bina haq ke mat daalo.
- Studio app ke liye **free HeyGen sign-in** chahiye. Command line aur browser editor ke liye nahi.
- Free plan: AI video clips **3 / mahina**; cloud exports **5 / mahina**. Official page ke mutabik HyperFrames realistic footage aapke computer par generate nahi karta; AI clips HeyGen ke model se aate hain.
- OpenCode ke alawa jo agents aap jodte ho, unke runs unke apne plan / account se bill ho sakte hain.

---

## 8. Follow

Aisi aur simple Hinglish AI-tool guides ke liye follow karo **@baate.teri.meri**. Nayi tool pe reel aaye, setup atke, ya guide update ho — wahi pe pata chalega.

Yeh guide madad ke liye hai. Hum HyperFrames / HeyGen se officially affiliated nahi hain. Features, prices aur limits change ho sakte hain — hamesha official pages check karo.

---

*Checked against official sources on 17 November 2026 (Asia/Calcutta). Brand: baate.teri.meri*
