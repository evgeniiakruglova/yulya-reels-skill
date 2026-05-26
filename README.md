# Yulya Reels Skill

A Claude Code skill that turns any idea into a ready Instagram Reels script using Yulya Filipenko's formula (`@julia.filipenko1_`, 57K followers, top reel at **5.4M views**).

The skill is reverse-engineered from two of her reels: hook patterns, retention curve, semantic core (her vocabulary), visual language, and mental model are all extracted.

## Installation in Claude Code

```bash
npx skills add yasikvlad/yulya-reels-skill
```

That's it. The skill will be available in all Claude Code chats.

## How to use

In Claude Code:

```
Make a reel using Yulya's formula on the topic: [your idea]
```

Or shorter: `reel in Filipenko style: [topic]`, `Yulya's formula on [topic]`.

Output:
- 3 hook variants plus a recommendation on which to use
- Full script with timecodes (Hook to Setup to Framework to CTA)
- Production notes (what's in frame, cuts, on-screen text)
- Post caption plus 3 CTA variants

## What's inside the formula

| Phase | Timing | What it does |
|---|---|---|
| **Hook** | 0 to 7 sec | One of 4 patterns: Why-X-Y / I-have-N / Pain-setup / Self-stake |
| **Setup + Proof** | 7 to 15 sec | Pain + proof number + payoff teaser |
| **Framework** | 15 to 65 sec | Process (3 to 5 steps) or N-list (5+5) |
| **Practical + Soft CTA** | 65 to 90 sec | Rules in one phrase + hint at TG/bot |

Register calibrates by topic (hard with profanity / soft without), visual and cuts are a separate rulebook inside.

## Source

The method was published by Vlad Yasko based on analysis of:
- Reel "Pissed-on bum" (algorithm of Instagram theme-mechanics)
- Reel "10 Claude prompts" (N-list of tools)

File structure:

```
skills/yulya-reels/
├── SKILL.md                          # Method + rules + meta-prompt
└── references/
    └── source-corpus.md              # Both transcripts marked by phases
```

## License

MIT.
