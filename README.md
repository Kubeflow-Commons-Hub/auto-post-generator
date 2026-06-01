# Auto Post Generator - Kubeflow Commons Hub

AI-powered LinkedIn post generator tailored to the **Kubeflow Commons Hub / Kubeflow Community India** writing style. Built as [Claude Code](https://claude.ai/claude-code) skills for instant, on-brand post generation.

## What This Does

This repo contains **5 battle-tested LinkedIn post templates** reverse-engineered from real Kubeflow community posts. Each template captures the exact writing style, formatting patterns, emoji usage, tone, and structure used by the community.

Instead of writing posts from scratch, just run a slash command, provide your details, and get a ready-to-paste LinkedIn post.

## Post Templates

| Skill / Slash Command | Use Case | Word Count |
|---|---|---|
| `/kubeflow-hub-speaker-spotlight` | Conference/summit talk announcements | 100-180 words |
| `/kubeflow-hub-meetup-announcement` | Local meetup & session promotions | 150-250 words |
| `/kubeflow-hub-program-announcement` | Programs, initiatives, open calls (GSoC, CFPs, etc.) | 120-200 words |
| `/kubeflow-hub-volunteer-cta` | Volunteer/contributor recruitment drives | 180-280 words |
| `/kubeflow-hub-event-recap` | Post-event blog-style summaries | 400-700 words |

## Writing Style DNA

Every template is built on the same core writing principles observed across Kubeflow community posts:

**Mindset:**
- Community-first tone — always inclusive ("Join us", "Let's build together")
- Tech evangelist energy — genuine excitement, not corporate marketing
- Gratitude-centered — always acknowledges contributors and community members

**Formatting Signature:**
- Emoji-structured sections (🚀 openers, 📍📅 logistics, ✅ action items, 👉 CTAs)
- Visual hierarchy with bullet points and emoji prefixes
- Blank lines between sections for scanability
- 5-7 CamelCase hashtags at the end

**Tone:**
- Enthusiastic but professional
- Inclusive and welcoming to beginners
- Action-oriented — every post ends with a clear CTA

## Setup

### Option 1: Claude Code (Recommended)

1. Clone this repo
2. Open a terminal in the repo directory
3. Run `claude` to start Claude Code
4. Use any slash command: `/kubeflow-hub-speaker-spotlight`
5. Provide the details when prompted
6. Copy the generated post to LinkedIn

### Option 2: Use Templates Manually

Browse the `templates/` directory for the full template markdown files. Each file contains:
- Writer mindset & philosophy
- Writing style rules
- Fill-in-the-blank template structure
- Real example posts for reference
- Key don'ts to avoid
- Input checklist

## Quick Examples

### Speaker Spotlight

```
🚀 Spotlight on Kubeflow Summit North America 2025

⚡ Lightning Talk: Streamlining MLOps Pipelines with Kubeflow on Arm64 Locally

Can you run Kubeflow in a box and still do meaningful AI work? In this lightning
talk, Jeffery Tu from Ampere Computing shares a case study on deploying and
running Kubeflow on a single Arm64 host with up to 192 CPU cores.

📍 Atlanta, Georgia
🗓️ November 10, 2025

Join us in Atlanta to learn, collaborate, and grow with the Kubeflow community.

#KFSummit #KubeCon #CloudNativeCon #Kubeflow #Arm64 #MLOps
```

### Program Announcement

```
🚀 Kubeflow Joins Google Summer of Code 2025! 🚀

Exciting news! Kubeflow has officially submitted to participate in Google Summer
of Code (GSoC) 2025 🎉. After a successful GSoC 2024, we are looking forward to
another great year of mentorship and innovation!

📢 We need your help!

✅ Mentors Wanted — If you're interested in mentoring, sign up now!
✅ Project Ideas — Have an idea for a Kubeflow component? Submit it!

👉 https://github.com/kubeflow/community/issues/809

#Kubeflow #GSoC2025 #OpenSource #MLOps #AI #MachineLearning
```

## File Structure

```
auto-post-generator/
├── .claude/
│   └── commands/                    # Claude Code skills (slash commands)
│       ├── kubeflow-hub-speaker-spotlight.md
│       ├── kubeflow-hub-meetup-announcement.md
│       ├── kubeflow-hub-program-announcement.md
│       ├── kubeflow-hub-volunteer-cta.md
│       └── kubeflow-hub-event-recap.md
├── templates/                       # Same files for manual reference
│   ├── kubeflow-hub-speaker-spotlight.md
│   ├── kubeflow-hub-meetup-announcement.md
│   ├── kubeflow-hub-program-announcement.md
│   ├── kubeflow-hub-volunteer-cta.md
│   └── kubeflow-hub-event-recap.md
└── README.md
```

## Contributing

Want to add a new post template? Follow this structure:

1. Find 3+ real LinkedIn posts that represent the category
2. Analyze: opening pattern, section structure, emoji usage, tone, length, hashtag style
3. Document: writer mindset, style rules, template skeleton, example posts, don'ts
4. Save as `.claude/commands/kubeflow-hub-<category-name>.md` and `templates/`
5. Submit a PR

## License

MIT

---

Built with Claude Code for the [Kubeflow Commons Hub](https://github.com/Kubeflow-Commons-Hub) community.
