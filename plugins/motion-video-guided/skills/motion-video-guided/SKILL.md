---
name: "motion-video-guided"
description: "Guided multi-stage pipeline for AI WITH SOUMYA motion-graphics videos: choice questions at each stage, saved progress, approval gates. Use /motion-video-guided with a topic, or resume."
---

# Guided motion video pipeline (AI WITH SOUMYA)

Run as `/motion-video-guided TOPIC`, `/motion-video-guided` (it asks), or `/motion-video-guided resume`. Works the same in the Claude Code CLI and the Claude Code app.

## How to run this skill (follow exactly)
- ELICIT with the AskUserQuestion tool at every stage marked ASK. Give 2-4 options, put the recommended option first with "(Recommended)", and one line of consequence per option. Never assume an answer. If AskUserQuestion is unavailable, print a numbered list and wait for a number.
- One stage at a time. After each stage print: a 3-line result, the file saved, and "Next stage: NAME". Do not start the next stage before the user chooses Continue, Change something, or Stop.
- STATE: keep `runs/SLUG/state.md` (stage reached, every choice made, files, open VERIFY items). On `resume`, read it, show the stage list with done/not done, and continue at the first open stage.
- Report faithfully: if a tool fails (VidIQ, TTS, render), say what failed and what stays unverified. Never claim "no one covers this" without evidence.
- Publish, upload, schedule or post NOTHING. Hand off files only.

## Standing rules (always apply)
- MOTION GRAPHICS ONLY (HyperFrames HTML/CSS/SVG with GSAP loaded locally; Remotion only for React scenes). No stock or filmed footage, talking head, AI video, full-frame photos. Framed screenshots only inside a motion layout, credited on screen. Face only on thumbnails.
- Model: Sonnet 5.5 default, Opus 5 only if asked, never Opus 5.5, max effort, same for sub-agents.
- Voice: first-person practitioner, plain English, concrete, no hype words. Deepgram aura-2-orion-en (US male, 24 kHz, one clip per caption cue, key from DEEPGRAM_API_KEY, never printed); Kokoro am_michael speed 1.05 only if Deepgram is unreachable, and say so.
- Every video says "build and deploy modern, real-world AI Agents using Amazon Bedrock AgentCore" (no Kagent or Kubernetes in that line), opens by explaining what the topic is and why it is popular, and ends spoken with "Follow me on YouTube, LinkedIn, Medium, X and AWS Builder Center for more."
- Accent by topic: Cloud/AWS #FF9900, Kubernetes #326CE5, GenAI/Agentic #8B5CF6, DevOps #22C55E; background #0B1020; no progress bar, timer, watermark, emoji icons or third-party mascots.
- End card (last 4s): YouTube https://www.youtube.com/@soumyadipchatterjee2267, LinkedIn https://www.linkedin.com/in/aiops-genai-developer, Medium https://medium.com/@soumya14041987, X https://x.com/AIWithSoumya, AWS Builder Center https://builder.aws.com/
- Mark anything unverified "VERIFY BEFORE PUBLISHING". Leave out vendor claims, unverifiable numbers, founder names, quotes.
- Run the security-audit skill before running any third-party repo, script or MCP server.

## Stage 0: Setup check and guide (ASK)
Check and report: ffmpeg, Node 22+, Python 3, HyperFrames, Archify skill, VidIQ connector, DEEPGRAM_API_KEY present (never print it), git repo MCP-Zero-to-Hero. Show the missing items with the exact fix commands. Then ASK "Where are you running?" Options: CLI (terminal), Claude Code app, Not sure. Print the matching walkthrough:
CLI: 1) `cd` into the repo, run `claude`. 2) Type `/motion-video-guided your topic`. 3) Answer each question with arrow keys and Enter. 4) Say "resume" any time to continue.
App: 1) Open the repo folder in the app. 2) Type `/motion-video-guided your topic` in the prompt box. 3) Click an option on each question card. 4) Reopen the session and type `/motion-video-guided resume` to continue.
Install once (both): save this skill as `~/.claude/skills/motion-video-guided/SKILL.md`; for LinkedIn, `/plugin marketplace add sergebulaev/linkedin-skills` then `/plugin install linkedin-skills@linkedin-skills`.

## Stage 1: Brief (ASK, four questions in one go)
1) Format: Short 1080x1920 30-59s (Recommended for a single idea) / Episode 1920x1080 about 4-10 min / Both (Short as teaser). 2) Topic source: I type it / pick from the topic bank / next MCP Zero to Hero episode. 3) Audience level: beginner / intermediate / advanced / beginner to advanced (episodes only). 4) Running example: one real AI agent through the whole video (Recommended) / tool demo only / architecture only. Check shorts/ and episodes/ for overlap and report it. Save brief to state.md.

## Stage 2: Research and angle (ASK)
Web search; verify versions, limits, behavior; list disagreeing sources. VidIQ: Short = 3 angles few Shorts cover; Episode = max 3 keyword calls. Present 3 angle options, each with VidIQ numbers (volume, competition) and the accuracy risk, recommended first. ASK which angle. Save research.md with source links and the VERIFY list. Episodes: run every command and code file, save run-output.txt with versions.

