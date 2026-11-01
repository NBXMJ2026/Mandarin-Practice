# Pinyin Tone Practice

Flashcards for Mandarin pronunciation: see the pinyin, say it, press **Hear teacher**, then mark ✓ or ✗.

## What's in this folder

```
index.html        the app (no build step)
cards.json        the word list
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

If the teacher sends one long recording, it has to be split into one clip per word first.
