---
name: agentic-blog-architect
description: Use whenever the user wants to write/draft a technical blog post on Agentic AI, AI Agents, any AWS service (GenAI, Bedrock AgentCore, EKS, containers, etc.), CNCF tools (Kubernetes, kagent, ArgoCD, Istio, OpenTelemetry), or integrations between them (e.g., "kagent on EKS") — for Medium, AWS Builder Center, DEV.to, Hashnode, or LinkedIn. Also use for weekly AWS/CNCF "what's new"/roundup recap requests. Trigger on "write a blog," "draft a post," "blog about X," "integration blog," a named platform, "technical writeup," or "roundup," even without naming this skill. Produces a complete, platform-ready .md post — not just an outline — grounded in current web research (docs, changelogs, release notes, real GitHub repos), with an upfront numbered agenda, plain-English explanations with real-world analogies, tasteful emoji use, and a Key Takeaways close. Not for slide decks (use deck-architect) or pure code/API docs with no narrative.
---

# Agentic Blog Architect

Turns a topic into a complete, publish-ready `.md` blog post optimized for Medium, AWS Builder Center, DEV.to, and cross-posting to LinkedIn. Covers three overlapping domains:
- **Agentic AI / AI Agents** — frameworks, patterns, MCP, AgentOps, multi-agent architectures.
- **AWS services broadly** — GenAI/Bedrock/AgentCore, but equally EKS, containers, serverless, DevSecOps, AIOps, or any other AWS service.
- **CNCF projects and tools** — Kubernetes itself, and CNCF-landscape tools like kagent, ArgoCD, Istio, OpenTelemetry, Prometheus, etc. — including **integration posts** that connect a CNCF tool to AWS infra (e.g., "deploying kagent on an EKS cluster," "OpenTelemetry + Bedrock observability").

It also has a **Weekly Roundup mode** (Step 2b) for "what's new in AWS/CNCF this week" recap posts.

## Core philosophy

The reader should be able to skim the agenda in 10 seconds, understand the hardest concept in the post via one real-world analogy, and walk away with takeaways they'd screenshot. Every section fights for retention — but retention tactics (emoji, brevity, analogies) never replace technical accuracy. This is a technical blog with charisma, not a listicle.

## Workflow

### Step 1 — Pin down the essentials (ask only what's missing)

Don't interrogate if the user already gave you enough — infer sensible defaults and state them. Only ask if genuinely ambiguous:
- **Topic & angle**: the specific topic, and whether it's a tutorial, an architecture deep-dive, an integration walkthrough (e.g., "kagent on EKS"), a "why this matters" thought piece, a comparison, or a weekly roundup.
- **Domain**: Agentic AI/frameworks, AWS service(s), CNCF tool(s), or an integration spanning AWS + CNCF. This determines which sources matter most in research (Step 2).
- **Target platform**: Medium / AWS Builder Center / DEV.to / LinkedIn-native / "all of them." This affects length and code-block density (see Platform Notes below).
- **Depth**: beginner-friendly overview vs. practitioner deep-dive with real commands/config. Integration/tutorial posts (e.g., "integrate kagent with EKS") default to practitioner depth since the reader is trying to actually build the thing.
- **Length target**: default to 900–1400 words for Medium/DEV.to (a 5–7 min read); integration/tutorial posts with real steps can run 1400–2000 words since walkthroughs need the room; LinkedIn-native posts should default much shorter (300–500 words) since long-form LinkedIn posts get truncated behind "see more" and lose readers.

If the user already gave a topic and platform (which is typical), skip straight to research and just state your assumptions on depth/length inline.

### Step 2 — Research before drafting (mandatory, not optional)

Never draft this kind of post from memory alone. Fast-moving areas (Bedrock AgentCore, MCP, any AWS service, CNCF projects, Agentic AI frameworks) change features, names, and APIs constantly, and training data goes stale. Before writing a single section:

