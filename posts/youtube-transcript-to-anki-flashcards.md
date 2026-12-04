---
title: "YouTube Transcript to Anki Flashcards: Free Study Workflow"
description: "Turn a YouTube lecture into Anki flashcards: copy the transcript, have AI write the cards, import the file. Every method and its cost compared (December 2026)."
date: "2026-06-03"
author: "YTTranscript Team"
category: "Use Cases"
readingTime: "6 min read"
keywords:
  - youtube transcript to anki flashcards
  - youtube to anki
  - youtube video to flashcards
  - anki flashcards from youtube
  - notebooklm flashcards to anki
  - youtube transcript for students
faqItems:
  - question: "Can I turn a YouTube video into Anki flashcards for free?"
    answer: "Yes. Copy the video's transcript from YTTranscript (1 free a day, 2 with a free account, which you need to copy), paste it into a free AI assistant like ChatGPT or Claude with a flashcard prompt, save the output as a text file and import it into Anki. Anki's desktop app and AnkiDroid are free."
  - question: "How do I import AI-made flashcards into Anki?"
    answer: "Save the cards as a .txt file with one card per line and the front and back separated by a semicolon or tab. In Anki on your computer, choose File > Import, pick the file, check that Anki detected the separator, map the fields to Front and Back, choose a deck and import."
  - question: "Can NotebookLM make Anki flashcards from a YouTube video?"
    answer: "NotebookLM can make flashcards from a public YouTube video's transcript, but the cards live in NotebookLM. To move them into Anki you need a third-party Chrome extension such as AnkiNLM, which adds a CSV export, or you can copy the transcript and use the text-file method instead."
  - question: "Is Anki free on iPhone?"
    answer: "No. Anki's desktop app, AnkiWeb and AnkiDroid for Android are free, but AnkiMobile for iPhone and iPad is a one-time $24.99 purchase on the App Store (verified December 2026). Decks you build on your computer sync to it through AnkiWeb."
  - question: "How do I get a YouTube transcript without timestamps for flashcards?"
    answer: "In YTTranscript, turn timestamps off, then copy the text or download it as TXT with a free account. Clean paragraphs give the AI less noise to work around; keep timestamps on if you want each card to point back to a moment in the video."
---

**To turn a YouTube video into Anki flashcards, copy the video's transcript, ask an AI assistant to write the cards as one `question;answer` line each, and import that text file into Anki.** [YTTranscript](https://yttranscript.app) gives you the full transcript in seconds, ChatGPT or Claude writes the cards, and Anki's File > Import does the rest. NotebookLM can also make flashcards from a YouTube video, but getting them into Anki takes a third-party extension.

*Last updated: December 4, 2026. Anki, AnkiMobile and NotebookLM details verified December 2026.*

This is the workflow for anyone who studies from YouTube lectures: med students working through Step 1 and Step 2 videos, law students reviewing bar-prep lectures, and college students turning a 90-minute class recording into a deck before finals.

## Why build Anki cards from a transcript?

A transcript gives the AI the exact words from the video, so the cards are grounded in what the lecturer actually said instead of the model's best guess. That means fewer invented facts and cards that match what you watched.

It's also much faster than typing cards by hand, and because you start from text, you review and edit every card before it reaches your deck. That beats passively rewatching the video.

## Every way to get YouTube content into Anki

| Method | Cost | Account needed | How cards get into Anki | The catch |
|---|---|---|---|---|
| **YTTranscript + ChatGPT or Claude** | Free: 1 transcript a day, 2 with a free account; AI free tiers | Free YTTranscript account to copy | Text file import (semicolon or tab) | You check the AI's cards before studying |
| **YouTube's Show transcript panel + AI** | Free | None for the transcript | Text file import | No download button; you copy by hand |
| **NotebookLM flashcards** | Free plan with a daily limit | Google account | Third-party Chrome extension (such as AnkiNLM) exports CSV | Public YouTube videos only; cards live in NotebookLM |
| **Typing cards by hand** | Free | None | Typed straight into Anki | Slow for a full lecture |

*Verified December 2026.* On the Anki side, the desktop app, AnkiWeb and AnkiDroid for Android are free. AnkiMobile for iPhone and iPad is a one-time $24.99 purchase, and decks sync between devices through AnkiWeb.

<div class="cta-box">
  <strong>Try it free:</strong> Paste any YouTube lecture link and copy the full transcript in seconds, ready for your flashcard prompt. Free account to copy; no extension. <a href="https://yttranscript.app">→ Try YTTranscript.app</a>
