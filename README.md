# xabier-arena-solutions

My way through [ARENA](https://www.arena.education/) — the Alignment Research Engineer Accelerator curriculum — plus the original experiments I run alongside each chapter.

**Status:** Just started (June 2026). Chapter 0 in progress. Expect this README to grow.

---

## Why this exists

ARENA doesn't give certificates. Top AI labs don't look at certificates anyway. What they look at is your code, your writing, and the kind of original work you can produce. So this repo is the public artifact: notebooks I built, exercises I solved, and the small experiments I tacked on at the end of each chapter to see if I actually understood the material.

If you're in the same spot — builder background, weak research foundations, trying to break into alignment/interp work — this is roughly the curriculum I'd recommend.

## The plan

- **Chapter 0 — Fundamentals** *(in progress)* — PyTorch from scratch, training loops, optimizers, neural net basics
- **Chapter 1 — Transformer Interpretability** *(next)* — build a transformer from primitives, induction heads, attention patterns, sparse autoencoders
- **Chapter 2 — RL** — DQN, PPO, RLHF
- **Chapter 3 — LLM Evals + Agents + Red-teaming** — Inspect-AI, capability evals, multi-agent setups

After Chapter 1 I want at least one small original mech interp experiment posted publicly with writeup. Same goal end of Chapters 2 and 3.

## Repo layout

```
.
├── README.md             ← you're here
├── LICENSE
├── ch0-fundamentals/
│   ├── notebooks/        ← exercises + solutions
│   ├── experiments/      ← my own extensions
│   └── writeup.md        ← what I learned, what surprised me
├── ch1-transformer-interp/
├── ch2-rl/
├── ch3-evals-agents/
└── writeups/             ← cross-chapter blog-post drafts
```

## What this isn't

- A copy-paste of the official ARENA solutions (use the official repo if that's what you want)
- A speedrun — I'd rather understand chapter 0 properly than rush to chapter 3 and bluff
- Polished pedagogy — these are working notebooks with my mistakes still visible. Cleaned-up versions land as blog posts

## Background

I'm Xabier Ariznabarreta — 2nd-year AI Systems Engineering at UFV (Madrid). I've been shipping production agent systems for the last year and a half: Salesforce-integrated commercial agents, field-ops trainers on Android, MCP servers with security review iterations, a few smaller Claude API products. Builder-shaped, not researcher-shaped.

The reason I'm doing ARENA isn't a credential. It's because I've spent enough time wiring up frontier models in production to know I don't actually understand what's happening inside them, and that gap is the one I want to close before applying to any of the labs that scout this space.

The companion research repo is [harness-ablation](https://github.com/Xabilimon1/harness-ablation) — the empirical paper I'm writing in parallel with chapters 0 and 1 here.

Long-form posts will land on the blog (link incoming). Until then, the per-chapter `writeup.md` files are the journal.

## License

MIT. See [LICENSE](LICENSE).
