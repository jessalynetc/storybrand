# StoryBrand skills

AI agent skills for clear, honest storytelling. One master skill holds the shared rules. Use cases with their own procedure are child skills that build on it.

```
skills/
├── universal-storytelling/        # MASTER: shared rules and general formats
│   ├── SKILL.md
│   ├── references/
│   │   ├── storybrand-framework.md   # The 7-part message
│   │   ├── story-brief.md            # One-page brief
│   │   ├── story-shapes.md           # Customer story, personal story, explainer
│   │   ├── evidence-and-voice.md     # Claim labels, contradiction check, voice
│   │   ├── story-check.md            # Quality checks and message audit
│   │   ├── web-page.md               # Format guides
│   │   ├── short-video.md
│   │   ├── article.md
│   │   ├── outreach.md               # LinkedIn and email messages
│   │   └── other-formats.md
│   ├── examples/
│   └── evals/                        # Sample test requests
└── personal-storybrand-builder/   # CHILD: job search and personal brand
    ├── SKILL.md                      # The workflow (phases 0–9)
    ├── references/                   # Career-only additions, incl. landing-page-visual-system.md
    └── templates/                    # Intake, knowledge base, pitch kit, application workspace
```

## Which skill to use

| Skill | When you want |
|---|---|
| **Universal Storytelling** | A page, script, article, email, outreach message, post or talk on any subject |
| **Personal StoryBrand Builder** | Your personal brand, resume, LinkedIn or interview pitch. Needs the master installed too |

## Install

**From GitHub, kept up to date (recommended).** In Claude, open **Customize > Plugins**, choose **Add marketplace** and enter `jessalynetc/storybrand`. Install **storybrand-skills**, which contains both skills. Turn on **Sync automatically** for the marketplace, or use **Check for updates** after a change.

**From files.** Zip each folder inside `skills/` and upload it as its own skill, or copy both folders into `~/.claude/skills/`. The job-search skill needs the master installed too. Files don't update on their own.

Use one way or the other, so you don't end up with two copies of each skill.

When a shared rule changes, edit it in `universal-storytelling`. The job-search skill uses the new version the next time it runs.

## Adding a use case
- **Only the length or layout differs** (for example a podcast intro): add a format guide to `universal-storytelling/references/` and list it in its `SKILL.md`.
- **It has its own steps, inputs or approvals** (for example a fundraising pitch): add a child skill folder. Keep only its own steps there, and point to the master for the rest.

## Personal StoryBrand Builder
It turns scattered career material (resumes, case studies, recommendations, self-reflection, target job descriptions) into:

- An **evidence ledger** that separates what is verified from what is self-reported, projected or conflicting
- **Strength patterns** found across your projects
- **Audience research** from the job descriptions you actually want
- A **BrandScript** built one approved stage at a time
- **Ready-to-use copy:** portfolio hero, LinkedIn, resume summary, interview intros
- **Tailored pitch kits** for specific roles
- **Application assets** matched to how much each role matters, plus a message to the hiring team:
  - **Tier A:** pitch deck, landing page, intro video, and an optional concept case study and prototype
  - **Tier B:** landing page and intro video
  - **Tier C:** short pitch deck
  - The skill writes the video script. You record the video and add it

Each new project, metric or recommendation goes through a simple update protocol, so approved decisions are never silently overwritten. Missing evidence never blocks progress.

**What you need to bring:** the skill contains no personal information, so it needs your resume, 2 or 3 projects in detail, 5 to 10 real job postings and the direction you want. The full checklist is in [`00-start-here.md`](skills/personal-storybrand-builder/templates/00-start-here.md).

**Privacy:** your materials stay in your own private workspace. Don't commit them to this repository.

To start, say *"Help me build my personal StoryBrand."* Approve each stage as you go.

## Credit
The 7-part structure comes from Donald Miller's *Building a StoryBrand*. These skills summarize the ideas in their own words. They are not affiliated with StoryBrand.
