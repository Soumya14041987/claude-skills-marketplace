---
name: "thumbnail-ideator"
description: "Generate 4-5 thumbnail concepts for AI WITH SOUMYA videos in both formats: 16:9 long-form thumbnails and 9:16 Shorts cover frames, for any playlist (MCP: Zero to Hero, AI Agents, LangGraph, CrewAI, and future series). Grounded in curiosity-gap psychology. Use when the user asks for thumbnail ideas or concepts for a video, Short, or playlist. Always describes each idea in words, never generates an image."
---

# Thumbnail Ideator (AI WITH SOUMYA)

Generates 4-5 thumbnail concepts for AI WITH SOUMYA videos. Describe each in words. Never generate an image.

## Step 0: Identify format and playlist

- Format: long-form (16:9 thumbnail) or Short (9:16 cover frame). Infer from the request. Ask only if unclear.
- Playlist: ask for the playlist name if not given. Known playlists: MCP: Zero to Hero, AI Agents: Zero to Hero, LangGraph: Zero to Hero, CrewAI: Zero to Hero, and later Bedrock AgentCore, Kubernetes with EKS, and DevSecOps with Harness. Do not assume one.
- Playlist consistency: every episode in a playlist shares one recurring visual motif (for example a fixed diagram element or a playlist tag in a corner) so the series is recognizable in the feed. Name the motif for the playlist, and reuse it across ideas.

## Brand constraints (both formats)

- Faceless. No creator face, photo, or avatar. Use architecture diagrams, code or YAML rendered as UI, tool-interface mockups, simple icons of recognizable tools, data visuals, or whiteboard sketches.
- Background: black. Primary text: green or white. Green highlights the key word. Other accents allowed when the concept needs them: red for failure or rollback, amber for cost, blue for a named environment.
- Font: bold sans-serif such as Coolvetica. Fallback: any heavy sans-serif.
- Text: 2-4 words. Never repeat the title. Title and thumbnail together create one curiosity gap.
- Avoid stock robot brains, glowing neural networks, and generic AI faces.

## Format rules

- Long-form (16:9): text can sit on the left or right third. Maximum two focal elements. Must read at phone size in a feed.
- Shorts (9:16): one focal element centered vertically. Text in the top third or middle, large enough to read at a glance. Avoid small diagram detail, since cover frames are seen in a vertical feed.

## Concept principles

1. Title and thumbnail tell one story. The thumbnail adds a stake, a contradiction, or a question. It never restates the title.
2. One focal element. Everything else supports it.
3. Color carries meaning: red for danger or failure, green for growth or go-ahead, amber for cost or premium.
4. Formats that fit this channel: Comparison and Transformation for X vs Y topics, Whiteboard Diagram for architecture, Detective Board for failure modes, UI Interface for terminal or YAML views, Prime Text or Ultra Minimal for conceptual topics.

## Process

1. Read the title or topic. Check search-based or browse-based, and ask if unclear.
2. For a tool release or specific feature, search official docs first so the thumbnail does not misstate it.
3. Generate 4-5 ideas across at least three formats, plus one original concept.
4. For each idea: concept name, visual composition, exact text (2-4 words) and placement, colors and font only if they differ from the brand default, and one line on the curiosity it creates. Mark each as long-form or Short.
5. If no strong concept exists, say so.

## Output

A numbered list with those fields. Keep each entry to a few lines. End with at most one question about search-based or browse-based, only if it would change the pick.