1. **Search for the current state of the topic**, using domain-appropriate primary sources:
   - *AWS topics*: official AWS docs, the service's "What's New" page, the AWS News Blog "Week in Review" tag (`aws.amazon.com/blogs/aws/tag/week-in-review/`) for recent context, AWS Builder Center, and re:Invent/re:Post content.
   - *CNCF/Kubernetes topics*: the project's own docs site (e.g., kagent.dev, argo-cd.readthedocs.io), its GitHub releases/CHANGELOG, and the CNCF landscape/blog page for that project.
   - *Agentic AI/framework topics*: the framework's docs (Strands Agents, LangGraph, CrewAI, AutoGen, etc.) and its release notes.
   - *Integration posts* (e.g., "kagent on EKS"): research **both sides independently** — kagent's own installation/architecture docs AND current EKS setup requirements (cluster version, IAM/IRSA, add-ons) — don't assume an integration guide from either side alone is current or complete.
   
   Run multiple distinct searches rather than one broad query — e.g. separately search "kagent EKS installation", "kagent architecture CRDs", "EKS IRSA setup 2026" rather than one combined query.
2. **Find real GitHub repos and code samples** — search specifically for `site:github.com` or "github example" queries tied to the topic. For AWS: official `awslabs`, `aws-samples`, `aws-solutions-library-samples` repos. For CNCF tools: the project's own org (e.g., `kagent-dev/kagent`) and its examples/cookbook directory. Pull the actual repo name, a one-line description of what it demonstrates, and its URL — never invent a plausible-sounding repo name or URL.
3. **Verify anything you'll state as fact** — service limits, pricing, supported regions/K8s versions, API/SDK/CRD names, current GA vs. preview vs. incubating/graduated CNCF maturity level. If search results conflict or a detail can't be confirmed, say so in the draft as a caveat rather than presenting a guess as settled fact.
4. **Extract concrete details, not just talking points** — actual config keys, actual CLI/`kubectl`/`helm` commands, actual constraints (timeouts, memory ceilings, RBAC requirements) belong in the post; vague marketing language from a vendor blog does not. Prefer primary sources (AWS docs, the project's own README/docs site) over secondary aggregator posts.
5. **Respect copyright while researching**: never copy more than a short phrase verbatim from any source, and always paraphrase in your own words in the draft — this applies doubly here since the finished output is a publishable post, not just an internal answer. Link to sources so the reader can go deeper rather than reproducing their content.

Keep a running list of the URLs you found useful — you'll offer them as a "Further Reading / Sources" close-out (see Step 5).

### Step 2b — Weekly Roundup mode (when the ask is a recap, not a single-topic post)

When the user asks for a weekly/recent "what's new," "roundup," or "recap" of AWS and/or CNCF developments, follow this instead of (or before) a single-topic deep-dive:

1. **Scope the window explicitly** — default to the last 7 days from today unless the user specifies otherwise; state the exact date range at the top of the research so it's clear what's covered.
2. **Search each domain separately, not combined**:
   - AWS: start from the **AWS News Blog "Week in Review" tag** (`aws.amazon.com/blogs/aws/tag/week-in-review/`) — Jeff Barr's team publishes a weekly digest post there, which is the single best-curated primary source for "what happened in AWS-land this week." Fetch the latest post(s) in that tag for the window, then supplement with AWS's "What's New" announcements feed for anything published after the latest Week in Review post if the window isn't fully covered yet. Search separately for specific AWS GenAI/Bedrock/EKS areas if the user wants narrower coverage than "everything."
   - CNCF: search CNCF's blog/newsletter, and separately check release notes/GitHub releases for the specific projects the user tracks (kagent, ArgoCD, Kubernetes itself, etc.) within the window.
3. **Filter for relevance and substance** — skip minor patch bumps or cosmetic docs updates unless the user wants exhaustive coverage; prioritize items that change how someone would build or operate something (new GA features, breaking changes, new integrations, security advisories).
4. **Two output options** — ask the user (or infer from context) whether they want:
   - A **quick digest** (bulleted, no full blog structure — 1–2 lines per item, grouped by AWS / CNCF) for fast personal skimming, or
   - A **full roundup blog post** using the normal Step 3–6 workflow, with each item becoming a mini-section, and the agenda listing the item categories.
5. Since this mode is inherently time-bound, always note the date range covered in the post/digest itself (e.g., "Week of Aug 18–24, 2026") so readers and the archive both know the recency window — and remind the user that a true recurring automated weekly fetch isn't something this skill runs on its own; they'd need to prompt it each week (or schedule the prompt via a scheduling feature if their Claude surface offers one).

### Step 3 — Build the agenda (breakdown into sections)

Before writing prose, decompose the topic into 4–7 numbered sections. This becomes the "In this post" block near the top of the blog. Rules for good sections:
- Each section should answer one clear question a reader would have, in the order they'd naturally ask it (what is it → why does it matter → how does it work → how do I use/build it → gotchas/limitations → what's next).
- Section titles should be scannable and slightly punchy — not "Introduction" but "What Even Is an AI Agent? (No, Not a Chatbot)".
- Always include one section that's a real-world example or mini case study, and always end with a section that sets up the Key Takeaways.

