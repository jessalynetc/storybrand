# Landing page visual system

Use this for the fit landing page (Phase 8b, step 2) and for a concept case study if there is one. The copy comes first. Apply this system only after the candidate approves the copy in `07-landing-page.md`.

It is a system, not a template. It sets the rules. The candidate's own portfolio supplies the look: their typefaces, their hero image, their tone.

## The idea in one line
A quiet black and white page. Colour comes only from photography. Content that floats over a photo sits on frosted glass. Numbers are shown as charts, never as decoration.

## 1. Colour
- The interface is black, white and greys. No brand accent colour.
- Photography carries all the colour. Use the candidate's own images only.
- Keep one signal colour for the single thing the reader must notice, such as a payment that fails or a risk. Use it in one meaning only. Never use it for buttons, links or decoration.
- Starting tokens (adjust the greys for contrast, keep the logic):

| Token | Value | Use |
|---|---|---|
| paper | `#f2f2f0` | Page background |
| white | `#ffffff` | Cards, light buttons |
| ink | `#0e0e0e` | Headings, primary buttons, chart lines |
| ink-2 | `#3b3b3b` | Body text |
| ink-3 | `#5f5f5f` | Small text, labels (check 4.5:1 on paper) |
| line | `#d9d9d6` | Dividers, card borders |
| dark | `#0c0c0c` | One full-bleed dark section, at most |
| signal | `#b0175f` or similar | The one thing that goes wrong |

## 2. Type
- Use the typefaces from the candidate's portfolio, so the page reads as theirs. Typically one serif or display face for headings (regular weight) and one sans for text.
- Host the font files with the site. Never use the target company's fonts.
- One scale, applied everywhere:

| Style | Size | Use |
|---|---|---|
| Display | 40 to 64px, fluid | Hero line, one per page |
| H2 | 32 to 48px, fluid | Section headings, closing heading |
| H3 | 22px sans, regular (20px on a phone) | Row and card titles |
| Body | 16px / 25px, regular | Every paragraph, including the hero description, the closing and figure captions. Never bold. Max 60 characters wide |
| Small | 13 to 14px | Badges, legends, source details, notices |

- To make something smaller, move it one step down the scale. Don't invent an in-between size.
- Only one style leads in each section. The section heading is the large serif. Row, card, step and caption titles are the sans at 20 to 22px, regular weight, so they never compete with it.
- No giant name wordmark. The page is about the hiring team, not the candidate.

## 3. Layout
- 12-column grid, max width about 1280px, 32px gutters.
- Asymmetric sections: heading block on the left (columns 1 to 5), content on the right (7 to 12). Large heading against narrow text.
- Generous vertical space: about 160px between sections on desktop.
- Number sections with a quiet counter, such as `01/06` with a short label under it. Don't put an eyebrow label above the heading as well.
- One dark full-bleed section at most, for the stakes.

## 4. Frosted glass
Use glass only where content floats over a photo. Never glass on a plain background, because there is nothing to blur.

Good places:
- The nav capsule over the hero.
- A concept scene: the candidate's photo with one or two glass panels showing the product moment.
- A review or approval modal, shown over a photo.
- The closing panel with the contact buttons.
- The cover of a case study.

Recipe:
```css
.glass {
  background: rgba(255,255,255,.58);
  border: 1px solid rgba(255,255,255,.75);
  backdrop-filter: blur(22px) saturate(140%);
  -webkit-backdrop-filter: blur(22px) saturate(140%);
  box-shadow: 0 1px 0 rgba(255,255,255,.6) inset, 0 24px 60px rgba(0,0,0,.14);
}
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass { background: rgba(255,255,255,.94); }
}
@media (prefers-reduced-transparency: reduce) {
  .glass { background: #fff; backdrop-filter: none; }
}
```
Check the text contrast on the glass against the busiest part of the photo, not the average.

## 5. Buttons
- Primary: a black pill with a small white circle holding an arrow. Over a dark photo, invert it to white.
- Secondary: a white pill with a thin border.
- Tertiary: an underlined text link.
- Word the main action the same way everywhere it appears.
- On a phone, keep every button inside its panel. Let long labels such as an email address shrink a step or wrap.