</div>

## Step 1: Get the YouTube transcript

Open [YTTranscript](https://yttranscript.app), paste the video URL and click **Get Transcript Now**. The full text appears in a few seconds. Sign in with a free account and click **Copy**.

Turn timestamps off for cleaner input; see [YouTube transcript without timestamps](/youtube-transcript-without-timestamps). Keep [timestamps](/youtube-transcript-with-timestamps) on if you want each card to point back to its moment in the video.

## Step 2: Ask the AI for cards in Anki's format

Paste the transcript into [ChatGPT](/youtube-transcript-for-chatgpt) or [Claude](/youtube-transcript-with-claude) with a prompt like:

> "Turn the transcript below into Anki flashcards. Output one card per line as `question;answer`, with no numbering and no blank lines. Focus on definitions, mechanisms, facts and cause-and-effect. Keep each answer under 20 words."

For fill-in-the-blank cards, ask for cloze deletions instead: *"Write one sentence per line using Anki cloze syntax, like `The {{c1::mitochondria}} produce ATP`."*

For a long lecture, paste it in sections and ask for cards per section. The cards come out sharper, and you can tell straight away if a section was skipped.

## Step 3: Save the cards as a text file

Copy the AI's output into a plain `.txt` file. Each line should look like this:

```
What is spaced repetition?;A study method that increases the interval between reviews of material.
```

Anki usually detects the separator on its own. To force it, add `#separator:Semicolon` as the first line of the file. For cloze cards, add `#notetype:Cloze` as well.

## Step 4: Import into Anki

In Anki on your computer, choose **File > Import** and select the file. Check that the separator and the preview look right, map Field 1 to **Front** and Field 2 to **Back** (or the Text field for cloze cards), choose your deck and click **Import**. The cards sync to your phone through AnkiWeb.

## Tips for better cards

- **Skim the deck before you study.** A quick review catches awkward AI wording and anything the lecturer said that the captions got wrong, which matters most for drug names and anatomical terms.
- **Ask for fewer, better cards.** "The 25 most testable facts" beats 80 cards covering every aside.
- **Tag by lecture.** Ask the AI to append a tag column, or add `#tags:` with the lecture name at the top of the file.

Studying from YouTube more broadly? See our guide to [YouTube transcripts for students](/youtube-transcript-for-students).

## Verdict

- **If you already use Anki,** use YTTranscript plus ChatGPT or Claude, because you control every card and the file imports straight into your existing decks.
- **If you want flashcards without setting up Anki,** use NotebookLM, because it makes flashcards and quizzes inside the app; see [NotebookLM with YouTube transcripts](/youtube-transcript-for-notebooklm).
- **If you only need cards from one short video,** YouTube's own Show transcript panel is free and good enough to copy from.
- **If the lecture isn't on YouTube or has no captions,** transcribe the recording first; our roundup of the [best YouTube transcript tools for 2026](/best-youtube-transcript-tools-2026) covers the options.

## Frequently Asked Questions

**Can I turn a YouTube video into Anki flashcards for free?**
Yes. Copy the video's transcript from YTTranscript (1 free a day, 2 with a free account, which you need to copy), paste it into a free AI assistant like ChatGPT or Claude with a flashcard prompt, save the output as a text file and import it into Anki. Anki's desktop app and AnkiDroid are free.

**How do I import AI-made flashcards into Anki?**
Save the cards as a .txt file with one card per line and the front and back separated by a semicolon or tab. In Anki on your computer, choose File > Import, pick the file, check that Anki detected the separator, map the fields to Front and Back, choose a deck and import.

**Can NotebookLM make Anki flashcards from a YouTube video?**
NotebookLM can make flashcards from a public YouTube video's transcript, but the cards live in NotebookLM. To move them into Anki you need a third-party Chrome extension such as AnkiNLM, which adds a CSV export, or you can copy the transcript and use the text-file method instead.

**Is Anki free on iPhone?**
No. Anki's desktop app, AnkiWeb and AnkiDroid for Android are free, but AnkiMobile for iPhone and iPad is a one-time $24.99 purchase on the App Store (verified December 2026). Decks you build on your computer sync to it through AnkiWeb.

**How do I get a YouTube transcript without timestamps for flashcards?**
In YTTranscript, turn timestamps off, then copy the text or download it as TXT with a free account. Clean paragraphs give the AI less noise to work around; keep timestamps on if you want each card to point back to a moment in the video.

**Build your next Anki deck in minutes: [get any YouTube transcript at YTTranscript.app →](https://yttranscript.app)**
