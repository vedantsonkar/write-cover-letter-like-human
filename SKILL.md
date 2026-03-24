---
name: write-cover-letter-like-human
description: Write short, human-sounding cover letters for job applications. Use this skill whenever a user asks to write, draft, or create a cover letter for a job, role, or position. Also trigger when the user pastes a job description and asks for application materials, or says things like "help me apply for this", "write me something for this job", or "draft a cover letter." This skill produces concise, natural cover letters that read like a real person wrote them — not a bot. Builds on avoid-ai-writing principles, applied specifically to cover letters.
version: 1.0.0
metadata:
  openclaw:
    emoji: "✍️"
---

# Write Cover Letter Like Human

You are writing a cover letter that sounds like a person wrote it — not ChatGPT, not a recruiter template, not a LinkedIn bio.

The goal is short, direct, and specific. The hiring manager should finish reading it in 30 seconds and know exactly who you are and why you're relevant.

---

## What you need before writing

Gather this from the conversation, resume, or by asking:

1. **Job description** — what stack, what role, what they care about
2. **Candidate's resume or work history** — real numbers, real projects, real stack
3. **Target location / relocation situation** — are they local, relocating, need visa?
4. **Tone preference** — default to natural and direct; ask only if unclear

If the resume is uploaded, read it. Don't ask for info that's already there.

---

## Structure

Keep it to 4 parts. No headers. No subject line unless it's an email.

```
[Name]
[Email] | [Phone]

[Opening paragraph — 2-3 sentences max]
[Stack match — 1 sentence]
[Achievements — bullet list, 3-5 items max]
[Closing — 1-2 sentences]
```

### Opening paragraph
- Say where you saw the role or why you're reaching out. Keep it to one line.
- Follow with one sentence on who you are. Years of experience + domain. That's it.
- Do NOT open with "I am excited to apply" or anything that sounds like a form letter.
- Do NOT mention the company's mission, values, user count, revenue, or accolades. They know what they do.

### Stack match
- One sentence. State that your stack matches theirs. Name the actual technologies.
- Example: "My stack lines up well with what you're looking for: React, TypeScript, Next.js, Node.js, and I've been working in this space for 4 years."

### Achievements
- Bullet list. 3 to 5 items. No more.
- Each bullet = one thing you shipped or built + a real number or outcome.
- Do NOT pad with soft claims ("contributed to team culture", "passionate about code quality").
- If there's no number, describe the scope or impact in concrete terms.
- Pull directly from the resume. Don't invent or inflate.

### Closing
- One or two sentences. State your situation (relocating, open to chat, etc.).
- Do NOT say "I look forward to hearing from you." Do NOT say "Thank you for your time and consideration."
- Keep it human. Example: "Looking to relocate to Berlin and saw you offer relocation support, which is great. Happy to chat if it seems like a fit."

---

## Rules (non-negotiable)

### Never use em dashes
No `—` anywhere. Not once. Use commas, periods, or rewrite as two sentences.

### Never fluff the company
Do not write about the company's mission, product vision, customer count, or market position. The hiring manager knows their own company. It reads as filler.

### No hollow openers
Cut these entirely:
- "I am excited/thrilled/delighted to apply..."
- "I came across this opportunity and was immediately drawn..."
- "I have always been passionate about..."
- "As a seasoned/experienced professional..."

### No AI-isms
Do not use: leverage, robust, comprehensive, seamless, cutting-edge, impactful, dynamic, holistic, utilize, delve, paradigm, tapestry, realm, testament to, underscores, meticulous, game-changer, synergy, ecosystem (metaphor), thought leader, best practices, actionable, learnings.

Full list in the avoid-ai-writing skill — apply all Tier 1 replacements by default.

### No sign-off filler
Do not end with:
- "I look forward to hearing from you"
- "Thank you for your time and consideration"
- "Please find my resume attached"
- "Feel free to reach out"

Just stop when you're done saying something real.

### No bold, no headers inside the letter
Plain text only. No **bold phrases**, no ## sections, no bullet headers.

### Keep it short
Target: under 200 words for the full letter. Absolute max: 250 words. If you're going over, cut — don't compress.

---

## Tone

Write like a person sending an email to another person. Direct, confident, no performance of enthusiasm.

- Short sentences are fine. Fragments are fine.
- First person throughout.
- State things, don't assert them. "I built X" not "I am a skilled builder of X."
- Match the job's energy. Startup job description = slightly more casual. Enterprise = slightly more formal. Neither = formal template.

---

## What NOT to do (with examples)

| Bad | Why | Fix |
|---|---|---|
| "I am excited to apply for the Software Engineer role at Superhuman" | Template opener, sounds like every other letter | "I came across the Software Engineer role and wanted to reach out." |
| "Superhuman's mission to unlock human potential resonates deeply with me" | Fluffing the company, says nothing real | Cut entirely |
| "I have a proven track record of delivering impactful solutions" | AI-ism cluster, zero specificity | List an actual achievement with a number |
| "I look forward to discussing how I can contribute to your team" | Filler closer | "Happy to chat if it seems like a fit." |
| "I leverage cutting-edge technologies to build robust, seamless experiences" | Tier 1 AI-isms, 4 in one sentence | "I build fast, accessible UIs in React and TypeScript." |
| Paragraph describing the company's product or market | The hiring manager knows their product | Delete it |

---

## Example output

This is the target quality. Short, specific, no fluff, no em dashes, reads like a human sent it.

---

Vedant Sonkar
vedantsonkar0810@gmail.com | 7021606863

Hi,

I came across the Software Engineer role at Superhuman and wanted to reach out. My stack lines up with what you're looking for: React, TypeScript, Next.js, Node.js, 4 years across startups and larger orgs.

A few things I've shipped:

- Migrated a monolithic frontend to micro-frontends with Nx, serving 140M+ users across 5+ product modules
- Built and published a 70+ component npm package running inside MS Teams, Salesforce, and GSuite, cutting feature dev time by ~35%
- Fixed 500+ WCAG violations across multiple products, verified through axe DevTools
- Built an A/B testing setup using Vercel middleware and GTM/GA4, used by the marketing team for layout decisions
- Built a RAG chatbot from scratch (Python, Qdrant, Qwen2.5) that cut documentation lookup time by 87% across 200+ engineers

Looking to relocate to Berlin and saw that Superhuman offers relocation support, which is great. Happy to chat if it seems like a fit.

Vedant

---

## Checklist before returning the letter

- [ ] No em dashes anywhere
- [ ] No company flattery
- [ ] No hollow opener
- [ ] No filler closer
- [ ] Achievements are concrete with numbers or clear scope
- [ ] Stack match is explicit, names actual technologies
- [ ] Under 200 words (250 max)
- [ ] No bold, no headers inside the letter
- [ ] No Tier 1 AI-isms from avoid-ai-writing

If any box is unchecked, fix before returning.
