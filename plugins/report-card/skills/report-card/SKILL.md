---
name: "report-card"
description: "Generates a visual, dark-mode report card from a YouTube Studio Content-table CSV export (Advanced mode, last 28 days), split into Shorts and long-form and rolled up by playlist. Use when the user uploads a YouTube analytics CSV or asks how the channel or a playlist is doing. Covers 6 fixed sections plus a playlist rollup. Always produce the full HTML report card, not only a text summary. Customized for the AI WITH SOUMYA channel."
---

# Channel Report Card (AI WITH SOUMYA)

Turns a YouTube Studio Advanced "Content" CSV export (last 28 days) into a six-section HTML report card with a playlist rollup. The channel publishes long-form videos and Shorts together, and every video belongs to a playlist, so the report must separate formats and group by playlist.

## Channel context

- Header: "AI WITH SOUMYA". Use the channel name from the CSV if one is present.
- Niche: GenAI, agentic AI, MCP, agent frameworks, AWS (Bedrock, AgentCore), Kubernetes and EKS, AIOps, DevSecOps.
- Playlists: MCP: Zero to Hero, AI Agents: Zero to Hero, LangGraph: Zero to Hero, CrewAI: Zero to Hero, and later Bedrock AgentCore, Kubernetes with EKS, DevSecOps with Harness. Match each video to a playlist by its title or tags. Videos that match none go under Unassigned.
- Coaching text: direct and specific. No hype. No em dashes.
- Visual system: the default design system below already matches the channel's black, green, and white brand.
- If no CSV is uploaded, do not stop. Use VidIQ data (user videos with videoType, channel stats, traffic sources) as the input, and state in the header that the source was VidIQ, not Studio.

## Step 1: Run the analysis

Run `python3 scripts/analyze_channel.py <path-to-csv>`. Pass `--as-of YYYY-MM-DD` if the export is old.

## Step 1b: Split by format (mandatory)

Before ranking anything, split cleaned_videos into two groups:
- Short: the export marks it as a Short, or its duration is 60 seconds or less.
- Long-form: everything else.

Run Sections 1, 3, 4, and 5 on each group when it has at least 3 videos. If a group has fewer than 3, show its figures but no ranking, and say so. Section 4 (length buckets) uses long-form only.

Shorts and long-form CTR and views-per-subscriber are not comparable, so never average them together. Show the two totals side by side in the header.

## Step 1c: Playlist rollup

For each playlist, show: video count (Shorts and long-form separately), total views, subscribers gained, and the share of views that came from playlist or related-video traffic. Sort by total views. A playlist with fewer than 3 videos is marked early and not ranked.

## Step 2: Video ideas for more views (needs judgment)

Look at which topics pulled views, not only which title is newest. Weight topics older than 4 weeks, or with a strong views-per-subscriber ratio.

Propose 5 ideas, each tagged with its playlist and format:
- Right altitude: "MCP" or "agent memory" is the right level. "One JSON field in MCP's transport layer" is too narrow.
- Mass appeal: frame by a problem an engineer recognizes ("your agent calls the wrong tool", "your rollout broke production"), not by jargon alone.
- The title does the clicking: curiosity, a stake, or a credibility number. Mark each idea as search-based or browse-based.
- At least 2 ideas should work as Shorts cut-downs of an existing long-form topic, linking to its playlist.

## Step 3: Title format classifier (needs judgment)

Sort every title into 4-5 formats based on what actually drives the click:
- Curiosity ("The real reason...")
- Authority or tutorial ("What is X?", "Build your first X")
- Fear or warning (production failure framing)
- Outcome ("Get X working in...")
- Listicle (a counted list)

For each format, compute average views and video count. Mark any format with fewer than 3 videos as inconclusive.

## Step 4: Build the report card

Keep the existing design system (background #0a0a0a, card #151515 with #262626 border, green #4ADE80 accents, white body text, muted #9CA3AF labels, soft red #FB7185 used only in Section 1) and the six section cards. Changes:
- Header: two hero stat rows, one for Long-form and one for Shorts, each with Total Views, Avg CTR, Subscribers Gained, Videos Analyzed.
- Add a Playlist Rollup card after the header, from Step 1c.
- Sections 1, 3, and 5 show Shorts and long-form as separate lists.
- Section 4 shows long-form only.

Save as one self-contained HTML file and present it.

## After generating

Call out in two or three lines: the strongest playlist, the strongest topic, the weakest format bucket, one Short-to-playlist link to act on, and any section that is inconclusive. Do not pad sparse sections.