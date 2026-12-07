---
title: "How to Get a YouTube Transcript Without Timestamps (Free)"
seoTitle: "Download a YouTube Transcript Without Timestamps (Free)"
description: "How to download a YouTube transcript without timestamps as TXT, DOCX or PDF, hide them in YouTube's panel, or strip them in Word or Google Docs. Dec 2026."
date: "2026-06-24"
author: "YTTranscript Team"
category: "How-To"
readingTime: "6 min read"
keywords:
  - download youtube transcript without timestamp
  - youtube transcript without timestamps
  - remove timestamps from youtube transcript
  - youtube to text without timestamps
  - free youtube transcriber
  - transcribe youtube video to text free
faqItems:
  - question: "How do I download a YouTube transcript without timestamps?"
    answer: "Paste the video link into YTTranscript.app, switch timestamps off, sign in with a free account and download the clean text as TXT, DOCX or PDF. The free tier covers 1 transcript a day without an account and 2 a day with a free account. YouTube's own transcript panel can hide timestamps on desktop, but it has no download button."
  - question: "Can I copy a YouTube transcript without timestamps from YouTube itself?"
    answer: "Yes, on a computer. Open the video in a browser, click Show transcript under the description, open the three-dot menu at the top of the transcript panel and choose Toggle timestamps, then drag to select the text and copy it. The text comes out as short caption lines, and the YouTube phone app has no copy-all button."
  - question: "What's the best free YouTube transcriber for clean text without timestamps?"
    answer: "For a video with captions, a caption-based tool such as YTTranscript, because it returns the whole transcript in seconds with a timestamps on/off switch and TXT, DOCX and PDF downloads (1 free a day, 2 with a free account). For a single short passage, YouTube's desktop transcript panel with Toggle timestamps is free and needs no account."
  - question: "How do I remove timestamps from a YouTube transcript in Word or Google Docs?"
    answer: "In Word, open Find and Replace, click More, tick Use wildcards, search for [0-9]{1,2}:[0-9]{2}:[0-9]{2} and replace with nothing, then repeat with [0-9]{1,2}:[0-9]{2}. In Google Docs, open Edit > Find and replace, tick Match using regular expressions, search for \\d{1,2}:\\d{2}(:\\d{2})? and click Replace all."
  - question: "How do I transcribe a YouTube video to text free if it has no captions?"
    answer: "Caption-based tools, YouTube's panel included, can't help because there is no text to copy. Run the audio through speech recognition instead: OpenAI's Whisper is free on your own computer, and TurboScribe's free plan transcribes 3 files a day up to 30 minutes each (verified December 2026). Both can give you plain text without timestamps."
---

