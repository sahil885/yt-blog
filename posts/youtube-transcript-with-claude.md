---
title: "Can Claude Watch YouTube Videos? Use a Transcript (2026)"
seoTitle: "Can Claude Watch YouTube Videos? (2026 Guide)"
description: "Claude can't watch YouTube videos or reliably read one from a link. Here's what Claude can do with a YouTube URL, and the free transcript method that works."
date: "2026-05-25"
author: "YTTranscript Team"
category: "AI Tools"
readingTime: "7 min read"
keywords:
  - youtube transcript with claude
  - can claude watch youtube videos
  - claude summarize youtube video
  - claude ai youtube transcript
  - feed youtube transcript to claude
  - free youtube transcriber
faqItems:
  - question: "Can Claude watch YouTube videos?"
    answer: "No. Claude can't play a video or listen to its audio, and video files aren't a supported upload type. With web search on, a pasted YouTube link usually gives Claude only the page's title and description, so copy the transcript and paste the text instead."
  - question: "How do I summarize a YouTube video with Claude?"
    answer: "Paste the YouTube link into YTTranscript.app, sign in with a free account and click Copy, then paste the text into Claude with an instruction such as 'Summarize this video in 7 bullet points.' Claude then works from every word that was said."
  - question: "Is there a free YouTube transcriber I can use with Claude?"
    answer: "Yes. YouTube's own Show transcript panel is free on videos with captions. YTTranscript gives 1 free transcript a day without an account, and 2 a day with a free account, which also lets you copy or download it as TXT, DOCX or PDF."
  - question: "How do I download a YouTube transcript without timestamps for Claude?"
    answer: "In YTTranscript, switch timestamps off before you copy or download, and you get clean paragraphs that use fewer tokens. Keep timestamps on if you want Claude to point you to the moment in the video where something was said."
  - question: "Can Claude handle the transcript of a long YouTube video?"
    answer: "Yes. An hour of speech is roughly 9,000 to 10,000 words, which fits comfortably in Claude's context window; Anthropic lists up to 1 million tokens for recent models on paid plans. For multi-hour videos, paste the transcript in one message and ask your questions in follow-ups."
---

