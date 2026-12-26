# DCIT323 Lab 7: CSS and Tailwind CSS

| | |
| --- | --- |
| Due | Released Wednesday 23 December 2026 · Due Tuesday 5 January 2027 7:00pm, Resubmission · Tuesday 5 January 8:00pm |
| Late | Wednesday 6 January 12:00am (midnight), 20% Penalty |
| Work | Individual |

## Overview

In Lab 6 you built the Study Planner in HTML only. In Lab 7 you make it look good, twice over:

- **Parts 1 and 2: plain CSS.** You style your four Lab 6 pages with one stylesheet you write by hand, `css/style.css`: the box model, typography, colour, Flexbox, Grid and responsive design from Week 7.
- **Parts 3 to 5: Tailwind CSS.** You build a new page, `landing.html`, from a professional design, in light and dark mode, for phone, tablet and desktop, using Tailwind's utility classes from Week 8. In Part 5 you add your own CSS to Tailwind where utilities alone are not enough.

This lab covers two weeks of lectures and has two weeks to match. Start early: the landing page is the larger half.

Your repository already contains your Lab 6 site: the four pages as they were on `main` when you accepted this lab. If you had no Lab 6 repository, it contains a finished Lab 6 site instead. Either way, you style what is there.

By the end of this lab you can:

- write CSS rules in an external stylesheet, and predict which rule wins using the cascade and specificity
- control space with the box model, and make every box use `box-sizing: border-box`
- name your colours and spacing once as custom properties, and reuse them everywhere
- set readable type, with enough contrast for everyone
- lay out a header and navigation with Flexbox, and a page with Grid template areas
- build mobile first with `min-width` media queries and fluid sizes, so every page works from a phone to a laptop
- style forms and their states: hover, `:focus-visible` and `:user-invalid`
- set up Tailwind with npm, and put a design's colours and fonts into `@theme`
- read a design in Figma, export its images, and recreate it for phone, tablet and desktop with utility classes and responsive prefixes
- add a dark mode with Tailwind's `dark:` variant, and swap images between modes with `<picture>`
- extend Tailwind with `@apply`, `@utility` and plain CSS: pseudo-elements, counters, animation and `prefers-reduced-motion`

| Part | Task | Branch |
| --- | --- | --- |
| Setup | Install the CSS linter | `main` |
| 1 | CSS foundations: reset, tokens, type and links | `part1-css-base` |
| 2 | Layout and responsive pages, with Flexbox and Grid | `part2-css-layout` |
| 3 | The landing page in Tailwind: light mode | `part3-tailwind` |
| 4 | The landing page in dark mode | `part4-dark-mode` |
| 5 | Tailwind and your own CSS together | `part5-custom-css` |
| Reflection and Git | A handwritten reflection, branches and pull requests | Paper and Git |

### Read and watch as you reach each topic