## 6. Photography
- Use the candidate's own images, in one consistent style (light, colour, subject). Generated images are fine if they are the candidate's.
- No photos of people for fictional personas. A face makes a demonstration persona look like real research.
- No screenshots, logos, cards or illustrations from the target company.
- Plan the photo slots before asking for images, and tell the candidate what each one needs:

| Slot | Shape | Needs |
|---|---|---|
| Hero | Wide, 2400px or more | Space for the headline, bottom left |
| Concept scene | About 16:9 | Calm areas where the panels sit |
| Modal backdrop | About 4:3 | Low detail, so text stays readable |
| Closing panel | Wide, 2400px or more | Echoes the hero, often sky or evening |
| Phone crop | About 4:5 | Optional portrait version |

If there is only one image, it can fill every slot for the first version. Say that it repeats, and ask for more.

## 7. Charts
Charts replace decorative illustrations of the problem. A hiring reader trusts a clear chart more than a pretty diagram.

- **Draw every chart from the same file as the prototype's numbers.** Never type a number into a chart by hand.
- Monochrome: black line, light grey area, a thin zero line. The signal colour marks only the failing point, with a short label such as "−$400 · Jan 12".
- Pick the chart by the question it answers:
  - "When does it go wrong?" A step chart of the balance over time.
  - "How far from the goal?" A bullet bar with the gap hatched and the goal as a tick.
  - "Which fix solves which problem?" A small table with solved, partly and not solved dots, plus a key.
  - "What changed?" Before as a dashed line, after as a solid line.
  - "How common is this?" A 10 by 10 dot grid, only with a sourced number.
- Each chart answers one question. Put the answer in words above it ("Yes. Jan 12, $400 short.") so the chart confirms it.
- Accessibility: give each chart a text alternative built from the same numbers. Use a real HTML table for comparisons.
- Remove labels that collide. Keep only the first and last date on small charts.

## 8. Figures, comparisons and steps
These apply to every landing page.

**Image frame**
- Put every image, map, diagram and mock-up in a rounded frame with a 12px radius, the same as the case study images on the candidate's portfolio. Check the live portfolio in case its radius has changed.
- Clip the picture to the frame. No shadow. Use a light grey background when the picture doesn't fill it.
- Place each figure under the finding it explains, with a short heading and caption that say what it shows.

**Problem against solution**
- Give both sides the same frame. A dashed line marks the problem as it is now. A solid line marks how the candidate would solve it.
- Put "vs" between them: side by side on a desktop, stacked on a phone.
- Also say which side is which in the headings, so the line style isn't the only signal.

**Past work**
- Above each project title, add a small number (01, 02, 03) and the company name in a badge.
- No status badge under the text. Say in the last sentence whether it shipped, and when.

**Facts with a chart**
- Text on the left, lined up with the text in the rows below. Chart on the right.
- The Fact or Assumption badge always sits above the text.

**Steps on one path**
- Join steps that follow each other with a dot for each step and one thin line. Across on a desktop, down the left side on a phone. A filled dot means the step is done. Draw open circles with the same 1px line, here and in map or chart legends.
- Label next steps Step 1, 2, 3, not by how long they take. A 90 day plan keeps its months.
- The heading should describe a path, such as "Three steps to a decision", not a choice between options.

**Company material**
- Check the company's terms of use before showing a screenshot of its site or reports. If they need written permission, draw the figure, or use open data with its licence credited.

## 9. Honesty on the page
- A visible notice at the top and in the footer: independent application, not affiliated with the company, fictional people and data, public sources as of a date.
- A Sources section after the closing panel, on the plain page background. Number the entries to match the raised footnote numbers in the text. Each number jumps to its entry, the entry is highlighted on arrival, and "Back to text" returns to the claim. Use small text for publisher, date and page.
- Label proof as shipped, in progress or concept.
- Mark anything proposed as a proposal.

## 10. Before it goes live
- Screenshot desktop (1440) and phone (390) full pages and read them section by section.
- Run an accessibility check (axe or similar) and a horizontal overflow check at both sizes.
- Check contrast of text on glass and on photos.
- Check that every number on the page matches the prototype's data file.
- Publishing is the candidate's decision. Show a preview and wait for a clear yes.
