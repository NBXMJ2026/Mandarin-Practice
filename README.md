# Mandarin Practice

Six tabs:

- **Words**: see the English, say it in Mandarin, then reveal the characters and pinyin and hear your teacher.
- **Listening**: hear the Mandarin, say what it means, then reveal the English.
- **Pinyin**: see the pinyin, say it, press **Hear teacher**. Includes the sound drills.
- **Dialogues**: short conversations. Listen through, or play a part: your partner's lines play automatically, and on your turn you see the English, press **Speak** and say your line. The app shows what it heard (missing words in red) and plays the model line. Turn on **Hands-free** to run the whole conversation without touching the screen. Speaking needs Safari on iPhone, or Chrome or Edge, and microphone permission.
- **Browse**: every word by lesson, with play buttons.
- **Add**: type a new word (English, characters, pinyin) and save it straight to `cards.json` in this repo. Vercel redeploys and it appears on every device in about a minute. Words without a recording play in the device's Chinese voice.

In Words, Listening and Pinyin you mark yourself ✓ or ✗, and each tab keeps its own progress.

## What's in this folder

```
index.html        the app (no build step)
cards.json        the word list
dialogues.json    the conversations
audio/            teacher recordings, one folder per lesson
  2026-10-26/
    65-wo.m4a
    ...
```

Progress (✓/✗ history) is saved in the browser on each device. It is not stored in the repo.

## Deploy (once)

1. Create a new GitHub repository, e.g. `pinyin-practice`.
2. Upload everything in this folder (keep the `audio` folder structure).
3. In Vercel: **Add New → Project**, import the repo, leave Framework Preset as **Other**, and click **Deploy**. No build settings are needed.
4. On your phone, open the site and use **Share → Add to Home Screen** so it opens like an app.

## Setting up the Add tab (once per device)

1. On GitHub: your profile picture → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Name it `Mandarin Practice`, pick an expiry (e.g. 1 year), and under **Repository access** choose **Only select repositories** → `Mandarin-Practice`.
3. Under **Permissions** → **Repository permissions**, set **Contents** to **Read and write**. Leave everything else alone.
4. **Generate token** and copy it (it starts `github_pat_`).
5. In the app: **Add** tab → **GitHub connection** → paste it → **Save & test connection**.

The key is stored only in that browser. It can only change files in this one repo. If a device is lost, delete the token on GitHub.

## Adding a new lesson each week

1. Create a folder for the lesson's clips, e.g. `audio/2026-11-02/`, and put the clips in it (`.m4a` or `.mp3`, one file per word).
2. Add one line per word to `cards.json`. Every line except the last ends with a comma:

```json
{"id": "2026-11-02-01", "week": "2 Nov · New words", "pinyin": "xie4 xie5", "hanzi": "谢谢", "meaning": "thank you", "audio": "audio/2026-11-02/01-xiexie.m4a"},
```

- `id` must be unique and never change, because your progress is keyed to it. Starting it with the lesson date keeps newer lessons at the top.
- `week` is the set name shown in the dropdown. Cards with the same `week` are grouped together.
- `pinyin` can use tone marks (`xièxie`) or tone numbers (`xie4 xie5`). The app converts numbers to marks.
- `hanzi`, `meaning` and `audio` are optional.
- For sound drills without tones, add `"drill": true` and an optional `"tip": "..."`.

3. Commit. Vercel redeploys automatically within a minute.

Words and Listening use cards that have both `hanzi` and `meaning`. Sound drills only appear in Pinyin.

If the teacher sends one long recording, it has to be split into one clip per word first.

## Adding a dialogue

Add an entry to `dialogues.json`. `speaker` is `A` or `B`. `audio` is optional; lines without it play in the device's Chinese voice (on iPhone: Settings → Accessibility → Spoken Content → Voices → Chinese, to download a better one).

```json
{
  "id": "cafe-1",
  "title": "Ordering coffee",
  "lines": [
    {"speaker": "A", "hanzi": "你要什么？", "pinyin": "Nǐ yào shénme?", "english": "What would you like?", "audio": "audio/2026-11-30/d1-01.m4a"},
    {"speaker": "B", "hanzi": "我要一杯咖啡。", "pinyin": "Wǒ yào yì bēi kāfēi.", "english": "I'd like a coffee."}
  ]
}
```