| Before | Read | Watch |
| --- | --- | --- |
| Part 1 | [CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics) (MDN), [The cascade](https://web.dev/learn/css/the-cascade), [Specificity](https://web.dev/learn/css/specificity), [The box model](https://web.dev/learn/css/box-model), [Custom properties](https://web.dev/learn/css/custom-properties) (web.dev) | [CSS in 100 Seconds](https://www.youtube.com/watch?v=OEV8gMkCHXQ) (Fireship) |
| Part 2 | [Flexbox](https://web.dev/learn/css/flexbox), [Grid](https://web.dev/learn/css/grid) (web.dev), [CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout) (MDN), [Media queries](https://web.dev/learn/design/media-queries) (web.dev), [`:user-invalid`](https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid) (MDN) | |
| Part 3 | [Tailwind CLI installation](https://tailwindcss.com/docs/installation/tailwind-cli), [Theme variables](https://tailwindcss.com/docs/theme), [Responsive design](https://tailwindcss.com/docs/responsive-design), [Hover, focus and other states](https://tailwindcss.com/docs/hover-focus-and-other-states) (Tailwind docs), [Export from Figma](https://help.figma.com/hc/en-us/articles/360040028114) (Figma) | [Tailwind in 100 Seconds](https://www.youtube.com/watch?v=mr15Xzb1Ook) (Fireship) |
| Part 4 | [Dark mode](https://tailwindcss.com/docs/dark-mode) (Tailwind docs), [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme), [`<picture>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) (MDN) | |
| Part 5 | [Adding custom styles](https://tailwindcss.com/docs/adding-custom-styles) (Tailwind docs), [`::before`](https://developer.mozilla.org/en-US/docs/Web/CSS/::before), [CSS counters](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_lists/Using_CSS_counters), [`@keyframes`](https://developer.mozilla.org/en-US/docs/Web/CSS/@keyframes), [`prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) (MDN) | |

Some videos are a few years old or use a different example. The ideas are the same; where the code differs, follow this document and the lectures. Tailwind changed a lot in version 4: if a tutorial uses a `tailwind.config.js` file, it is for version 3, so follow the Tailwind docs linked above instead.

## What you are given

Accept the Lab 7 assignment on LabClassroom. Your new repository contains your Lab 6 site, plus these files.

| File | What it is | Do you edit it? |
| --- | --- | --- |
| `index.html`, `tasks.html`, `add-task.html`, `about.html` | Your Lab 6 pages | Only as "Changing your HTML" allows |
| `css/style.css` | Empty. Your stylesheet for Parts 1 and 2. | Yes |
| `design/README.md` | The link to the landing page design in Figma, and its credit | No |
| `images/landing/` | Empty. The images you export from the design go here. | Yes |
| `.stylelintrc.json` | The CSS linter's rules: the same rules your work is marked with | No |
| `.htmlvalidate.json` | The HTML validator's rules from Lab 6 | No |
| `README.md` | The headings you fill in | Yes |
| `instructions.md` | This file | No |

## Rules for every part

- This is individual work. You may use an AI tool to help you understand the assignment or a concept, for example to explain why a rule is not applying. You must write your own CSS, your own HTML and your own written answers, and you must be able to explain every line you submit.
- No `<style>` elements and no `style="..."` attributes. Parts 1 and 2 go in `css/style.css`. Parts 3 to 5 go in `landing.html` and `src/input.css`. No `<script>` elements. Do not use a CSS framework other than Tailwind, a UI kit, or a template, and do not copy code from Launch UI's own website or repository: you build the page from the Figma design.
- Keep the two worlds apart. The four Lab 6 pages load `css/style.css` only. `landing.html` loads `dist/output.css` only. Never link both from one page: Tailwind's reset would undo your Week 7 styles.
- Every page must still pass `npm run check` with no errors, `css/style.css` must pass `npm run lint` with no errors, and every page must keep a Lighthouse accessibility score of at least 90. Do not change `.htmlvalidate.json` or `.stylelintrc.json`.
- Use one branch per part: `part1-css-base`, `part2-css-layout`, `part3-tailwind`, `part4-dark-mode` and `part5-custom-css`. Create each branch from `main` after the previous part has been merged. Apart from the Setup commit, do not commit straight to `main`.
- Work through the parts in order. When you finish a part, open a pull request for its branch on GitHub and merge it into `main` there.
- Commit regularly, at least three times per part, and at least seven times in Part 3 (one per step), with messages that say what changed, for example `Lay out the header with Flexbox`.
- Push every branch. Your last push before the deadline is marked. Your branches, pull requests and commit history are part of your submission.

## Setup (do this first)

You need Node.js 22.22.2 or newer. Check with `node -v`. Do every step from the root of your repository, on `main`.

1. **Restore your Lab 6 tools.** Run `npm install`. It installs the validator and the server from your `package.json`. If your repository has no `package.json`, do Setup steps 1 to 4 of Lab 6 first.

2. **Install the CSS linter** as a dev dependency:

   ```
   npm install -D stylelint@18 stylelint-config-recommended@19
   ```

3. **Add the script.** Run:

   ```
   npm pkg set scripts.lint="stylelint css/style.css"
   ```

   | Command | What it does |
   | --- | --- |
   | `npm run check` | Checks every `.html` file, as in Lab 6 |
   | `npm run lint` | Checks `css/style.css` with the rules in `.stylelintrc.json`: no IDs in selectors, no `!important`, no colour names such as `red`, and no mistakes such as unknown properties or duplicate rules |
   | `npm run serve` | Serves the site at `http://localhost:3000` |

4. **Commit on `main`.** `git status` must not list `node_modules/`. Commit `package.json` and `package-lock.json` with the message `Set up the CSS linter`, and push.

## Changing your HTML

This lab is about CSS, so your Lab 6 pages keep their structure. You may:

- add `class` attributes to any element;
- add a `div` around elements purely for layout, where no semantic element fits;
- make the changes this document asks for by name: `class="home"`, the `.intro` wrapper and the table wrapper (Part 2), and the link to the landing page (Part 3);
- fix anything that stops a page passing `npm run check` or Lighthouse.

Do not remove content, rename pages, or change the `id`s, `name`s and link targets from Lab 6.

## The style guide

The four Lab 6 pages follow this style guide. You choose the details, such as exact sizes, shadows and how each part looks, but you use these tokens and keep every text colour readable.

### Tokens

Define these custom properties in `:root`, at the top of `css/style.css`, with these names. You may adjust a value, but keep the name and keep the contrast it needs.

| Custom property | Value | Used for |
| --- | --- | --- |
| `--color-navy` | `#0c1f4b` | Headings, the header's background, buttons |
| `--color-gold` | `#b08d57` | Accents only: borders, underlines, the current page marker. Never text on a light background: it fails contrast. |
| `--color-cream` | `#f6f5f1` | The page background |
| `--color-white` | `#ffffff` | Cards, the table, the form, text on navy |
| `--color-text` | `#2f3440` | Body text |
| `--color-muted` | `#5b6170` | Secondary text, such as captions |
| `--color-line` | `#e2ded4` | Borders and dividers |
| `--color-focus` | `#2b5bd7` | The focus outline |
| `--color-error` | `#b3261e` | Invalid form fields |
| `--font-body` | `system-ui, "Segoe UI", Roboto, sans-serif` | All text |
| `--font-display` | `Georgia, "Times New Roman", serif` | Headings |
| `--space-1` to `--space-6` | `0.25rem`, `0.5rem`, `1rem`, `1.5rem`, `2rem`, `3rem` | Padding, margins and gaps |
| `--radius` | `0.75rem` | Rounded corners |
| `--shadow` | `0 4px 12px rgb(12 31 75 / 0.08)` | Cards |

**Every colour is a token.** Write each colour value once, in `:root`. Everywhere else, use `var(--color-...)` or `var(--shadow)`. The linter refuses colour names such as `white`; `transparent` and `currentcolor` are allowed.

### Sizes

- Font sizes in `rem`, never `px`, so they follow the user's browser setting.
- No fixed widths in `px` on anything wider than an icon: use `%`, `rem`, `max-width`, `min()`, `fr` or `ch`.
- Body text at least `1rem`, with a `line-height` between 1.5 and 1.7, and paragraphs no wider than `65ch`.

### Contrast and focus

- Text has a contrast ratio of at least 4.5:1 against its background, and large headings at least 3:1. Check it in Chrome DevTools or with Lighthouse.
- Every link, button and form field shows a clear outline in `--color-focus` when reached with the keyboard, using `:focus-visible`. Never write `outline: none` without a replacement.

## Part 1: CSS foundations

Work on the `part1-css-base` branch. Everything in this part goes in `css/style.css`. Your pages already link it from Lab 6.

1. **A small reset**, at the top of the file, as in the lecture: `box-sizing: border-box` on `*, *::before, *::after`; `margin: 0` on `body`; and images that never overflow their box (`max-width: 100%`, `height: auto`, `display: block`).
2. **The tokens** from the style guide, in `:root`.
3. **The base text.** On `body`: `--font-body`, `--color-text` on `--color-cream`, a font size of `1rem` and a comfortable `line-height`. Headings in `--font-display` and `--color-navy`, with sizes in `rem` that get smaller from `h1` to `h3`. Paragraphs no wider than `65ch`.
4. **Links.** A colour from the tokens, a visible underline, and a hover state that changes more than the colour (such as the underline's thickness or offset).
5. **Focus.** A `:focus-visible` outline in `--color-focus` for every link, button and field, with an `outline-offset`.
6. **The skip link from Lab 6.** Hide `.skip-link` off-screen, and bring it back into view when it has focus. Do not use `display: none`: a hidden link can't receive focus.

Run `npm run lint` and fix every error. Then open each page: the content should look the same on every page, with readable text and clear links. Press Tab on each page: the skip link must appear first.

**Done when** all four pages share the reset, tokens, type, links and focus outline, the skip link appears on focus, and `npm run lint` and `npm run check` report no errors.

When you finish, open a pull request for `part1-css-base` and merge it into `main`.

## Part 2: Layout and responsive pages

Work on the `part2-css-layout` branch. Build mobile first: the styles with no media query are for a phone, and `min-width` media queries add layout as the screen grows. Use only `min-width` queries, with at least the breakpoint `64rem` (laptops); add `48rem` (tablets) where your pages need it.

1. **A fluid container.** Keep the content of `header`, `main` and `footer` centred with a comfortable maximum width that never touches the screen's edges, using `min()` and `margin-inline: auto`, for example `width: min(100% - 2rem, 70rem)`.
2. **The header.** A navy band with the logo and site name, and the navigation, laid out with Flexbox (`justify-content`, `align-items`, `gap`). The navigation's `ul` is a row of links with no bullets and no default padding. On a phone, the links wrap or stack below the site name: all four must stay visible and nothing may overflow. From `48rem` or `64rem`, the site name sits on the left and the navigation on the right. Text on navy uses `--color-white`.
3. **The current page.** Style `nav a[aria-current="page"]` so the current page stands out by more than colour, for example a gold underline or bottom border. Use the attribute selector, not a new class.
4. **The home page's layout.** Add `class="home"` to the `main` in `index.html`, and wrap everything before the `article` (the `h1`, the introduction and the in-page link) in `<div class="intro">`. Then make `.home` a grid with `grid-template-areas`. On a phone it is one column: the intro, then the `article` (the `plan` area), then the `aside` (the `related` area). From `64rem`, the intro runs across the top and the article and aside sit side by side below it, with the article wider (for example `2fr 1fr`). Change only `grid-template-areas` and `grid-template-columns` in the media query.
5. **Cards.** Style each `section` inside the article and the `aside` as a card: `--color-white` background, a border in `--color-line`, `--radius`, `--shadow` and padding from the spacing tokens. Use padding for space inside a card and `gap` or margin for space between cards.
6. **The tasks table.** Collapse the borders, give the cells padding, style the header row, and stripe the body rows with `tbody tr:nth-child(even)`. A table with five columns can't fit a phone, so wrap it in a box that scrolls sideways on its own, so the page itself never does:

   ```html
   <section class="table-wrap" aria-label="Tasks table" tabindex="0">
     <table>...</table>
   </section>
   ```

   Give `.table-wrap` `overflow-x: auto`. The `tabindex="0"` lets keyboard users scroll it; the `aria-label` tells a screen reader what it is.
7. **The Add task form.**
   - Each label sits above its field. Text fields, the `select` and the `textarea` take the full width of the form, up to a sensible maximum such as `30rem`.
   - The `fieldset` is styled as a group, and the three radio buttons sit in a row with their labels.
   - Every field shows the focus outline from Part 1 when reached with the keyboard.
   - A field the user filled in wrongly gets a `2px` border in `--color-error`, using `:user-invalid`, not `:invalid`: `:invalid` would mark every required field red before the user has typed anything.
   - The `Add task` button: navy with white text, rounded, at least `2.75rem` (44px) tall so it is easy to tap, with a hover state, the focus outline, and an `:active` state.
8. **Test every width.** In Chrome DevTools, open device mode (Ctrl+Shift+M). Check every page at 375px, 768px and 1280px, then drag the width slowly from 320px upwards and watch for the place where something breaks. At no width may a page scroll sideways. Zoom to 200%: everything must still be readable.
9. **Run Lighthouse** (Accessibility) on every page, and fix what it lists. Contrast problems are the most common: check every text colour against its background.

Add two screenshots of one page to the README under "Responsive pages": one at 375px and one at 1280px.

**Done when** every page works from 320px to 1280px without scrolling sideways, the header, the home page and the table behave as described at each width, the form behaves as described, every page scores at least 90 in Lighthouse, and `npm run lint` and `npm run check` report no errors.

When you finish, open a pull request for `part2-css-layout` and merge it into `main`.

## The landing page design

Parts 3 to 5 build `landing.html` from **Launch UI**, a landing page design from the Figma Community:

**[Open the Launch UI design in Figma](https://www.figma.com/design/e5HEzI74fwTt5HxWlfCSo8/Launch-UI-%E2%80%93-Landing-Page-Templates---Components--Community-?node-id=59-1928)**

### Getting your own copy

You need a copy of your own to inspect and export from. Open the link, then choose **Duplicate to your drafts** from the file's menu (the file name at the top). Work in your copy.

The design has two pages that matter to you:

| Figma page | What it shows |
| --- | --- |
| 🌝 Light mode | The page in light mode: Part 3 |
| 🌚 Dark mode | The same page in dark mode: Part 4 |

### Use the amber colours

Build the **amber** version of the design: its accent is a warm amber glow, and its colour theme is called **Ember** in Figma. It is the one on the Light mode and Dark mode pages, and the one shown below in dark mode at 1440px. The file has other colour versions too (on the pages after these, such as Fire, Ultraviolet, Titanium and Emerald): ignore them for now. A later lab uses them, when the page gets interactive.

![The Launch UI landing page in the amber (Ember) colours, in dark mode at 1440px](design/ember-dark-desktop.jpg)

### The font

The whole design uses **Inter**. The file has no font variable, so select any text layer and read its size, weight and line height under Typography in the right panel. You load Inter from Google Fonts in Part 3.


Each page has three frames:

| Frame | Width | In your classes |
| --- | --- | --- |
| Mobile | 393px | No prefix: the default |
| Tablet | 768px | `md:` |
| Desktop | 1440px | `lg:` |

Light and dark are the same layout with different colours: the colours are Figma variables with a Light mode and a Dark mode. If you copy frames into another file, they may lose their dark mode and show up light. Use the whole duplicated file, or select the frame and switch its variable mode in the right panel.

### The sections

Build every section, in this order. The headings are the design's own text.

| # | Section | Heading in the design |
| --- | --- | --- |
| 1 | Navbar | (logo, menu and buttons) |
| 2 | Hero | Give your big idea the website it deserves |
| 3 | Logos | Built with the best tools |
| 4 | Bento grid | Build a better website, faster. |
| 5 | Items | Everything you need. Nothing you don't. |
| 6 | Feature | Quality you can trust. And build on. |
| 7 | Tabs | Make the right impression |
| 8 | Testimonials | Loved by designers and developers across the planet |
| 9 | Pricing | Build your dream landing page, today. |
| 10 | FAQ | Questions and Answers |
| 11 | CTA | Start building |
| 12 | Footer | (links and copyright) |

You add one section of your own in Part 5: a "How it works" timeline, between the Bento grid and Items.

The text, the product and the brand on this page are Launch UI's. Keep the text as it is in the design; this page is practice, not part of your Study Planner. Credit the design in your README (the "Help and tools used" section).

### Reading and exporting

Measure in Figma rather than guessing: select a layer to read its size, spacing, colour, font and corner radius, and hold Alt to see the distance between layers. Then choose the closest Tailwind class: 24px of padding is `p-6`, 18px text is `text-lg`. A frame with auto layout is Flexbox: its direction, gap, padding and alignment map straight onto `flex`, `gap-*`, `p-*`, `items-*` and `justify-*`.

The illustrations (the dashboard, the globe, the glowing rings, the arc), the logos and the icons are images: you don't rebuild them in CSS. Export them from your copy of the design into `images/landing/`, as you learned in the Figma course:

- Icons, logos and line illustrations as **SVG**.
- The dashboard and anything with photos or soft glows as **PNG at 2x**.
- Every file smaller than **500 KB**. Give each a short, lowercase name with hyphens, such as `hero-dashboard.png`.
- Where an illustration looks different in dark mode, export both versions, such as `globe-light.svg` and `globe-dark.svg`. You use the dark ones in Part 4.

## Part 3: The landing page in Tailwind: light mode

Work on the `part3-tailwind` branch.

### Set up Tailwind

1. Install Tailwind and its command-line tool as dev dependencies:

   ```
   npm install -D tailwindcss@4 @tailwindcss/cli@4
   ```

2. Add the two scripts from the lecture:

   ```
   npm pkg set scripts.dev="tailwindcss -i src/input.css -o dist/output.css -w"
   npm pkg set scripts.build="tailwindcss -i src/input.css -o dist/output.css -m"
   ```

   | Command | What it does |
   | --- | --- |
   | `npm run dev` | Rebuilds `dist/output.css` every time you save. Keep it running in its own terminal while you work. |
   | `npm run build` | Builds one small, minified `dist/output.css`. Run it before every commit. |

3. Create `src/input.css`. It starts with `@import "tailwindcss";`, then an `@theme` block with the design's tokens (see below).
4. Commit `dist/output.css` along with your other files, so the page works when opened straight from the repository. Run `npm run build` before every commit so it is never out of date.

### Build the page

1. **The tokens.** Put the design's colours and font in `@theme` in `src/input.css`. Select a layer in Figma to see which colour variable it uses, and name your token after it, for example `--color-brand`. Use them as classes such as `bg-brand` and `text-brand`. Do not write colours as arbitrary values such as `bg-[#0c1f4b]`: every colour comes from `@theme` or from Tailwind's own palette. Arbitrary values are allowed for sizes the scale doesn't have, when the design needs them exactly. Load the design's font, Inter, from Google Fonts with a `link` in the `head`.
2. **The skeleton.** `landing.html` has the same skeleton as your other pages (`doctype`, `lang`, `charset`, viewport, its own `title`), but its stylesheet is `<link rel="stylesheet" href="dist/output.css">`, never `css/style.css` and never `src/input.css`. It keeps the Lab 6 essentials: a skip link as the first thing in `body`, a `header` with a `nav`, one `main` with `id="main"` that starts with the page's only `h1`, headings in order, and a `footer`. Each section of the design is a `section` with an `h2`, except the hero, which holds the `h1`.
3. **Every section of the design,** in order, at all three widths. Build the phone layout first, with no prefixes, then add `md:` and `lg:` classes for what changes. Use Flexbox (`flex`, `gap-*`, `items-*`, `justify-*`) for rows of things and Grid (`grid`, `grid-cols-*`, `col-span-*`) for layouts, as the design's auto layout suggests.
4. **States.** Every link and button has a `hover:` state and a `focus-visible:` outline. Show or hide anything the design shows or hides at a width with `hidden` and `md:block` or similar.
5. **Interactive parts without JavaScript.** The FAQ's questions open and close with `<details>` and `<summary>`. The Tabs section may show its first tab only. The navbar's menus may be plain links.
6. **Images.** Every image from `images/landing/` has `width`, `height` and fitting alt text; purely decorative images have `alt=""`.
7. **A link to the page.** In `index.html`, add a link to `landing.html` in the `aside`'s list of related links.

### Build it in seven steps

Build the page in these seven steps, in order. Each step ends with a screenshot and a commit:

| Step | Build | Screenshot file |
| --- | --- | --- |
| 1 | The skeleton and the navbar | `progress/step1.png` |
| 2 | The hero | `progress/step2.png` |
| 3 | Logos and the Bento grid | `progress/step3.png` |
| 4 | Items and the feature | `progress/step4.png` |
| 5 | Tabs and testimonials | `progress/step5.png` |
| 6 | Pricing and the FAQ | `progress/step6.png` |
| 7 | The CTA and the footer | `progress/step7.png` |

At the end of each step:

1. With `npm run dev` running, open `landing.html` in Chrome at **desktop width**: 1440px in device mode (Ctrl+Shift+M), or a full-screen window on a laptop. You build the phone layout first, so finish each step's `md:` and `lg:` classes before you take the screenshot.
2. Take a screenshot of the section or sections you just built, not the whole page: press Win+Shift+S and select them. Save it as the file in the table, in a `progress/` folder at the root of your repository. Keep each file smaller than 1 MB.
3. Show it in the README under "Progress", on its step's line, written exactly like this, with the `!` and no space before the `(`: `- Step 2: ![Hero](progress/step2.png)`. In VS Code you can paste the screenshot straight into `README.md` with Ctrl+V; then move the image file it creates into `progress/`, rename it, and fix the link to match.
4. Run `npm run build`, and commit the screenshot, the README and your code together, with a message that names the step, such as `Step 2: build the hero`.

Each screenshot must be committed in the same commit as the code it shows, one step at a time. Screenshots added all at once at the end don't count.

Compare your page with the design at every width, side by side, as you go. Then run `npm run check`, and Lighthouse on `landing.html`: it must score at least 90 for accessibility. Tailwind changes how things look, not what they mean.

Add three screenshots of `landing.html` in light mode to the README under "Landing page": at 375px, 768px and 1440px.

**Done when** `landing.html` matches the light design at all three widths, the README shows the seven progress screenshots, each committed with its step, the page uses only Tailwind classes and your `@theme` tokens, scores at least 90 in Lighthouse, `npm run check` reports no errors, and `dist/output.css` is up to date and committed.

When you finish, open a pull request for `part3-tailwind` and merge it into `main`.

## Part 4: The landing page in dark mode

Work on the `part4-dark-mode` branch. The page follows the visitor's system setting: light when their device is in light mode, dark when it is in dark mode. There is no toggle button, because this lab has no JavaScript.

1. **Dark tokens.** Add the design's dark-mode colours to `@theme`, with names that say what they are, such as `--color-surface-dark`. Switch the variable mode in Figma to read them.
2. **`dark:` classes.** Add a `dark:` class next to every colour class that changes in the dark design: backgrounds, text, borders, shadows and gradients, in every section and at every width. For example `bg-white dark:bg-surface-dark`.
3. **Images that change.** Where an illustration has a dark version, swap it with `<picture>`, so the browser downloads only the one it shows:

   ```html
   <picture>
     <source srcset="images/landing/globe-dark.svg" media="(prefers-color-scheme: dark)">
     <img src="images/landing/globe-light.svg" alt="" width="400" height="400">
   </picture>
   ```

4. **Check it.** In Chrome DevTools, open the Rendering panel (the ⋮ menu, More tools, Rendering), and set "Emulate CSS media feature prefers-color-scheme" to `dark`. Compare every section with the dark design at all three widths. Run Lighthouse with dark mode emulated: text must keep a contrast of at least 4.5:1 in dark mode too.

Add three screenshots of `landing.html` in dark mode to the README under "Landing page": at 375px, 768px and 1440px.

**Done when** `landing.html` matches the dark design at all three widths when the system is in dark mode and the light design when it is not, the images swap between modes, Lighthouse scores at least 90 in both modes, and `dist/output.css` is rebuilt and committed.

When you finish, open a pull request for `part4-dark-mode` and merge it into `main`.

## Part 5: Tailwind and your own CSS together

Work on the `part5-custom-css` branch. Utility classes cover most of a design, but not all of it. In this part you add CSS of your own to `src/input.css`, the three ways the lecture showed.

### 1. A component class with `@apply`

Your buttons probably repeat the same long class list. Move it into one class in `src/input.css`:

```css
@layer components {
  .btn {
    @apply ...; /* the utilities your buttons share */
  }
}
```

Use `class="btn"` on at least three buttons or button-style links in `landing.html`, in place of the repeated list. You may add a variant, such as `.btn-outline`, the same way. Hover and focus states can go inside the `@apply` too: `@apply hover:bg-... focus-visible:outline-2`.

### 2. A utility of your own with `@utility`

Create at least one utility that Tailwind doesn't have, with `@utility`, and use it in `landing.html`. For example, a comfortable reading width for the page's longer paragraphs:

```css
@utility content-narrow {
  max-width: 65ch;
}
```

### 3. A "How it works" timeline in plain CSS

This section is not in the design: you design it yourself, in the design's style, so it looks as if it belongs. Add it between the Bento grid and Items, with this text:

```html
<section class="how">
  <h2>How it works</h2>
  <ol class="timeline">
    <li class="timeline-step">
      <h3>Pick your sections</h3>
      <p>Choose the hero, features and pricing blocks your page needs.</p>
    </li>
    <li class="timeline-step">
      <h3>Make it yours</h3>
      <p>Set your colours and fonts once, and every section follows.</p>
    </li>
    <li class="timeline-step">
      <h3>Add your content</h3>
      <p>Replace the text and images with your own product's story.</p>
    </li>
    <li class="timeline-step">
      <h3>Launch</h3>
      <p>Build the CSS, publish the page and share the link.</p>
    </li>
  </ol>
</section>
```

Use the design's colours, fonts, spacing and corner radius, and make it work in light and dark mode like the rest of the page.

Style `.timeline` and `.timeline-step` with plain CSS in `src/input.css`, inside `@layer components` so that utility classes can still override it. The section's heading, spacing and text can use utilities in the HTML as usual, but these parts need real CSS:

| Requirement | How |
| --- | --- |
| Each step shows its number, 1 to 4, in a circle | A CSS counter: `counter-reset` on `.timeline`, `counter-increment` on each step, and `content: counter(...)` on `.timeline-step::before`. The numbers are not typed in the HTML. |
| A line joins the steps | A pseudo-element on `.timeline` (`::before` or `::after`), positioned with `position: absolute` inside the timeline (`position: relative`) |
| Vertical on phones and tablets, horizontal from `64rem` | A `min-width` media query in `src/input.css`: from `64rem`, the steps sit side by side in four columns and the line runs across |
| Each step appears with a short animation, one after the other | `@keyframes` (for example a fade and a small slide up), with a different `animation-delay` for each step using `:nth-child()` |
| No animation for users who ask for less motion | `@media (prefers-reduced-motion: reduce)` turns the animation off |
| Colours from your tokens, in both modes | Tailwind turns every `@theme` token into a CSS variable, so use `var(--color-brand)` and the like, not new colour values. For dark mode, a `@media (prefers-color-scheme: dark)` block in `src/input.css` swaps the timeline's colours. |

Write the timeline's CSS yourself, not with `@apply`: this part is about the CSS that utilities can't express well.

Test the animation, then turn on "Emulate CSS prefers-reduced-motion: reduce" in Chrome DevTools (the Rendering panel) and check that it stops. Check the timeline at 375px and 1440px, in light and dark mode, then run `npm run build`, `npm run check` and Lighthouse again.

**Done when** `landing.html` uses your `.btn` class at least three times and your own utility at least once, the timeline shows numbered steps joined by a line, vertical on phones and horizontal from `64rem`, it animates in and stops animating under reduced motion, and `dist/output.css` is rebuilt and committed.

When you finish, open a pull request for `part5-custom-css` and merge it into `main`.

## Reflection

When you finish, answer the four questions below by hand, on paper: two to four sentences each, on one or two pages. Write your name, student ID and the date at the top of each page, and number the answers. Photograph or scan each page, save them in a `reflection/` folder in your repository as `page1`, `page2` (`.jpg` or `.png`), and link them from your README.

We read for honesty and specifics, not length. "I did not understand X" is a good answer.

1. Find one place in `css/style.css` where two of your rules applied to the same element. Which one won, and why: specificity, order or inheritance?
2. You built a header and navigation in plain CSS (Part 2) and another in Tailwind (Part 3). Which was faster to write, which would be easier to change later, and why?
3. Which part of your timeline in Part 5 could you not have built with utility classes alone, and why?
4. Where did you stop in this lab, and what slowed you down?

The reflection is checked against your code. Pages that are typed instead of handwritten, or that are not about your own work, get no marks.

## Submission

Push all your branches to your assignment repository before the deadline: whatever is on GitHub at the deadline is what gets marked. Work pushed up to 5 hours after the deadline is still accepted, with 20% of the marks taken off.

Your repository must contain:

- the four styled pages and `css/style.css`;
- `landing.html`, `src/input.css`, an up-to-date `dist/output.css`, the design's images in `images/landing/` and the seven progress screenshots in `progress/`;
- a filled-in `README.md`: your name and student ID, what works, where you stopped, the responsive screenshots of one CSS page, the six landing page screenshots (light and dark, at three widths), your Lighthouse scores, links to your reflection pages, the help and tools you used with the credit for the Launch UI design, and the plagiarism pledge;
- the photos of your handwritten reflection in `reflection/`.

It must not contain `node_modules/`.

You may be asked to explain any part of your CSS in a short check during the online tutorial. Your marks may be reduced if you cannot explain work you submitted.