## Stage 3: Hook and opening (ASK)
Offer 3 hooks in the "no one explains this" style (max 5 caps words, first 2s, plus the voiceover line), different formats (contrarian, curiosity, outcome). ASK which. Episodes: EPISODE N title card (about 3s, silent) first. Keywords spoken in the first 30-60s.

## Stage 4: Script and scene cards (ASK) and GATE 1
About 2.5 words/s, one idea per scene. Short: hook 0-2s, problem 2-10s, walkthrough 10-40s (max 3 beats), result 40-55s, close 55-59s. Episode: hook, intro, what it is, prerequisites, steps, check, fixes, safety, recap, repo, next, close; every repo code file shown (max 6 lines per terminal scene). Scene cards, one code block each, no blank field: id / type / start-end (s and frames at 30fps) / style; VO beat; hero; entrance (effect, ease, frames); hold; emphasis; exit and transition; type spec (max 2 sizes); colours; audio. Types: kinetic-type, animated-diagram, terminal-typing, comparison, chart-countup, ui-frame, icon-sequence, end-card, code-page. Something changes at least every 2s (Short) or 4s (episode). Add sync map and captions spec (max 6 words per line, 3 lines, accent word on timestamp). ASK: Approve and render / Change length or depth / Change hook or angle / Stop here. Short: gate is automatic after showing the scene-card table unless the user asked for a gate. Episode: always stop at this gate.

## Stage 5: Voice and render (ASK)
ASK voice: Deepgram orion (Recommended) / Kokoro fallback / script only, no audio. ASK output: full render / first 20 seconds preview (Recommended before a long render) / scene stills only. Diagrams: Archify skill, dark theme, layers (purple control, green capability, grey-navy data/infra, amber gate, red retry), nodes enter by layer, arrows draw with stroke-dashoffset, caption pill last, animated SVG, never flat images. AWS service diagrams: official AWS docs diagram only if fetchable and licence allows, else our own drawing labelled as such, listed in VERIFY. Motion: GSAP paused timeline (window.__timelines); nothing pops; eases entrance expo.out or power3.out, exit power2.in, emphasis back.out(1.4), drawing power2.inOut, ambient sine.inOut; transitions only push, scale-through, accent-bar wipe, mask reveal, match-cut (max 2 uses each; no spin, cube, glitch, page-curl, default crossfade). Name files SLUG-short-v01.mp4 or EPISODE-SLUG-v01.mp4, never overwrite (v02, v03). ffmpeg H.264, AAC, loudnorm -14 LUFS.

## Stage 6: Motion QA (ASK)
Contact sheet per scene (start, middle, end), ffmpeg freezedetect (n=0.003:d=1), asset manifest with credits, highlights within 2 frames, allowed transitions only, loudnorm check. Report pass/fail per check and a human-check list. ASK: Fix and re-render as next version / Accept / Show me the failing frames.

## Stage 7: Metadata and thumbnail (ASK)
Score at least 3 titles with VidIQ (keyword first, under 60 chars; show a longer one too if it scores higher). ASK title from the scored options. Short: 2-line description (keyword and #Shorts line 1), Follow block, 10 tags, 3 hashtags, name the cover frame. Episode: description (keyword and hook in first 4-5 lines, repo, series, chapters, commands, follow links, max 3 hashtags), chapters.json (first at 0:00, at least 3, each 10s+), 10-12 matching tags, pinned comment, category, playlist, English .srt, publish time (default 4 PM IST, confirm the day). Thumbnail ASK: 3 concepts described in words (Soumya's face pointing at one key visual, max 4-5 bold words, keyword not repeating the title) / skip / I upload my own. Generate and score only after the user picks.

## Stage 8: LinkedIn draft (ASK)
Uses the sergebulaev/linkedin-skills plugin (repurposer with the script and tested output as source, post-writer, humanizer audit). Never run its publish step. ASK goal: comments (Recommended) / saves / reposts / likes. ASK hook formula: offer 3 fitting options with one-line examples (number-first F7, contrarian with receipts F10, self-proving F5 are common). Rules, Soumya's win: no em dashes, light varied emojis, about 1,300 characters (cap 3,000), number-first hook inside 210 characters, never open on a question, one question at the close, link and repo in the FIRST COMMENT, only tested numbers, no hype words. Deliver as a copy-paste card with first comment and pre-post checks.

## Stage 9: Handoff
List every file with path, the open VERIFY items, what was not tested, and what Soumya must do (upload, schedule, post). Update state.md to done. Output locations: Short shorts/TOPIC-SLUG/; Episode episodes/EPISODE-SLUG/ (episode .md, MP4, description.txt, chapters.json, .srt, publish-package.md, notes.md, thumbnails/, source/) and code in the repo folder EpN-SLUG/ (notes.md, code, run-output.txt), pushed only on the working branch. Never publish, upload or schedule.