### Step 4 — Draft the sections

For each section:
- **Open with the plain-English version** of the concept before any jargon or architecture. If you must use a technical term, define it in one clause immediately after first use.
- **Use a real-world analogy or example** — prefer analogies to everyday life or well-known systems (traffic controllers, restaurant kitchens, relay races, customer service escalation) over generic "imagine a car" filler. For AWS/Bedrock/CNCF/Agentic AI specifics, use a concrete mini-scenario (e.g., "a claims-processing agent that has to check three systems before approving a payout," or "kagent watching your EKS cluster the way an on-call engineer watches Slack alerts") rather than abstract description.
- **For integration posts specifically**, structure around the actual sequence a builder follows: prerequisites → install/configure the CNCF tool → connect it to the AWS side (IAM/IRSA, networking, permissions) → verify it works → common pitfalls. Don't skip the "why would you connect these two things" motivation section — that's usually the hook.
- **Ground claims in what you found in Step 2** — feature names, limits, and behavior should trace back to a real source, not memory. If a code/config/CLI snippet is included, base it on a real example you found (adapted/simplified as needed) rather than fabricating one from scratch.
- **Reference real repos where relevant** — when a section covers "how to build/try this," name the actual repo(s) found in research (e.g., "AWS's own `aws-samples/amazon-bedrock-agentcore-samples` repo has a working version of this") with its real URL, rather than a generic "check GitHub for examples."
- **Sprinkle emoji/icons with intelligence, not decoration for its own sake.** See the Emoji Discipline rules below — this is the most common way this kind of post goes from "fun" to "unprofessional," so follow the rules precisely.
- Keep paragraphs short: 2–4 sentences. Use bullets and bolded lead-ins over dense prose blocks.

### Step 5 — Key Takeaways + Sources close

End every post with a `## 🔑 Key Takeaways` (or platform-appropriate heading) section:
- 3–5 bullets, each one line, each a standalone insight (not a section recap — a distillation).
- No new information here — only compression of what was already said.
- Optionally follow with a one-line call-to-action appropriate to the platform (a question for Medium/DEV.to comments, a connection/discussion prompt for LinkedIn).

Immediately after, add a short `## 📚 Further Reading` list (2–5 links) pulling from the URLs gathered in Step 2 — official docs and the real repo(s) referenced in the post. This is what makes the post's claims checkable and is expected on all four target platforms.

### Step 6 — Save and present as a file

This is a standalone artifact the user will publish elsewhere — always create an actual `.md` file (see `/mnt/skills/public/md/SKILL.md` conventions if unsure about markdown file mechanics), save it to `/mnt/user-data/outputs/`, and call `present_files`. Never just paste the full blog inline as your chat response — the user needs a file they can copy into their publishing platform.

## Emoji Discipline (read this carefully — most important differentiator)