**Claude can't watch YouTube videos. It can't play video or audio, video files aren't a supported upload, and a pasted YouTube link usually gives Claude only the page's title and description, not what was said. To use Claude with a YouTube video, copy the transcript from [YTTranscript](https://yttranscript.app) or YouTube's Show transcript panel and paste the text into Claude.** Once the transcript is in the chat, Claude can summarize it, answer questions, pull exact quotes and turn it into notes or an article.

*Last updated: November 30, 2026. Claude behavior verified November 2026.*

## What Claude can and can't do with a YouTube link (November 2026)

Claude reads text and images. What you get from a YouTube video depends on how you bring it in.

| What you give Claude | What Claude sees | Good enough for a summary? |
|---|---|---|
| **A YouTube link** (web search on) | Usually the title, description and other web results, not the spoken words | No: the answer can sound right but miss what was actually said |
| **A video file** | Not supported: Claude's uploads are documents (PDF, DOCX, TXT and others) and images | No |
| **A screenshot of the video** | One frame of on-screen text | Only for that frame |
| **Claude in Chrome** (browser extension) | The page you have open, read by an agent | Slower than pasting; still depends on text on the page |
| **The pasted transcript** | Every word, in order | Yes, for any video with captions |

*Verified November 2026 against Anthropic's help articles on web search and file uploads. Anthropic doesn't document any way for Claude to watch video, and features change, so behavior may shift.*

Web search does let Claude fetch the content of a web page from a URL you give it. A YouTube watch page, though, is a video player: the spoken words aren't part of the page text Claude gets. That's why a "summary" from a link alone is often built from the description.

Videos without captions can't be read this way at all. For those, see [what to do when a YouTube video has no transcript](/youtube-video-no-transcript).

## Step 1: Get the transcript

Go to [YTTranscript](https://yttranscript.app), paste the YouTube URL and click **Get Transcript Now**. The full transcript appears in seconds. Sign in with a free account and click **Copy**.

- **Timestamps off** gives clean paragraphs and uses fewer tokens: the best choice for summaries and articles. Our guide to a [YouTube transcript without timestamps](/youtube-transcript-without-timestamps) shows the options.
- **Timestamps on** lets Claude tell you where in the video something was said.

No extension is needed, and it works on your phone. The free tier is 1 transcript a day without an account and 2 a day with a free account; credit packs cover heavier use.

<div class="cta-box">
  <strong>Try it free:</strong> Get the full transcript of any YouTube video with captions in seconds, then paste it straight into Claude. Free account to copy; no extension. <a href="https://yttranscript.app">→ Try YTTranscript.app</a>
</div>

If you'd rather not use a tool, YouTube's own **Show transcript** panel (under the video description on desktop) lets you select and copy the text, timestamps included. It's fine for one short video and tedious for long ones.

## Step 2: Paste it into Claude with a clear prompt

Open [claude.ai](https://claude.ai) or the Claude app and start a new chat. Paste the transcript and put your instruction in the same message, or tell Claude what the video is first:

> "Here is the transcript of a YouTube interview with a founder about early-stage fundraising. Summarize the 5 most important points: [paste transcript]"

> "Turn this lecture transcript into study notes with headings, key terms in bold and 10 quiz questions at the end: [paste transcript]"

> "List every recommendation and action item the speaker gives, with a short quote for each: [paste transcript]"

> "Using this transcript as the only source, write a 900-word blog post with three H2 sections. Don't add facts that aren't in the transcript: [paste transcript]"

For very long transcripts, paste the text first with "Read this and confirm when you're ready," then ask your questions one at a time.

## Step 3: Ask follow-ups and check the quotes

Because Claude has the whole text, follow-ups stay grounded: *"What did the speaker say about pricing?"*, *"Expand point 3,"* or *"Rewrite this as a LinkedIn post."* When accuracy matters, ask Claude to **quote the exact lines** behind each point, then check them against the transcript. Turning a talk into an article? Our [YouTube video to blog post guide](/youtube-video-to-blog-post) has the full workflow.

## Claude vs other AI assistants for YouTube videos

| AI assistant | Reads a YouTube video from the link? | Best approach |
|---|---|---|
| Claude | No (title and description at most) | Paste the transcript |
| [ChatGPT](/youtube-transcript-for-chatgpt) | Often summarizes from a link; won't give the full transcript | Paste the transcript for long videos and exact quotes |
| [ChatGPT Chrome extension](/youtube-transcript-with-chatgpt-chrome-extension) | Yes, for a video open in your browser, when captions exist | Side chat for quick questions; paste the transcript for the full text |
| [Copilot in Edge](/youtube-transcript-with-copilot) | Yes, for a video open in Edge | Sidebar for short videos; paste the transcript elsewhere |
| [Gemini](/youtube-transcript-with-gemini) | Yes, for many public videos | Link works; paste the transcript for long videos |

*Verified November 2026.* Whichever assistant you use, having the transcript as text means you can switch between them without extracting it again.

## Verdict: what to use

- **If you want Claude to summarize or analyze a video,** paste the transcript from YTTranscript, because a link alone doesn't give Claude what was said.
- **If it's one short video and you're on a desktop,** YouTube's Show transcript panel is free and good enough; copy it and paste it into Claude.
- **If you need the transcript as a file,** download it from YTTranscript as TXT, DOCX or PDF; Claude won't produce a file of a video it can't hear.
- **If you'd rather ask questions while watching,** Gemini, Copilot in Edge or the ChatGPT Chrome extension read some videos directly, though a pasted transcript is still more complete for long videos.
- **If the video has no captions,** no caption-based method works; use an audio transcription tool such as Whisper.

For a wider look at extraction tools, see the [best YouTube transcript tools for 2026](/best-youtube-transcript-tools-2026).

## Frequently Asked Questions

**Can Claude watch YouTube videos?**
No. Claude can't play a video or listen to its audio, and video files aren't a supported upload type. With web search on, a pasted YouTube link usually gives Claude only the page's title and description, so copy the transcript and paste the text instead.

**How do I summarize a YouTube video with Claude?**
Paste the YouTube link into YTTranscript.app, sign in with a free account and click Copy, then paste the text into Claude with an instruction such as "Summarize this video in 7 bullet points." Claude then works from every word that was said.

**Is there a free YouTube transcriber I can use with Claude?**
Yes. YouTube's own Show transcript panel is free on videos with captions. YTTranscript gives 1 free transcript a day without an account, and 2 a day with a free account, which also lets you copy or download it as TXT, DOCX or PDF.

**How do I download a YouTube transcript without timestamps for Claude?**
In YTTranscript, switch timestamps off before you copy or download, and you get clean paragraphs that use fewer tokens. Keep timestamps on if you want Claude to point you to the moment in the video where something was said.

**Can Claude handle the transcript of a long YouTube video?**
Yes. An hour of speech is roughly 9,000 to 10,000 words, which fits comfortably in Claude's context window; Anthropic lists up to 1 million tokens for recent models on paid plans. For multi-hour videos, paste the transcript in one message and ask your questions in follow-ups. See [how to transcribe a long YouTube video](/how-to-transcribe-a-long-youtube-video) for more.

**[Get any YouTube transcript free at YTTranscript.app, then paste it into Claude →](https://yttranscript.app)**