**To download a YouTube transcript without timestamps, paste the video link into [YTTranscript](https://yttranscript.app), switch timestamps off, and download the clean text as TXT, DOCX or PDF.** The free tier covers 1 transcript a day without an account and 2 a day with a free account, which you need to copy or download. If you only need to copy a passage once, YouTube's own panel can hide timestamps on a computer (three-dot menu, then **Toggle timestamps**), but it has no download button and the YouTube phone app can't copy the whole transcript.

*Last updated: December 7, 2026. YouTube transcript panel, Word, Google Docs and yt-dlp steps verified December 2026.*

Timestamps help you jump around a video. They get in the way when you want to read the words, quote them in a paper or memo, or paste them into ChatGPT or Copilot. Here's every way to get plain text, and where each one stops.

## Every way to get a transcript without timestamps (compared)

| Method | Price | Free tier / limits | Account needed | Extension needed | Download file? | What you get |
|---|---|---|---|---|---|---|
| **YTTranscript** | Free tier; credit packs for heavier use | 1 transcript/day, 2 with a free account | Free account to copy or download | No | Yes | Clean paragraphs; TXT, DOCX, PDF; timestamps on/off |
| **YouTube transcript panel** (computer browser) | Free | Any video with captions | No | No | No | Copy by drag-selecting; short caption lines after Toggle timestamps |
| **YouTube app** (iPhone, Android) | Free | View only | No | No | No | No button to copy or download the whole transcript |
| **Word or Google Docs find and replace** | Included with Word; Google Docs is free | Cleans text you already have | Word license, or a free Google account for Docs | No | n/a | Same text, timestamps deleted |
| **ChatGPT, Claude or Copilot** | Free plans available | Very long transcripts may not fit in one message | Usually | No | n/a | Paragraphs, but check nothing was reworded |
| **yt-dlp** (command line) | Free, open source | No sign-up; you install it | No | No | Yes | SRT, VTT, ASS or LRC subtitle files, all still timed |

*Verified December 2026 against YouTube's current desktop transcript panel, Google's Docs help page, and the yt-dlp documentation. Caption-based methods only work when the video has captions; see [what to do when a YouTube video has no transcript](/youtube-video-no-transcript).*

## Method 1: Download clean text with YTTranscript (fastest)

1. Copy the video's URL from your browser, or tap **Share → Copy link** in the YouTube app.
2. Paste it into [YTTranscript](https://yttranscript.app) and click **Get Transcript Now**.
3. Switch timestamps **off**. The transcript turns into readable paragraphs.
4. Sign in with a free account, then click **Copy**, or download it as **TXT**, **DOCX** or **PDF**.

There's no extension to install, and it works the same in a phone browser. The DOCX opens straight in Word, which is the quickest route if the text is headed into a report or a class assignment; see [YouTube transcript to Word](/youtube-transcript-to-word) or [to Google Docs](/youtube-transcript-to-google-docs).

<div class="cta-box">
  <strong>Try it free:</strong> Paste a YouTube link, turn timestamps off and download clean text as TXT, DOCX or PDF. No extension; 1 free transcript a day, or 2 with a free account. <a href="https://yttranscript.app">→ Try YTTranscript.app</a>
</div>

## Method 2: Hide timestamps in YouTube's own panel (desktop only)

YouTube's built-in transcript is free and needs no account. On a Mac or PC:

1. Open the video in Chrome, Edge, Safari or Firefox and expand the description (**...more**).
2. Click **Show transcript**. The panel opens beside the video.
3. Click the three-dot menu at the top of the panel and choose **Toggle timestamps**.
4. Click at the start of the first line and drag to the end, then press **Ctrl+C** (**Cmd+C** on a Mac).

Two catches. The copied text arrives as short caption fragments, one per line, so you'll still need to join them into sentences. And there's no download button, so on a one-hour lecture or a three-hour hearing, the drag-select is slow. On a phone, the YouTube app shows the transcript but has no way to copy all of it.

## Method 3: Remove timestamps from a transcript you already have

If the timestamps are already in a document, delete them with a pattern search.

**Microsoft Word:** Open **Find and Replace** (Ctrl+H on Windows), click **More**, and tick **Use wildcards**. Search for `[0-9]{1,2}:[0-9]{2}:[0-9]{2}`, leave **Replace with** empty and click **Replace All**. Then do the same for `[0-9]{1,2}:[0-9]{2}`. Run the longer pattern first so hour-long videos don't leave stray digits behind.

**Google Docs:** Open **Edit → Find and replace**, tick **Match using regular expressions**, search for `\d{1,2}:\d{2}(:\d{2})?`, leave the replacement empty and click **Replace all**.

Both patterns also delete times a speaker says out loud, such as "the meeting starts at 9:30", so skim the result.

**An AI assistant:** Paste the text into ChatGPT, Claude or Copilot with: *"Remove all timestamps. Don't change, summarize or drop any words."* It's quick, but assistants sometimes tidy wording or cut a long transcript short, so compare a few passages against the original before you quote from it.

**yt-dlp:** Developers can pull captions with `yt-dlp --skip-download --write-auto-subs --sub-langs en --convert-subs srt <URL>`. It can only convert to SRT, VTT, ASS or LRC, all of which keep timing, so you'll still need a script to strip them. For a handful of videos, Method 1 is faster.

## When to keep the timestamps

Clean text is right for reading, summarizing and repurposing. Keep timestamps when:

- **You're quoting a speaker.** Find the moment, then check the wording against the audio. Auto-captions often mangle names and numbers.
- **You're citing the video in a paper.** APA 7 uses the timestamp where you'd give a page number for a direct quote, e.g. (Smith, 2024, 12:41). More in [how to cite a YouTube video](/how-to-cite-a-youtube-video).
- **You need to search the transcript and jump back to the moment.** See [how to search a YouTube transcript](/how-to-search-a-youtube-transcript).
- **You're making subtitles.** That needs a timed SRT or VTT file; see [YouTube transcripts with timestamps](/youtube-transcript-with-timestamps).

A good habit is to download two copies: one clean for writing, one timestamped for checking quotes.

## Verdict

- **If you want a file with no timestamps** (TXT, DOCX or PDF), use **YTTranscript**, because it has an on/off switch and exports all three, with no extension.
- **If you need one short passage, once, on a computer**, use **YouTube's panel with Toggle timestamps**. It's free, needs no account, and beats any tool for a quick grab.
- **If the transcript is already in Word or Google Docs**, use **find and replace** with the patterns above. It's instant and doesn't risk an AI rewording anything.
- **If you're processing hundreds of videos in a script**, use **yt-dlp** plus a small cleanup step.
- **If the video has no captions**, none of these will work. Use speech recognition such as Whisper (free, on your own computer) instead.

Comparing more tools? See our [best YouTube transcript tools for 2026](/best-youtube-transcript-tools-2026).

## Frequently Asked Questions

**How do I download a YouTube transcript without timestamps?**
Paste the video link into YTTranscript.app, switch timestamps off, sign in with a free account and download the clean text as TXT, DOCX or PDF. The free tier covers 1 transcript a day without an account and 2 a day with a free account. YouTube's own transcript panel can hide timestamps on desktop, but it has no download button.

**Can I copy a YouTube transcript without timestamps from YouTube itself?**
Yes, on a computer. Open the video in a browser, click Show transcript under the description, open the three-dot menu at the top of the transcript panel and choose Toggle timestamps, then drag to select the text and copy it. The text comes out as short caption lines, and the YouTube phone app has no copy-all button.

**What's the best free YouTube transcriber for clean text without timestamps?**
For a video with captions, a caption-based tool such as YTTranscript, because it returns the whole transcript in seconds with a timestamps on/off switch and TXT, DOCX and PDF downloads (1 free a day, 2 with a free account). For a single short passage, YouTube's desktop transcript panel with Toggle timestamps is free and needs no account.

**How do I remove timestamps from a YouTube transcript in Word or Google Docs?**
In Word, open Find and Replace, click More, tick Use wildcards, search for `[0-9]{1,2}:[0-9]{2}:[0-9]{2}` and replace with nothing, then repeat with `[0-9]{1,2}:[0-9]{2}`. In Google Docs, open Edit > Find and replace, tick Match using regular expressions, search for `\d{1,2}:\d{2}(:\d{2})?` and click Replace all.

**How do I transcribe a YouTube video to text free if it has no captions?**
Caption-based tools, YouTube's panel included, can't help because there is no text to copy. Run the audio through speech recognition instead: OpenAI's Whisper is free on your own computer, and TurboScribe's free plan transcribes 3 files a day up to 30 minutes each (verified December 2026). Both can give you plain text without timestamps.

**[→ Download a clean, timestamp-free YouTube transcript with YTTranscript.app](https://yttranscript.app)**