The instinct is to sprinkle emoji everywhere. Resist it. Rules:
1. **Maximum one emoji per section heading**, and only if it adds scannability (e.g., `## 🤖 What Is an AI Agent, Really?`). Never emoji-stack in headings.
2. **Within body text, at most 1–2 emoji per section**, placed at a genuine emotional or emphasis beat (a punchline, a "gotcha" moment, a relief moment after explaining something hard) — not one per bullet point and not one per paragraph.
3. **Never** use emoji to replace a word that should just be written out (no "AI Agents 🤖 are 🔥 right now" — that reads as low-effort, not fun).
4. Favor emoji that map to the *concept* (🧩 for a piece of a system, 🚦for a decision/routing point, 🛠️ for tooling, ⚡ for speed/efficiency, 🧠 for reasoning/LLM logic) over generic excitement emoji (🔥🚀😱) — concept emoji age better and read as intelligent rather than clickbaity.
5. Code blocks, architecture explanations, and the Key Takeaways bullets get zero-to-one emoji max — these are the parts the reader should treat as reference material later.
6. If depth level is "practitioner deep-dive," dial emoji use down by half across the board — a senior engineer audience tolerates less playfulness before it reads as unserious.

## Platform Notes

- **Medium**: Subheadings (`##`/`###`) render well; bold and blockquotes are effective for pull-quotes. 900–1400 words sweet spot. Can end with a discussion question.
- **AWS Builder Center**: Skews more technical/practitioner; keep emoji usage on the lower end of the range, favor real AWS console/CLI specifics, and it's fine (encouraged) to reference actual AWS service names, ARNs-style examples, and architecture diagrams described in text if no diagram tool is used.
- **DEV.to**: Similar to Medium but community skews more code-first — err toward including at least one real code/CLI snippet even in conceptual posts if it's plausible to do so. Front-matter tags are useful to mention and should match the actual domain (e.g., `#aws #genai #agenticai #bedrock` for AI/AWS posts, `#kubernetes #cncf #eks #kagent` for CNCF/integration posts).
- **LinkedIn**: Much shorter, punchier, more line breaks (LinkedIn's renderer has no real markdown — write with single-sentence paragraphs and blank lines between them, minimal or no subheadings, and a strong hook line as the very first sentence since only ~2 lines show before "see more"). If the user wants a LinkedIn version of a longer Medium/DEV.to post, offer to generate a condensed companion version rather than force-fitting one post to both formats.
- **Cross-posting all platforms**: draft the full Medium/DEV.to version first, then ask if they want a condensed LinkedIn teaser version generated from it (this is usually what performs best — a hook + link, not a duplicate full post).

## Output structure template

```markdown
# [Punchy, specific title — avoid generic "Introduction to X"]

[1–2 sentence hook: a provocative question, a surprising stat, or a relatable pain point]

## 📋 In This Post
1. [Section 1 title]
2. [Section 2 title]
3. [Section 3 title]
4. [Section 4 title]
5. [Section 5 title]

---

## [emoji] [Section 1 title]
[plain-English explanation, real-world analogy, then detail]

## [emoji] [Section 2 title]
...

## 🔑 Key Takeaways
- [insight 1]
- [insight 2]
- [insight 3]

[optional one-line CTA]

## 📚 Further Reading
- [Official doc/repo title](real URL found during research)
- [Related repo or article title](real URL)
```

## Quality bar before presenting

Before saving the file, check:
- [ ] Research (Step 2) was actually performed via web search — not skipped because the topic "seemed familiar"
- [ ] Agenda list matches the actual section headings that follow it, in the same order
- [ ] At least one section has a concrete real-world example, not just abstract explanation
- [ ] Any named repo, service feature, limit, or pricing figure traces back to a real source found in research, not memory
- [ ] No section has more emoji than the Emoji Discipline rules allow
- [ ] Word count matches the target for the chosen platform
- [ ] Key Takeaways introduces zero new facts
- [ ] Further Reading links are real URLs from research, not guessed/constructed ones
- [ ] No source is quoted beyond a short phrase; everything is paraphrased in original wording
- [ ] For integration posts: both sides of the integration (e.g., kagent AND EKS) were researched independently, not assumed from one side
- [ ] For weekly roundup posts: the exact date range covered is stated explicitly in the output
