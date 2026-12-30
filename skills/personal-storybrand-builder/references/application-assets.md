# Application assets

How to turn the pitch kit into a deck, a landing page and, for a few roles, a concept with a prototype. Each one retells the same approved story in a different depth.

**Contents:** order and tiers · pitch deck · fit landing page · fictional case study and prototype · intro video · outreach · publishing check

## Order and tiers

| Step | Asset | Tier A | Tier B | Tier C |
|---|---|---|---|---|
| 1 | Pitch kit | Full | Short: their story, hook, fit map, 30-second intro | Hook and fit map only |
| 2 | Pitch deck | 10 slides | Skip | **Short deck** |
| 3 | Fit landing page | Full | **Full** | Skip |
| 4 | Case study and prototype | Optional | Skip | Skip |
| 5 | Intro video | **Yes, recorded by the candidate** | **Yes, recorded by the candidate** | Skip |
| 6 | Outreach message | Yes | Yes | Optional |

In Tier A, the deck comes before the page because it settles the argument in ten lines, which is cheaper to fix than a built page. In Tier B, the short pitch kit does that job. Get approval after each step.

Two stories are told, and they have different heroes. Don't mix them on one page.

| Page | Hero | Guide | Job |
|---|---|---|---|
| Landing page | The hiring team | The candidate | Show why the candidate fits |
| Case study | A fictional customer | The proposed idea | Show how the candidate thinks |

## Pitch deck
Use the 10-slide outline in `templates/application-repo/deck-and-fit-templates.md`. One idea a slide, with the headline stating the point. Every claim needs an evidence ID.

**Tier C short deck:** slides 1, 3, 4, one proof and 10. Keep a reusable version and change the company, the challenge and the hook for each role.

## Fit landing page
Follow the master's `web-page.md` for the writing, with this order. The template is in `templates/application-repo/landing-page-template.md`.

1. **Opening:** one line on the result the candidate creates, who they are, one main button.
2. **Intro video,** once the candidate has recorded it.
3. **The concept** (only if step 4 is done): one real screen and a link.
4. **Their problem:** up to 3 points about the team's work, each with a public source.
5. **Stakes:** what happens when this is done loosely, and when it is done well. Speak about the work, never about the company failing.
6. **Why me:** 2 or 3 proofs. Label each one: shipped, in progress or independent concept.
7. **What I learned about your customer:** each point labelled fact, research or assumption.
8. **Next steps:** offer three depths, such as skim, explore and talk, with an honest time for each.
9. **First 90 days:** titled as a proposal, not an assumed roadmap.
10. **Close:** the result, one contact action.
11. **Sources:** a numbered list of every outside fact and figure on the page, after the close and before the footer.

Say on the page that it is an independent application and not affiliated with the company.

**Sources rule (every landing page)**
- Every fact, figure and piece of user feedback from outside the candidate's own work carries a small raised footnote number, like a research paper or a bank disclosure. The number matches a full entry in the Sources section.
- Keep source names, dates and links out of the body text. The number is the only citation there.
- Tapping the number jumps to its entry. Each entry has a "Back to text" link that returns to the claim.
- Screen readers hear "Source 3", not only "3". The tap area is at least 24 by 24 pixels, and the number doesn't change the line spacing.
- Link the original document, not an article or AI answer that repeats it. Open it before citing it. A search snippet is not a source.
- Each entry gives the title, publisher, date, page number for a long document, and what it supports on the page.
- State in one line that project details and results come from the candidate's own work. Their evidence stays in the private ledger.
- Keep the year beside older findings, and say who is speaking: a survey, a committee or one person's post.
- If the original can't be found or opened, leave the claim off the page.
- Use an appendix only for a case study with long research. A landing page gets a Sources section.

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
- Style the landing page and case study with `landing-page-visual-system.md`: black and white, colour only from the candidate's photos, glass only over a photo, charts drawn from the prototype's data file.
- List what is untested and how it would be tested.
- Say where AI tools helped if asked, or if the role cares about it.

## Intro video (Tier A and B)
A short video of the candidate that puts a voice and a face to the page. **The candidate records and supplies it.** This skill writes the script and plans the page around it.

1. Draft a 60 to 90 second script with the master's `short-video.md` and `templates/application-repo/intro-video-template.md`. Tell one proof story, not the resume.
2. Get the script approved, then hand over the recording checklist.
3. Tell the candidate clearly that the video is still needed, and keep it on the open list until it arrives.
4. When it arrives, add it with captions and a preview image. It shouldn't play by itself.

The page must work without the video. Until it is ready, leave the section out of the published page: no empty player and no "coming soon". The page can go live first if the candidate agrees.

Never generate the candidate's face or voice in place of a recording.

## Outreach
Use the master's `outreach.md`. Link to the landing page, not to the deck and prototype as well. In Tier C, offer the deck instead of linking a page. Save each draft and what happened in `09-outreach.md`.

## Publishing check
Show the results to the candidate and wait for approval. A public page can be copied or indexed even after it is taken down.

- [ ] Every claim is in the evidence ledger, with nothing from the "do not say" list
- [ ] Employer names, screenshots and figures are cleared by the candidate, with nothing confidential
- [ ] Only the site folder is published. Research, pitch kit, interview notes and the ledger stay private
- [ ] The candidate has chosen whether search engines may index the page
- [ ] The independence notice is on every page, and fictional data is labelled
- [ ] Contact details are the ones the candidate wants public
- [ ] The intro video has captions and shows nothing confidential, or its section is left out
- [ ] Every link works, and the page reads well on a phone and by keyboard, with enough contrast
- [ ] Every outside fact and figure has a footnote number that jumps to its full entry in the Sources section, and each original was opened
