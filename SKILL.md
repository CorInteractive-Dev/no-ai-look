---
name: no-ai-look
description: Keep a website from looking AI-generated. Use when building, redesigning or reviewing a web page, landing page or site with an AI coding tool, so the result reads as designed for this brand rather than as the default AI template. Covers the visual, copy and trust tells visitors notice, what to do instead, and a pre-ship check.
license: MIT
---

# No AI look

Made by Cory Fechner at CorInteractive (https://corinteractive.com). Free to use, change and share.

AI site builders and coding agents fall back on the same defaults, so their pages look alike. Visitors have started to notice, and many trust a brand less when its marketing looks machine-made. This skill makes every visual and copy choice a deliberate one, made for this brand.

The rule behind every item below: **no default survives unless someone chose it on purpose.** A font, color or layout from the list isn't banned. It's banned as a default.

## 1. Before you design, get the brand inputs

Ask for (or find in the repo) before writing any UI:
- Logo, brand colors, fonts and any brand guidelines.
- Real photos: team, place, product, work. Real screenshots for software.
- Who the visitor is and the one thing they came to do.
- Proof: real reviews with names, real numbers, licenses, years in business, addresses.
- The owner's own words: how they describe the business on a call.

If an input is missing, say so and leave a clearly marked placeholder. Never fill the gap with invented content.

## 2. Visual tells to avoid by default

| Default AI tell | Do instead |
|---|---|
| Near-black background with purple-to-blue gradients, glowing blobs or lit-up grid lines | Use the brand's colors. Start from a light or warm neutral base unless the brand is dark. One accent color, used sparingly. |
| Frosted-glass cards, soft drop shadows and the same rounded corners on everything | Pick a corner radius per element type on purpose. Separate sections with spacing, a hairline rule or a background change. |
| Rows of three identical cards (icon, short heading, two lines), repeated down the page | Let content decide the layout. A list, a table, a photo with a caption, one large feature beside two small ones. |
| Inter, Geist, Space Grotesk or another stock starter font, all at similar sizes | Use the brand's fonts. If there are none, pick a pairing for the audience and build a real type scale with clear contrast between levels. |
| Small uppercase kicker labels and numbered section tags (01, 02, 03) above every heading | Use an eyebrow only where it adds information. Let the heading do the work. |
| Floating "AI-powered" badges, sparkle and emoji icons, generic icon sets, abstract 3D blobs | Real photos, real screenshots, the product itself. Icons only where they speed up scanning. |
| Fade-in on every section, hover lifts on every card, bouncing scroll cues | Motion only where it tells the user something (a state change, feedback). Respect `prefers-reduced-motion`. |
| Everything centered in a narrow column | Left-align body text. Use the full layout grid and an asymmetric composition where it helps. |
| Big empty gaps that don't group anything | Space related items close together and unrelated items further apart (proximity), so spacing shows structure. |
| Uncanny AI stock people | Real photos of the real business. If none exist yet, use no people rather than fake ones. |

## 3. Copy tells to avoid

- Filler that fits any company: "elevate", "unlock", "seamless", "empower", "supercharge", "game-changer", "your trusted partner", "in today's fast-paced world", "delve".
- "It's not X, it's Y" hooks, lists of exactly three by reflex, and a punchy one-liner closing every paragraph.
- Round, unsourced numbers ("10,000+ happy customers") and testimonials with no name or detail.
- A town's name pasted into a generic sentence with no local detail.

Write instead: plain words the customer would use, specific numbers with a source, the owner's real opinion, and local detail only when it's true (service area, neighborhoods, conditions you actually deal with).

## 4. Readability and UX (where AI drafts fall short most)

- Visitors scan before they read. Each section opens with the answer, uses descriptive headings and keeps paragraphs short.
- Body text 16px or larger, line length about 60 to 80 characters, line height about 1.5.
- Text contrast meets WCAG 2.2 AA: 4.5:1 for normal text, 3:1 for large text. Check gray-on-gray and text over images.
- One primary action per page, visible without hunting, with a label that says what happens ("Get a quote", not "Submit").
- Tap targets at least 44 by 44 CSS pixels on mobile. Test at 390px wide: nothing scrolls sideways.
- Real HTML: one h1, headings in order, labels on form fields, alt text that describes the image, visible focus states, keyboard navigation.
- Fast: compressed images with width and height set, no layout shift, no flash of unstyled content.

## 5. Trust and code signals

- Remove builder badges, default favicons, lorem ipsum, "Coming soon" pages and empty subpages.
- Remove leftover AI comments, console logs and emoji in code.
- Real business details: name, contact, address if local, privacy policy, working forms that reach a person.
- Basic SEO: unique title and meta description per page, canonical tag, Open Graph image.

## 6. Pre-ship check

Before calling a page done, take a full-page screenshot at desktop and at 390px wide, then answer each question in writing:

1. Could this page belong to a competitor if you swapped the logo? If yes, what makes it this brand's page? Add that.
2. List every font, color, radius, shadow and animation used. Can you give a reason for each one beyond "it looked modern"? Remove or change the ones you can't.
3. Does any section repeat the three-card pattern? Is that the best shape for its content?
4. Read only the headings and bold text. Does the visitor get the offer and the next step?
5. Grep the copy for the filler words above and rewrite every hit.
6. Run a contrast check and a keyboard-only pass.
7. Is every number, review and claim real and sourced? Remove any that aren't.

Report what you changed. Anything you couldn't fix without the owner (missing photos, missing proof, brand fonts) goes on a short list for them.

## Limits

These are tendencies, not proof. A human-designed site can show some of these traits, and a page can avoid all of them and still be generic. The goal is a site that could only belong to this business, and a skill can't replace a designer's judgment for that.
