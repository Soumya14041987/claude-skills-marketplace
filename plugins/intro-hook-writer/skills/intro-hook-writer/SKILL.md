---
name: "intro-hook-writer"
description: "Write the opening of a YouTube video for AI WITH SOUMYA: a 30-40 second long-form intro (about 125 words) or a one-line Shorts hook, for any playlist (MCP: Zero to Hero, AI Agents: Zero to Hero, LangGraph, CrewAI, and future series). Use when the user gives a video topic or title and asks for an intro, hook, opening, or how to start a video, long-form or Short."
---

# Intro Hook Writer (AI WITH SOUMYA)

Writes the opening of a video for the AI WITH SOUMYA channel. Two modes: Long-form intro and Shorts hook.

## Step 0: Identify format and playlist

- Format: Long-form (over 60 seconds) or Short (60 seconds or less). Infer from the request. Ask one question only if it is unclear.
- Playlist: ask for the playlist name if it is not given. Known playlists: MCP: Zero to Hero (15-episode series), AI Agents: Zero to Hero (7 episodes), LangGraph: Zero to Hero, CrewAI: Zero to Hero, and later Bedrock AgentCore, Kubernetes with EKS, and DevSecOps with Harness. Use the playlist the user names. Do not assume one.
- For an episode, mention the episode number only when it helps the opening.

## Shared channel rules (both modes)

- Language: English.
- Faceless: narration is text-to-speech with diagrams and on-screen text. Never write lines that need the viewer to see the presenter.
- Voice: conversational, like a friend giving real advice, with the authority of someone who builds these systems. Direct. No filler. Never exaggerate, overhype, or sound excited. No em dashes.
- Audience: engineers, architects, and DevOps or platform people building with GenAI, agents, MCP, AWS (Bedrock, AgentCore), Kubernetes, and EKS. Do not explain basics such as what an LLM is.
- Facts: search the web before writing any claim about a release, version, pricing, quota, benchmark, or AWS feature. Verify against official docs, release notes, or the GitHub repo.
- Differentiator: use only experience the creator confirms in this conversation. Known background: Sr GenAI Developer at EPAM Systems, builds agentic systems on AWS Bedrock and AgentCore, runs Kagent on EKS, CNCF speaker. Never invent results, numbers, or production claims.

## Mode A: Long-form intro (30-40 seconds, about 125 words)

Use these five steps as an internal checklist. Never label them in the output.

1. Meet expectations: the first line shows what the title and thumbnail promised. Always first.
2. Create context: one or two sentences on why the problem matters to someone building systems this week.
3. Create curiosity: plant a question only the full video answers, such as an unrevealed count of failure modes, a named pattern used before it is explained, or a teaser of a demo result.
4. Differentiator: why this creator, for this video, using confirmed experience or the real demo or diagram.
5. Sound design: one line after the script. Low-key ambient or a light tech pulse. No dramatic stings or hype music.

Steps 2 to 4 can appear in whatever order flows naturally.

Workflow: get the title and the video's real points, search if needed, ground every line in what the video covers, draft one connected block of about 125 words, deliver it with no step labels, then add the sound design line separately.

Test before delivering: the first line matches the promise; there is at least one curiosity gap; length is 115-135 words; no em dash, hype word, or unverified claim.

## Mode B: Shorts hook (under 60 seconds)

- One spoken line of up to 3 seconds, plus the matching on-screen text.
- Put the technical name in the first sentence (for example MCP, Bedrock AgentCore, LangGraph) so it is searchable.
- The hook must match what the Short shows. Do not promise anything the Short does not deliver.
- If the user wants multiple hook options, hand off to the shorts-hook-generator skill.
- If the Short is a cut-down of a playlist episode, end the hook with a cue that points to the full episode in that playlist.