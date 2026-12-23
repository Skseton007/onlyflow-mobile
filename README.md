<div align="center">

# OnlyFlow

### Speak. It types. Anywhere.

<a href="https://github.com/Skseton007/onlyflow-mobile/releases/latest/download/OnlyFlow.apk"><img src="media/download.webp" width="520" alt="Download for Android: one tap, 2.2 MB, free, no account" /></a>

**A free Android voice keyboard.** Tap the big mic, speak in your own language, and the whole text appears in any app:
WhatsApp, Instagram, Gmail, Notes, ChatGPT, anywhere you can type.

[![Latest release](https://img.shields.io/github/v/release/Skseton007/onlyflow-mobile?label=latest&color=2DD4BF)](https://github.com/Skseton007/onlyflow-mobile/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Skseton007/onlyflow-mobile/total?color=8B5CF6)](https://github.com/Skseton007/onlyflow-mobile/releases)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

### See how it works in 1 minute

<a href="https://cdn.jsdelivr.net/gh/Skseton007/onlyflow-mobile@f793ce4582/media/onlyflow-how-it-works.mp4"><img src="media/preview.webp" width="820" alt="Moving picture: OnlyFlow being set up, speaking into the phone, the clean text, languages, the keyboard and recording notes. Tap it for the full video." /></a>

**[▶ Watch the full video (1 minute, with sound)](https://cdn.jsdelivr.net/gh/Skseton007/onlyflow-mobile@f793ce4582/media/onlyflow-how-it-works.mp4)**<br>
Download, setup, free key, speaking, languages, keyboard, recordings and safety, all in one video.

<img src="screenshots/all.webp" width="880" alt="Four screens of OnlyFlow: the home screen, the keyboard with the Tap to speak button, word suggestions, and the five-step setup guide" />

</div>

---

## Contents

- [What is OnlyFlow?](#what-is-onlyflow)
- [What's new in 1.6.0](#whats-new-in-160)
- [Download and install](#download-and-install)
- [First-time setup (5 steps)](#first-time-setup-5-steps)
- [Get a free API key](#get-a-free-api-key)
- [How to use](#how-to-use)
- [All features](#all-features)
- [Where to find each setting](#where-to-find-each-setting)
- [Languages](#languages)
- [Privacy and safety](#privacy-and-safety)
- [Updates](#updates)
- [Troubleshooting](#troubleshooting)
- [What is in this repository](#what-is-in-this-repository)
- [Version history](#version-history)
- [Credits and license](#credits-and-license)

---

## What is OnlyFlow?

OnlyFlow is a **keyboard for Android** with a big **Tap to speak** button. You talk, an AI turns your speech into clean,
punctuated text, and OnlyFlow types it into whatever text box you are in. It is also a complete normal keyboard, with
word suggestions, emoji, a clipboard and themes.

- **Free, no subscription.** OnlyFlow runs on your own **free AI key** (Groq or Google Gemini). There is no account and
  nothing to pay.
- **Works in every app**, because it is your keyboard.
- **Understands how people really talk:** English, Hindi, Bengali, Hinglish, Banglish and more. Filler words are
  removed, and if you correct yourself mid-sentence ("at 5, no, at 6"), only the final version is typed.
- **Fast.** The text is usually there about a second after you tap Stop.
- **Recording Mode** for long audio (classes, meetings, YouTube videos, your own thoughts) gives you a full transcript, a
  summary and a questions-and-answers list.
- **Safe with payment apps.** OnlyFlow uses **no accessibility service** and no "draw over other apps" permission, so
  banking and UPI apps (PhonePe, Paytm, super.money, Groww…) have nothing to warn you about.

> **Older versions (1.0.x and 1.1.x)** used a floating logo next to text boxes. Since **1.2.0** OnlyFlow is a keyboard
> instead: no floating logo, no accessibility permission. If you still see the floating logo, please update (see
> [Updates](#updates)).

---

## What's new in 1.6.0

Coming from 1.3.0? These are the main things that were added or changed since then.

| New | What it does for you |
|---|---|
| **Much better Bengali and Hindi** | Google's speech service on your phone now writes down Bengali and Hindi, with far better spelling. It needs Android 13 or newer and internet, and you can switch it off. |
| **Only your languages** | OnlyFlow uses only the languages you chose, so your English no longer turns into another language. |
| **"I speak" button** | Tell the keyboard what you are speaking now: **Auto, বাংলা, Hinglish or English** (⚙ gear key). |
| **বাংলা or Banglish** | Choose how your Bengali speech is written: in বাংলা letters or in English letters. |
| **Text about a second after Stop** | OnlyFlow works while you are still speaking. Short texts are finished on the phone itself. |
| **AI cleanup on / off** | Off: the phone fixes spelling, commas and question marks by itself. On: your AI key also polishes longer texts. |
| **Close and Stop buttons** | While you dictate: **Stop** types your text, **Close** throws it away. You can swap their places. |
| **Retry** | If no AI key answers, your recording is not lost: tap **Retry**. |
| **Your own photo as keyboard theme** | Pick a photo, crop it, set its brightness. |
| **Just-copied button** | What you just copied appears on top of the keyboard for 3 minutes. One tap pastes it. Passwords and codes are shown as dots. |
| **As many AI keys as you like** | No limit any more, with one-tap buttons to the free Groq and Gemini key pages, and a new provider: FreeModel. |
| **Better Recording Mode notes** | Notes come in the language you choose, and questions and answers are checked against what was really said. |
| **Share OnlyFlow** | A button in Settings to send the download link to a friend. |

> **Honest note:** speech recognition is never 100% perfect. In a noisy place, or with unusual names, a word can still
> come out wrong. Tips are in [Troubleshooting](#troubleshooting).

---

## Download and install

1. On your phone, tap **[Download for Android](https://github.com/Skseton007/onlyflow-mobile/releases/latest/download/OnlyFlow.apk)**. The newest version downloads at once (2.2 MB).
2. Open the downloaded file **`OnlyFlow.apk`** and tap **Install**.
   If Android asks, allow **"Install unknown apps"** for your browser or file manager. Android asks this for every app
   that does not come from the Play Store.
3. Open **OnlyFlow**. The setup guide starts by itself.

All versions, with notes, are on the [Releases page](https://github.com/Skseton007/onlyflow-mobile/releases).

**You need:** Android 8.0 or newer, an internet connection while dictating, and a free AI key.

---

## First-time setup (5 steps)

The first time you open OnlyFlow, a guide shows five steps. Each step **turns green by itself** when it is done, so you
always know what is left.

| Step | What you do | Why |
|---|---|---|
| **1. Switch on the OnlyFlow keyboard** | Tap **Open keyboard list** and turn on "OnlyFlow". | Android shows the same standard warning for every keyboard you add. OnlyFlow only sends your **voice**, to **your own** AI key or (Bengali and Hindi) to Google's speech service, never what you type. |
| **2. Choose OnlyFlow as your keyboard** | Tap **Choose keyboard** and pick "OnlyFlow". | Makes OnlyFlow the keyboard in use. You can switch to your other keyboard at any time (see [Troubleshooting](#troubleshooting)). |
| **3. Allow the microphone** | Tap **Allow**. | So the mic button can hear you. It is only used while you dictate or record. |
| **4. Allow notifications** *(recommended)* | Tap **Allow**. | Android needs a notice while a recording runs. It has **Pause, Save and Delete** buttons. |
| **5. Battery: no restrictions** *(recommended)* | Tap **Open battery setting** and choose **Unrestricted / No restrictions**. | So the phone does not stop a long recording. OnlyFlow uses practically no battery while you are not using it. On Vivo, Xiaomi, Oppo, Realme and Samsung phones, also turn OnlyFlow on in the **Autostart / Background** list if your phone has one. |

Steps 1 to 3 are needed. Steps 4 and 5 are recommended. At the bottom there is a **Try it** box to test the keyboard
right away.

Change any of these later in **Settings → Permissions & setup**. To see the whole guide again, tap
**Settings → About → Show the setup guide again**.

---

## Get a free API key

OnlyFlow needs an AI key to turn your speech into text. These two are **free** and take about two minutes. Adding both
is a good idea: if one key is slow or reaches its free limit, OnlyFlow automatically uses the next one.

**Easiest way:** in the app, open **Settings → AI keys**. Buttons there open the Groq and Gemini key pages for you, with
the steps written next to them.

### Option 1: Groq (free, very fast) ⭐ recommended

1. Go to **[console.groq.com](https://console.groq.com)** and sign in with Google or email.
2. Click **API Keys** → **Create API Key** and give it any name.
3. **Copy the key right away.** Groq shows it only once.
4. In OnlyFlow, open **Settings → AI keys**, choose **Groq** and paste the key.

> This is **Groq** (G-R-O-Q), not Grok from X.

### Option 2: Google Gemini (free)

1. Go to **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** and sign in with your Google account.
2. Click **Create API key**, then pick or create a project.
3. Copy the key.
4. In OnlyFlow, open **Settings → AI keys**, choose **Google Gemini** and paste the key.

### All supported AI providers

You can add **as many keys as you like**. The key marked **★ Default** is used first and the others in order. If a key runs out of
balance or fails, OnlyFlow moves to the next one automatically.

| Provider | Hears speech (dictation) | Text clean-up and summaries |
|---|:---:|:---:|
| **Groq** (free) | ✅ | ✅ |
| **Google Gemini** (free) | ✅ | ✅ |
| OpenRouter | ✅ | ✅ |
| OpenAI (paid) | ✅ | ✅ |
| Mistral | ✅ | ✅ |
| Any OpenAI-compatible server (custom URL) | ✅ | ✅ |
| FreeModel (freemodel.in, has a free plan) | – | ✅ |
| Claude (Anthropic), Grok (xAI), DeepSeek | – | ✅ |

You need at least one key that **hears speech**. The others are used for clean-up and summaries.

> A key is like a password: never share it and never post a screenshot of it.

---

## How to use

### Dictate in any app

1. Tap any text box: a chat, an email, a note, a search bar… The OnlyFlow keyboard opens.
2. Tap **🎤 Tap to speak** and talk normally. The moving bars show that OnlyFlow hears you.
3. Tap **Stop** (the red button with the timer). **The whole text appears at once**, cleaned up and punctuated, usually in about a second.

| Button | What it does |
|---|---|
| **Stop** (red, with the timer) | Finishes and types your text. |
| **Close** (✕) | Throws this dictation away. Nothing is typed. |
| **Retry** | Appears if no AI key answered. Your recording is kept, so you do not have to speak again. |
| **Undo** | Shown after a dictation. Takes the text out again. |
| **Insert again** | Types the last dictation once more. Long-press **Tap to speak** to bring this strip back. |

### Choose your language in one tap

Tap the **⚙ gear key** (next to `?123`) on the keyboard:

- **I speak:** *Auto* listens for all your languages. If you speak mostly one language, choose **বাংলা**, **Hinglish** or
  **English**: short sentences are then heard best.
- **Bengali is written in:** **বাংলা** letters or **Banglish** (English letters).
- **AI on / AI off:** see [With AI or without AI](#with-ai-or-without-ai).

The same menu has one-handed mode, keyboard height, theme, your other keyboards and the OnlyFlow settings.

### With AI or without AI

| | AI cleanup **on** (default) | AI cleanup **off** |
|---|---|---|
| Short texts (up to 2 lines) | Finished on the phone, very fast | Finished on the phone, very fast |
| Longer texts | Polished by your AI key | Finished on the phone |
| Spelling, commas, question marks, capitals | ✅ | ✅ |
| Voice commands ("summarize this", "write it as an email") | ✅ | – |

You choose what counts as "short" (off, 1, 2 or 3 lines) in **Settings → Language & voice**. If the phone is not sure about
a short text, the AI finishes it. Turning your voice into text needs the internet in both cases.

### Record long audio (Recording Mode)

For classes, meetings, calls, YouTube videos or your own long thoughts:

1. Tap the **⏺ record** button on the keyboard, or **Start recording** on the OnlyFlow home screen.
2. Choose the sound sources in **Settings → Recording Mode**:
   - **My own voice** (microphone),
   - **Phone internal audio** (YouTube, classes, videos; Android asks for permission each time: tap
     **Start now** or **Share screen**. OnlyFlow records only the sound, never the screen),
   - **Speaker audio through the microphone** (for apps that block internal audio, like most calling apps).
3. A notification shows the timer with **Pause, Save and Delete**. There is no time limit.
4. Tap **Save**. OnlyFlow makes:
   - the **full transcript**,
   - a **summary** with the main points,
   - a **questions & answers** list (only the real questions that got an answer in the recording).

**Choose the language of the notes** in **Settings → Recording Mode → Notes, questions and text in**: English / Hinglish
(Hindi becomes Hinglish, everything else English), English, Hinglish, or As spoken.

Everything is saved in the **Recordings** tab, where you can search, rename, copy or delete it.

### Format text with your voice (voice commands)

Say what the text should become, before or after you speak it. For example:

- *"…summarize this"* → a short summary
- *"…give it with bullet points"* → a bullet list
- *"…write it as an email"* → a ready-to-send email
- *"…write a full detailed prompt for this"* → a detailed prompt for ChatGPT or another AI

Each command has its own switch, and you can add your own (*"make my to-do list"* → a list of tasks) in
**Settings → Voice commands**.

### Type normally

OnlyFlow is a full keyboard too:

- **Word suggestions** appear above the keys as you type. Tap one to use it.
- **Long-press a key** to type the small symbol in its corner (for example `@` on `a`, `₹` on `4`).
- The **⚙ gear key** opens a quick menu: language, AI on / off, one-handed mode, height and theme.
- **Just copied something?** It appears on top of the keyboard for 3 minutes. Tap it to paste.
- **🌐 EN** switches between your keyboard languages. The **keyboard / globe button at the bottom of the screen**
  switches to your other keyboard.

---

## All features

### Voice
- **Tap to speak** in any app, with clean punctuation and filler words removed. The text goes in once, already finished.
- **Bengali and Hindi by Google's speech service** on your phone (Android 13 or newer), for far better spelling. It does not
  use up your AI key's free limit. Switch it on or off in **Settings → Language & voice**.
- **Only your languages:** nothing is written in a language you did not choose.
- **বাংলা or Banglish** for Bengali speech, **Hinglish** (Roman letters) for Hindi speech, even on the Hindi keyboard.
- **Grammar, commas and question marks** are fixed with or without the AI.
- **Self-correction:** "meet at 5, no, at 6" types "meet at 6".
- **Automatic punctuation & capitals** switch: turn it off if you do not want added punctuation.
- **Learns your words and names:** correct a word after dictating and OnlyFlow remembers it (**Settings → Dictionary**).
- **Voice commands** for summaries, bullet points, emails and prompts, plus your own commands.
- **As many AI keys as you like.** If one is slow, fails or runs out, the next one takes over.
- **No internet?** The recording is saved and turned into text automatically when you are back online. (Dictation itself
  needs the internet.)

### Keyboard
- **Smart suggestions, Gboard-style:** completes words from a 46,000-word English list, predicts the **next word**, fixes
  typos (neighbouring keys, swapped letters) and **autocorrects on space** (one backspace undoes it). It learns the words
  you use most. Long-press a suggestion to remove it.
- **Layouts:** English (QWERTY), **Bengali** and **Hindi** (InScript), symbols and a number pad.
- **Emoji panel**, showing only the emoji your phone can display.
- **Clipboard:** the last **100** copied items. **Pin** the ones you want to keep. Unpinned items are cleared when the
  phone restarts.
- **Dictionary shortcuts:** type a short word and it becomes your full text (for example `addr` → your full address).
  Edit them right inside the keyboard in the **Clipboard | Dictionary** panel.
- **Just-copied button** on top of the keyboard for 3 minutes. Passwords and codes are shown as dots.
- **Themes:** Dark (default), White (Gboard-like), Auto (follows your phone) or **your own photo**, with **6 accent
  colours**.
- **Size and feel:** 3 heights (small, normal, big), haptic feedback (off, light, medium, strong) and **one-handed
  mode** (left or right).
- **Your own top bar:** reorder or hide the buttons (mic · record · clipboard · emoji · language) in
  **Settings → Keyboard top bar**. The mic is always shown.
- **Letter preview** above the key you press, so you see what you type. An extra **number row** can be switched on.

### Recording Mode
- **Record anything:** your voice, the phone's own sound (YouTube, classes) or the speaker. No time limit.
- **Transcript, summary, and questions & answers** made for you. Answers are checked against what was really said.
- **Notes in the language you choose**, whatever language is spoken in the recording.

### App
- **Recordings:** every dictation and recording, searchable. Only text is kept: audio is deleted as soon as its text is
  made, so the app stays small.
- **Backup & restore:** save your settings, dictionary and pinned clips in **one file** and restore them on a new phone.
  API keys are **never** put in the backup.
- **In-app updates:** new versions arrive as a popup inside the app.
- **Share OnlyFlow:** send the download link to a friend from **Settings**.
- **Light on battery:** no background polling and no timers. When you are not using it, OnlyFlow uses practically no
  battery or CPU.

---

## Where to find each setting

| I want to… | Go to |
|---|---|
| Choose the languages I speak | **Settings → Language & voice** |
| Say which language I am speaking now | ⚙ on the keyboard, or **Settings → Language & voice → I speak** |
| Write Bengali in বাংলা or in English letters | ⚙ on the keyboard, or **Settings → Language & voice** |
| Switch the AI cleanup on or off | ⚙ on the keyboard, or **Settings → Language & voice → AI cleanup** |
| Switch Google speech on or off | **Settings → Language & voice → Google speech for Bengali and Hindi** |
| Add or change AI keys | **Settings → AI keys** |
| Use my own photo as theme, change colour or height | **Settings → Keyboard look** |
| Swap Close and Stop, move or hide buttons | **Settings → Keyboard top bar** |
| Vibration, autocorrect, number row, clipboard history | **Settings → Typing** |
| Choose the language of recording notes and the sound source | **Settings → Recording Mode** |
| Add names, special words or shortcuts | **Settings → Dictionary** |
| Move my settings to a new phone | **Settings → Backup & restore** |

---

## Languages

**Speaking:** choose **up to 3 languages** in **Settings → Language & voice**, for example English, Hindi, Hinglish,
Bengali, Banglish, Urdu, Tamil, Telugu, Marathi and more. If you mix languages in one sentence, it is written in the
language you used the most.

| You speak | It is written as |
|---|---|
| Bengali | বাংলা letters, or Banglish if you choose it |
| Hindi, with Hinglish in your languages | Hinglish: *Kal subah milte hain.* |
| Hindi, without Hinglish in your languages | हिन्दी letters |
| English | English |

**Keyboard layouts:** English, Bengali (বাংলা) and Hindi (हिन्दी), chosen in **Settings → Keyboard languages**. Word
suggestions work for English, Hinglish and Banglish.

---

## Privacy and safety

- **Where your voice goes**, only while you dictate or record: to the AI provider whose key you added and, for **Bengali and
  Hindi dictation on Android 13 or newer, to Google's speech service on your phone** (it spells these languages far better).
  You can switch Google off in **Settings → Language & voice → Google speech for Bengali and Hindi**; it is never used in
  payment apps and secret boxes. There is no OnlyFlow server that receives your voice or your text.
- **What you type is never sent anywhere.** Suggestions and learning happen on your phone.
- **Your API keys stay on your phone** and are never included in backups.
- **Audio is deleted** as soon as its text is made.
- **Safe mode:** inside payment and banking apps, and in every **password, PIN, OTP, card-number or incognito** box in
  any app, the keyboard switches to safe mode: no suggestions, no learning, no clipboard history, nothing sent to any
  AI, and the mic works only if you tap it on purpose. Add or remove apps in **Settings → Payment & banking apps**.
- **No accessibility service, no overlay permission.** Payment apps do not see OnlyFlow as a risk.
- OnlyFlow counts only anonymous numbers (for example, how many phones installed it). Never your words, voice or
  contacts.

**Permissions used:** Microphone (dictation and recording), Notifications (recording notice), Install apps (only for
in-app updates), Battery optimization exemption (optional, for long recordings), Internet.

---

## Updates

After the first install, **every new version comes inside the app** as a popup. Tap **Update now**: it downloads and
installs over the old version. **Your keys, settings, dictionary and history stay.** You can also tap
**Settings → About → Check for updates**.

Coming from an **older version with the floating logo** (1.0.x / 1.1.x)? Just update. Then open OnlyFlow once: the new
setup guide shows you how to switch on the keyboard. The old accessibility permission is no longer needed; if Android
still lists OnlyFlow under Accessibility, you can turn it off there.

You can always download the newest APK from the
**[Releases page](https://github.com/Skseton007/onlyflow-mobile/releases/latest)** and install it over the old one.

---

## Troubleshooting

<details>
<summary><b>The OnlyFlow keyboard does not appear</b></summary>

Open OnlyFlow → **Settings → Permissions & setup** and check the first two rows (keyboard switched on, and in use). You
can also switch keyboards with the **keyboard / globe button** at the bottom of the screen while typing.
</details>

<details>
<summary><b>How do I switch back to my old keyboard?</b></summary>

While any keyboard is open, tap the **keyboard / globe button** at the bottom right of the screen and pick the other
keyboard. Switch back to OnlyFlow the same way.
</details>

<details>
<summary><b>The mic button does nothing or shows an error</b></summary>

- Make sure you added an AI key that **hears speech** (Groq or Gemini are free). See [Get a free API key](#get-a-free-api-key).
- Check the microphone permission in **Settings → Permissions & setup**.
- Check your internet. Without internet the recording is saved and processed later.
- If a key reached its free limit, add a second key. OnlyFlow switches automatically.
</details>

<details>
<summary><b>Bengali or Hindi comes out wrong</b></summary>

- Tap **⚙** on the keyboard and choose your language under **I speak** (বাংলা or Hinglish) instead of Auto.
- Check that **Settings → Language & voice → Google speech for Bengali and Hindi** is on. It needs **Android 13 or newer**
  and internet. On older phones your AI key writes Bengali and Hindi, which is less exact.
- Make sure Bengali or Hindi / Hinglish is in **Languages you speak**.
- Speak close to the phone. Noise, music or other people talking make every speech recognition worse.
- A name is always written wrong? Correct it once after dictating, or add it in **Settings → Dictionary**.
</details>

<details>
<summary><b>Does voice typing work offline?</b></summary>

No. Turning speech into text needs the internet. Without internet your dictation is saved and turned into text when you are
back online. Normal typing, suggestions, emoji and the clipboard work without internet.
</details>

<details>
<summary><b>A long recording stopped by itself</b></summary>

Your phone's battery saver stopped it. Set OnlyFlow's battery to **Unrestricted / No restrictions**, and on Vivo,
Xiaomi, Oppo, Realme or Samsung also turn OnlyFlow on in the **Autostart / Background** list.
</details>

<details>
<summary><b>Android says the keyboard "may be able to collect all the text you type"</b></summary>

Android shows this same warning for **every** keyboard you add. OnlyFlow does not send what you type anywhere. Only your
voice is sent, and only while you dictate: to your own AI key, or for Bengali and Hindi to Google's speech service.
</details>

<details>
<summary><b>A payment app still shows a security warning</b></summary>

Since version 1.2.0 OnlyFlow is not an accessibility app, so it is not the cause. Payment apps list **every**
accessibility app that is switched on. Open the warning to see which app it names, and switch that app off while you
pay. If you still have an old OnlyFlow version with the floating logo, update it.
</details>

<details>
<summary><b>"App not installed" when installing the APK</b></summary>

Make sure the download finished completely and that you have enough free storage. If you installed OnlyFlow from a
different source before, uninstall that copy first.
</details>

---

## What is in this repository

| File | What it is |
|---|---|
| [Releases](https://github.com/Skseton007/onlyflow-mobile/releases) | The OnlyFlow APK for every version. **Download the app here.** |
| `config.json` | The live settings file the app reads when it opens: texts, links, feature switches and the update notice. It is managed by the OnlyFlow Control Panel, so please **do not edit it by hand**. |
| `screenshots/`, `media/` | The pictures and the video in this README. |
| `LICENSE` | MIT License. |

---

## Version history

| Version | What changed |
|---|---|
| **1.6.1** | Clearer texts in the app: the setup guide says exactly where your voice goes, and the hints say "tap Stop". |
| **1.6.0** | **Much better Bengali and Hindi**, also without the AI: Google's speech service on the phone writes them (Android 13+, can be switched off). Only the languages you chose are used, so English no longer turns into another language. Text is there about a second after Stop. Better Hinglish spelling, grammar, commas and question marks; short texts are finished on the phone, AI cleanup can be switched off; own-photo theme; Close, Stop and Retry buttons; just-copied button; as many AI keys as you like; clearer Recording Mode notes. See [What's new](#whats-new-in-160). |
| **1.3.0** | Keyboard features: smart Gboard-style suggestions, Bengali and Hindi layouts, themes and accent colours, 3 heights, haptics, one-handed mode, gear quick menu, reorderable top bar, Clipboard (100 items, pinning) and Dictionary shortcuts, Undo / Insert again, automatic punctuation switch, Backup & restore. |
| **1.2.0** | **OnlyFlow became a keyboard.** The floating logo and the accessibility service were removed, so payment apps no longer complain. New five-step setup guide. Recording Mode starts from the keyboard, with a Pause / Save / Delete notification. |
| 1.0.x – 1.1.0 | The original floating-logo version: tap the logo next to a text box and speak. |

Full notes for each version are on the [Releases page](https://github.com/Skseton007/onlyflow-mobile/releases).

---

## Credits and license

Created by **Seton Jr**. Telegram: [@Affordablesellers](https://t.me/Affordablesellers)

The English word list used for suggestions comes from
[FrequencyWords](https://github.com/hermitdave/FrequencyWords) by Hermit Dave
([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).

OnlyFlow is released under the [MIT License](LICENSE). You are free to use, share and modify it, as long as you keep the
credit and the license notice.
