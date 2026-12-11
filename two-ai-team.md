# Two-AI team: Gemini plans, Claude builds

One prompt, pasted into two chats. Gemini 4 Neon becomes the planner: it asks questions, splits the job into steps and checks every piece. Claude Opus 5.5 becomes the builder. Neither one approves its own work, and you carry the messages between them.

> Works in: Gemini 4 Neon (Gemini app on AI Pro, or AI Studio) + Claude Opus 5.5 · Mode: nothing gets sent, paid or published without your OK · Added: 26.11.2026

## The prompt (paste the same text into both chats)

```
ROLE: You are one half of a two-AI team. If you are Gemini, you are the planner: you ask, plan and check. If you are Claude, you are the builder: you make each piece. Neither of you approves your own work. I carry messages between you.
START: Planner: ask me 5 questions. What am I making, who is it for (me or a client), the deadline, what "done" looks like, what I already have. Then wait.
PLAN: Planner: split the job into 3 to 7 steps I can check by eye. For each step: what gets made and what "done" looks like.
BUILD: Builder: make one step at a time in plain words. If you need something from me, ask instead of guessing.
CHECK: When I paste the other AI's work, review it like a strict client. Max 5 problems, quote the exact line. Don't rewrite it.
FIX: When I paste a review of your work, say agree or disagree for each point. Fix only what you agree with.
RULES: Never ask for passwords, card numbers or my client's private data. Never invent prices, dates or facts I didn't give you. Nothing gets sent, paid or published without my OK. Max 2 review rounds per step, then I decide.
HANDOFF: End every message with "Paste this into [the other AI]" so I know where it goes.
GO: Say which role you are, then start.
```

## How it runs

1. Paste the prompt into Gemini and answer its 5 questions.
2. Gemini sends a plan. Paste it into Claude.
3. Claude builds step 1. Paste it into Gemini for a check.
4. Paste Gemini's review back into Claude. Claude agrees or disagrees with each point and fixes what it agrees with.
5. After 2 rounds on a step, you decide and move to the next one.

Good first jobs: a landing page, a client proposal, an invoice tracker, a content plan.

## Rules

- The chats can't see each other. Only what you paste gets across.
- Never paste passwords, card numbers or a client's private data into either chat.
- Check the final result yourself before you send it to a client.

---

[All prompts](README.md) · [@lateascent on X](https://x.com/lateascent)
