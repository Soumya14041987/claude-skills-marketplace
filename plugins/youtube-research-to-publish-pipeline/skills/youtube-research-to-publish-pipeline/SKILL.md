---
name: "youtube-research-to-publish-pipeline"
description: "End-to-end AI WITH SOUMYA video pipeline, long-form or Short: keyword research, script, voiceover, render, thumbnail, SEO metadata, upload, LinkedIn drafts."
---

# youtube-research-to-publish-pipeline

Use when Soumya gives a topic (optionally a playlist or episode number) and wants a video made and prepared for publishing. Follow the stages in order. Stop only at the five gates. Full detail: /mnt/project-files/standards/video-pipeline.md. Visual and sync rules: /mnt/project-files/standards/video-visual-standards.md. SEO rules for every video: /mnt/project-files/standards/youtube-seo-checklist.md. Tooling (Remotion template, OpenMontage as reference only): /mnt/project-files/standards/video-tooling.md. LinkedIn drafting: /mnt/project-files/standards/linkedin-pipeline.md. Brand voice: conversational, to the point, never overhyped, no em dashes. Faceless channel, VidIQ voice Eric.

## Gates (ask, then wait)
- G1 Intake: one card. Search-based or browse-based titles, long or Short, which playlist.
- G2 Script and spend: approve the script and the credit estimate.
- G3 Review: video cut and thumbnail. Upload as is, or he refines in Premiere.
- G4 Publish package: exact title, description, tags, thumbnail, playlist, schedule, plus the SEO checklist result. Nothing is uploaded before this yes.
- G5 LinkedIn: approve drafts. Nothing is posted without a yes.

## Stages
0. Check credits (vidiq_balance, free), channel (vidiq_user_channels, free), Composio YouTube and LinkedIn connections.
1. Worth-making check: needs 4 to 5 novel points. Max 3 vidiq_keyword_research calls (5 credits each); find the keyword first, then write around it. Write top 3 titles yourself, main keyword first plus curiosity or emotion; vidiq_score_title on at most 2.
2. Hooks: /intro-hook-writer (125-word intro); /shorts-hook-generator for Shorts. Say the main keywords within the first 30 to 60 seconds, because YouTube transcribes speech.
3. Script in Soumya's style. Fact-check every release, version and command in official docs, and run the commands where possible. Plan one system diagram and one recap comparison card in the cues. Script length must match the length the title promises. Gate G2.
4. Voiceover: vidiq_voiceover_generate, voice Eric, 14 credits per 1,000 characters, 5,000 characters max per call, split at a paragraph break. Poll with vidiq_job_poll. (Offline Kokoro am_michael is the free fallback.)
5. Video: slide timing from speech recognition on the real voiceover (never estimated), build up slides held over 10 s, ffmpeg 1080p. Long 16:9 episodes can render with the Remotion template in /mnt/project-files/templates/remotion-longform/; Shorts 9:16 use Pillow slides in channel palette. Name the final MP4 after the topic keyword in kebab-case (e.g. mcp-ep08-mcp-inspector.mp4).
6. Thumbnail: /thumbnail-ideator concepts, render the chosen one locally (0 credits). Thumbnail text includes a topic keyword and does not repeat the title. vidiq_generate_thumbnail (22 credits) only if asked. Gate G3.
7. Metadata, written by you: title (max 100 chars), description (4 to 5 opening lines with natural keywords and the hook, then series playlist link, repo link when the series has one, chapters with keyword headings from the timeline (first at 0:00, each 10 s or longer, at least 3), 3 hashtags max), tags that match the video only (never random trending tags; low weight), category Education (confirm ID), pinned comment, community post text (posted by hand 6 to 7 hours before publish), Instagram story line. Build an English .srt from the spoken script lines and measured cue timings and upload it as captions. Default publish 4 PM IST = 10:30 UTC; confirm each time because past uploads went out around 9 to 10 AM IST.
8. Gate G4, including the SEO checklist: keyword chosen, file name, title, description, tags, thumbnail text, spoken keywords in the first 60 s, .srt, chapters.
9. Upload through the Composio YouTube toolkit (VidIQ cannot upload): YOUTUBE_LIST_USER_PLAYLISTS, YOUTUBE_MULTIPART_UPLOAD_VIDEO with privacyStatus private, YOUTUBE_UPDATE_THUMBNAIL, YOUTUBE_ADD_VIDEO_TO_PLAYLIST. Schedule with vidiq_update_video (privacyStatus private plus publishAt, 5 credits). Read the video back to confirm. Fallback if staging the file fails: Soumya uploads the MP4 in Studio as Private and sends the link; you do the rest. Never make a video public without his word for that video.
10. LinkedIn drafts, draft only (no Publora or Apify): follow /mnt/project-files/standards/linkedin-pipeline.md, which uses the vendored linkedin-skills (repurposer to rebuild the episode as a native post, post-writer hook formulas, humanizer audit, content-planner for a LinkedIn week per episode). Soumya's rules win over the vendored ones: no em dashes, light varied emojis wanted, main post about 1,300 characters (hard cap 3,000), one closing question (never open on a question), link and repo link in the first comment, no invented numbers. Plus variants for AWS Community Builders, CNCF Kolkata, AAIF Kolkata, a WhatsApp message, an X post. Save as drafts and say what the humanizer changed. Gate G5.
11. After publish: day 3 and day 7, run /report-card on a YouTube Studio Content CSV export (Advanced, last 28 days). Old videos: apply the same SEO steps except the file name, starting with new or average videos; do not make big changes to videos that already perform well.

## Credit rules
Typical long video about 85 to 100 VidIQ credits (keyword research 15, title scoring 10, voiceover about 56, schedule 5). Typical Short about 20. Show the projected total at G2. Stop and ask before any step that takes one video past 120. Never run outliers, similar videos, trending or many keyword calls inside a video run.

## Be honest about
What was timed from the voiceover versus placeholder, anything not tested (file staging, publishAt via Composio, LinkedIn drafts, Shorts template), what each step cost, and that the SEO and LinkedIn reach numbers are vendor or one creator's own data (tags and file names have no proof behind them).