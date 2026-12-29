# 🧩 AI WITH SOUMYA · Claude Skills Marketplace

A public [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces) with the Agent Skills I use to run the **AI WITH SOUMYA** channel and my technical writing: video pipelines, hooks, thumbnails, analytics, blogs and meetup decks.

Every plugin here is MIT licensed. 🛡️ No plugin ships keys or tokens: skills that call an API (for example Deepgram) read the key from an environment variable only.

## ⚡ Install

In Claude Code:

```bash
/plugin marketplace add Soumya14041987/claude-skills-marketplace
/plugin install report-card@ai-with-soumya
```

Or from your terminal:

```bash
claude plugin marketplace add Soumya14041987/claude-skills-marketplace
claude plugin install agentic-blog-architect@ai-with-soumya
```

Update later with `/plugin marketplace update ai-with-soumya`.

## 📦 Plugins

| Plugin | What it does | Install |
|---|---|---|
| 🎬 `motion-video-guided` | Guided, multi-stage motion-graphics video pipeline with choice questions, saved progress and approval gates | `/plugin install motion-video-guided@ai-with-soumya` |
| 🎙️ `deepgram-voiceover` | Voiceover with Deepgram text-to-speech (UK, US or Indian accent), one clip per script line with measured timings | `/plugin install deepgram-voiceover@ai-with-soumya` |
| 🚀 `youtube-research-to-publish-pipeline` | Keyword research → script → voiceover → render → thumbnail → SEO metadata → upload → LinkedIn drafts | `/plugin install youtube-research-to-publish-pipeline@ai-with-soumya` |
| 📺 `youtube-episode` | Full episode run for one topic: research, titles, hooks, script, voice, video, thumbnail, metadata | `/plugin install youtube-episode@ai-with-soumya` |
| 🪝 `shorts-hook-generator` | 10 Shorts hooks across fixed formats, or 5 long-form openings | `/plugin install shorts-hook-generator@ai-with-soumya` |
| 🖼️ `thumbnail-ideator` | 4–5 thumbnail concepts for 16:9 long-form and 9:16 Shorts covers | `/plugin install thumbnail-ideator@ai-with-soumya` |
| 🎯 `intro-hook-writer` | 30–40 second long-form intro or a one-line Shorts hook | `/plugin install intro-hook-writer@ai-with-soumya` |
| 📊 `report-card` | Dark-mode channel report card from a YouTube Studio CSV export | `/plugin install report-card@ai-with-soumya` |
| ✍️ `agentic-blog-architect` | Research-grounded technical blogs on Agentic AI, AWS and CNCF tools for Medium, Builder Center, DEV.to, Hashnode | `/plugin install agentic-blog-architect@ai-with-soumya` |
| 🗂️ `deck-architect-marp` | Technical meetup decks in Marp Markdown for CNCF, AWS Community and Agentic AI talks | `/plugin install deck-architect-marp@ai-with-soumya` |
| 🎥 `youtube-video-generator` | Topic or URL in, full YouTube episode out ([repo](https://github.com/Soumya14041987/youtube-video-generator)) | `/plugin install youtube-video-generator@ai-with-soumya` |
| 📑 `deck-architect` | Editable PPTX/PDF decks with themes and architecture diagrams ([repo](https://github.com/Soumya14041987/claude-deck-architect)) | `/plugin install deck-architect@ai-with-soumya` |

## 🧱 Layout

```
.claude-plugin/marketplace.json      # the catalog Claude Code reads
plugins/<name>/.claude-plugin/plugin.json
plugins/<name>/skills/<name>/SKILL.md
```

Want just the skill in Claude.ai or the Claude desktop app? Zip a `plugins/<name>/skills/<name>` folder and upload it under **Settings → Capabilities → Skills**.

## 📝 Notes

- Several skills are tuned for the AI WITH SOUMYA channel (voice, playlists, end cards). Fork and change the channel details in the `SKILL.md` to make them yours.
- Some video skills expect helper scripts (the motion-video-guided engine) or a Remotion template in your workspace. They say so at the step that needs them.
- Skills never publish anything on their own: uploads and LinkedIn posts stay drafts until you approve them.

## 🤝 Follow along

[YouTube](https://www.youtube.com/@soumyadipchatterjee2267) · [LinkedIn](https://www.linkedin.com/in/aiops-genai-developer) · [Medium](https://medium.com/@soumya14041987) · [X](https://x.com/AIWithSoumya)

## 📄 License

[MIT](LICENSE) © 2026 Soumyadip Chatterjee
