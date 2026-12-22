# Application assets

How to turn the pitch kit into a deck, a landing page and, for a few roles, a concept with a prototype. Each one retells the same approved story in a different depth.

**Contents:** order and tiers · pitch deck · fit landing page · fictional case study and prototype · outreach · publishing check

## Order and tiers

| Step | Asset | Tier A | Tier B | Tier C |
|---|---|---|---|---|
| 1 | Pitch kit | Full | Short: story, hook, fit map, 30-second intro | Skip |
| 2 | Pitch deck | 10 slides | 5 slides: 1, 3, 4, one proof, 10 | Skip |
| 3 | Fit landing page | Full | Short: opening, their problem, why me, contact | Skip |
| 4 | Case study and prototype | **Optional** | Skip | Skip |
| 5 | Outreach message | Yes | Yes | Optional |

The deck comes before the page because it settles the argument in ten lines, which is cheaper to fix than a built page. Get approval after each step.

Two stories are told, and they have different heroes. Don't mix them on one page.

| Page | Hero | Guide | Job |
|---|---|---|---|
| Landing page | The hiring team | The candidate | Show why the candidate fits |
| Case study | A fictional customer | The proposed idea | Show how the candidate thinks |

## Pitch deck
Use the 10-slide outline in `templates/application-repo/deck-and-fit-templates.md`. One idea a slide, with the headline stating the point. Every claim needs an evidence ID.

## Fit landing page
Follow the master's `web-page.md` for the writing, with this order. The template is in `templates/application-repo/landing-page-template.md`.

1. **Opening:** one line on the result the candidate creates, who they are, one main button.
2. **The concept** (only if step 4 is done): one real screen and a link.
3. **Their problem:** up to 3 points about the team's work, each with a public source.
4. **Stakes:** what happens when this is done loosely, and when it is done well. Speak about the work, never about the company failing.
5. **Why me:** 2 or 3 proofs. Label each one: shipped, in progress or independent concept.
6. **What I learned about your customer:** each point labelled fact, research or assumption.
7. **Next steps:** offer three depths, such as skim, explore and talk, with an honest time for each.
8. **First 90 days:** titled as a proposal, not an assumed roadmap.
9. **Close:** the result, one contact action.

Say on the page that it is an independent application and not affiliated with the company.

## Fictional case study and prototype (optional, Tier A)
This can take days, so ask first: is the role worth it, is there time before the interview, and does the role value this kind of proof? For a role where building isn't relevant, offer a written analysis, a sample plan or a process redesign instead.

Work through four gates. **Stop for approval at each one.** The most common failure is researching round after round without choosing.

| Gate | Do | Stop when there is |
|---|---|---|
| **A. Choose the problem** | Research from public sources. Separate facts, inferences and hypotheses. Compare 3 ideas on customer value, fit with the role, and effort | One problem, one fictional customer, one moment |
| **B. Define the idea** | Write the customer's story, the key decisions with the alternatives rejected, what is out of scope, and an assumptions list. Sketch the screens or steps roughly | An approved story and rough version |
| **C. Build** | Make the smallest version that lets someone live that one moment, including one thing going wrong | A version that works on phone and desktop |
| **D. Check and publish** | Run the publishing check below | The candidate's approval to publish |

**Limit the research:** agree on a number of hours before Gate A. When it runs out, choose with what is known and list the gaps as assumptions.

**Case study story**
Customer and their situation → what goes wrong → the real cause → the proposed solution → how it works → when things go wrong → the result → why this moment → what to test next.

Tell the customer's story as the main line. Beside each chapter, add a short **decision note**: what was chosen, why, and what was rejected. The notes are what a hiring reader is looking for. Aim for a 3-minute read, and put the full research in an appendix.

**Rules for the prototype**
- Keep all fictional numbers in one file, so the page, the case study and the prototype always agree.
- Calculate numbers with ordinary code, not with AI-generated text.
- Show the main path, one failure and how to recover from it.
- Use real screens from the prototype in the case study, not separate mockups.

**Honesty rules**
- Name it an independent concept on every page: fictional people and data, public sources only.
- Never claim customer validation, company data or company approval. "I found no public sign of X" is not "X doesn't exist".
- Don't copy the company's logo, fonts, illustrations or screens.
- List what is untested and how it would be tested.
- Say where AI tools helped if asked, or if the role cares about it.

## Outreach
Use the master's `outreach.md`. Link to the landing page, not to the deck and prototype as well. Save each draft and what happened in `09-outreach.md`.

## Publishing check
Show the results to the candidate and wait for approval. A public page can be copied or indexed even after it is taken down.

- [ ] Every claim is in the evidence ledger, with nothing from the "do not say" list
- [ ] Employer names, screenshots and figures are cleared by the candidate, with nothing confidential
- [ ] Only the site folder is published. Research, pitch kit, interview notes and the ledger stay private
- [ ] The candidate has chosen whether search engines may index the page
- [ ] The independence notice is on every page, and fictional data is labelled
- [ ] Contact details are the ones the candidate wants public
- [ ] Every link works, and the page reads well on a phone and by keyboard, with enough contrast
- [ ] Facts about the company carry a source and a date
