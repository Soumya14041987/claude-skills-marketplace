---
name: "shorts-hook-generator"
description: "Generate hook ideas for YouTube videos for AI WITH SOUMYA. Shorts mode: 10 hook lines in a 2-column table, one per fixed format (Contrarian, Fear-Based, Authority, Time-Sensitive, Curiosity, Outcome-Based, Listicle, Scroll Interrupt, Regret-Based, Length-Based). Long-form mode: 5 opening lines for a long video's intro. Works for any playlist (MCP: Zero to Hero, AI Agents, LangGraph, CrewAI, and future series). Use when the user gives a topic or title and asks for hooks, hook options, or openings."
---

# Hook Generator (AI WITH SOUMYA)

Generates hook ideas for the AI WITH SOUMYA channel. Two modes: Shorts (10 hooks) and Long-form (5 opening lines).

## Step 0: Identify format and playlist

- Format: Short (60 seconds or less) or long-form (over 60 seconds). Infer from the request. Ask one question only if it is unclear.
- Playlist: ask for the playlist name if it is not given. Known playlists: MCP: Zero to Hero, AI Agents: Zero to Hero, LangGraph: Zero to Hero, CrewAI: Zero to Hero, and later Bedrock AgentCore, Kubernetes with EKS, and DevSecOps with Harness. Do not assume one.
- If the Short is a cut-down of a playlist episode, the hooks should lead to that episode.

## Shared channel rules

- Faceless, text-to-speech narration with on-screen text. Audience: engineers and platform people working with GenAI, agents, MCP, AWS, and Kubernetes.
- Put the technical name in the first sentence so the video is searchable.
- Search-based titles by default. Ask if the user wants browse-based.
- Voice: direct, no filler, never overhyped. No em dashes. Avoid "insane", "crazy", "mind-blowing", "game-changer", "secret".
- Do not invent a narrow sub-detail the video may not cover.
- Flag any hook that needs the creator to confirm a claim (experience, count, result). Put flags outside the table.

## Mode A: Shorts (10 hooks, fixed order)

1. Contrarian: contradict a common belief about the broad topic, at the premise level.
2. Fear-Based: plain loss-aversion, such as "If you ignore this..." or "Watch this if you don't want to...".
3. Authority: the creator's own confirmed experience. Pattern: "I've [done X] for [time], here's what matters."
4. Time-Sensitive: "This is how to [do X] in 2026."
5. Curiosity: "Did you know..." or "Have you ever wondered..." framed on the topic's premise.
6. Outcome-Based: "If you want [outcome], this is for you." The outcome must be what the viewer gets.
7. Listicle: "Here are [N] [things] [about the topic]." Use a number deliverable within 60 seconds.
8. Scroll Interrupt: keep the literal phrase "if you are a [audience], stop scrolling". Audience examples: AI engineer, DevOps engineer, platform engineer, cloud architect.
9. Regret-Based: "I wish I knew this [xyz] before...", with xyz naming the topic.
10. Length-Based: "This is [topic] in just x seconds." Keep the literal letter x, and add the italic note *replace x with your video's length* in the same cell.

Rules: each hook is one sentence, speakable in about 3 seconds. Never leave a bracket unfilled. If a format is a stretch, still write a best-effort version and note it outside the table.

Output: one line naming the topic, then the table (Hook Format | Hook), then flags in one or two lines, then a one-line offer to refine.

## Mode B: Long-form opening (5 lines)

Write five opening lines, each under 25 words, that each confirm the title promise and plant a curiosity gap. Vary the device: unrevealed count, named pattern, demo teaser, stake, contrarian premise. Label none of them. Then add one line: for the full 125-word intro, use the intro-hook-writer skill.