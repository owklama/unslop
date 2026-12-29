# UNSLOP.md

50 rules that stop your AI from making slop UI. All five parts, in one file.

**How to use:** put this file in your project root and tell your AI:

> Follow UNSLOP.md for all UI work. Before you finish, run the final check and fix every fail.

**Fixing an existing app?** Use this instead:

> Audit this app against UNSLOP.md. List every violation with its file and rule number, worst first. Then fix them one screen at a time.

**If rules conflict:** accessibility first, then the project's design system, then this file.

**Contents:** [Plan](#plan) · [Words](#words) · [Data](#data) · [Decoration](#decoration) · [Emphasis](#emphasis) · [Layout](#layout) · [Interaction](#interaction) · [Character](#character) · [Final check](#final-check)

---

## Plan
Do this before you write any code.

| # | Rule | Don't | Do |
|---|---|---|---|
| 1 | **Design patterns** | Invent a new checkout, sign in or settings page | Look at three real apps in the category and copy the structure they share |
| 2 | **Visual noise** | Fill space with greetings, stat cards and extra filters | Finish the sentence "People open this screen to ___" and cut what doesn't help |
| 3 | **Consistency** | Give each screen its own title size, spacing and button position | Same header, spacing, time format and button placement on every screen |
| 4 | **Reuse components** | A switch here, a Yes/No dropdown there, for the same choice | One component per job. Search the codebase before you build a new one |

**Then do a second pass.** Critique your own screen and delete more.

## Words

| # | Rule | Don't | Do |
|---|---|---|---|
| 5 | **Helper text** | Email: "Enter your email address" | Email, with nothing under it |
| 6 | **Plain copy** | Title: "Your sound, reborn" | Title: "Songs" |
| 7 | **Button labels** | "Submit", "OK", "Confirm" | Verb + thing: "Send invite", "Delete file" |
| 8 | **AI words** | "Seamless", "effortless", "unlock", "elevate", "supercharge", "cutting-edge" | Delete the word. If nothing is left, say what the feature does |
| 9 | **Jargon** | "Sync failed: invalid token" | "You were signed out. Sign in to keep syncing." |
| 10 | **Error messages** | "Oops! Something went wrong" + "Try again" | What happened + how to fix it: "That file is over 10 MB. Choose a smaller one." |
| 11 | **Odd characters** | `§`, `¶`, long dashes and "…" used as decoration | Plain punctuation and short sentences |

**Keep helper text only for** a format, a limit, a cost or a consequence, and show it before the form fails.
**Use one word per action.** If the button says "Delete", so does the dialog.

## Data

| # | Rule | Don't | Do |
|---|---|---|---|
| 12 | **Invented numbers** | "10,000+ happy users", "99.9% uptime", "10x faster" | Real data only. No data yet? Show the product, or a clearly marked placeholder |
| 13 | **One format** | "Jan 4", "05/01/27" and "2027-01-06" in one column | One date format and one money format everywhere, from one shared function |
| 14 | **Tabular figures** | Prices that don't line up | Right-align numbers, same decimals, equal-width digits |
| 15 | **Step numbers** | 01, 02, 03 on a list of features | Number only real steps, where order matters |

```css
.amount { text-align: right; font-variant-numeric: tabular-nums; }
```

## Decoration
The quickest giveaways. If it carries no meaning, remove it.

| # | Rule | Don't | Do |
|---|---|---|---|
| 16 | **Accent borders** | A colored stripe on the left of every card | Space or a thin neutral divider |
| 17 | **Glows and gradients** | Purple to pink backgrounds, glowing buttons, gradient text | Flat color and strong contrast |
| 18 | **Emoji as icons** | 🚀 ⚡ 🎯 next to features or menu items | One icon set, with one size and stroke width |
| 19 | **Sparkles icon** | ✨ on anything that uses AI | A label that says what it does: "Summarize" |
| 20 | **Eyebrow labels** | A small pill above the headline: "● REIMAGINED" | Start with the headline |
| 21 | **Grid backgrounds** | Faint grid lines or dots behind the hero | A plain background, or a real picture of the product |
| 22 | **Button arrows** | "Get started →" | "Get started" |
| 23 | **Fake photos** | Gradient hills and circles where a photo should be | A real photo, or a neutral placeholder marked "Photo" |
| 24 | **Too many borders** | A box inside a box inside a box | One container at most. Group with spacing and headings |

**Exceptions:** stripes are fine when color has a meaning, such as calendar categories. Emoji are fine in content people write. An arrow is fine when it shows direction, such as "Next" or a link that opens another site.

## Emphasis
If everything stands out, nothing does.

| # | Rule | Don't | Do |
|---|---|---|---|
| 25 | **Color with meaning** | A different icon color for every row | Neutral by default. Color for one action, a state or a warning |
| 26 | **Status badges** | A green "Active" on every row | A badge only on the exception: "Overdue" |
| 27 | **Live dots** | A pulsing green dot on things that aren't live | A dot only for something happening right now, driven by real data |
| 28 | **One primary button** | Three filled buttons in a row | One filled button per view. The rest are quiet |

**Never rely on color alone.** Pair it with a word or an icon.

## Layout

| # | Rule | Don't | Do |
|---|---|---|---|
| 29 | **Type scale** | Seven text sizes on one card | Two or three sizes per view. Use weight and color for the rest |
| 30 | **Alignment** | Labels, fields and buttons that are a few pixels off | One left edge for everything, set by the container |
| 31 | **Page width** | Content that jumps in and out between tabs | One shared container width for all pages of the same kind |
| 32 | **Nested corners** | The same radius on a card and the image inside it | Inner radius = outer radius − padding, and never below 0 |

```css
.card { --r: 20px; --p: 8px; border-radius: var(--r); padding: var(--p); }
.card img { border-radius: max(0px, calc(var(--r) - var(--p))); }
```

## Interaction

| # | Rule | Don't | Do |
|---|---|---|---|
| 33 | **Nested modals** | Open a modal from a modal | Finish inside the first one: an inline field, a second step or a full page |
| 34 | **Toasts** | "Success! Setting updated" after flipping a switch | Let the change speak for itself. Toast only what people can't see, or to offer Undo |
| 35 | **Hit area** | A tiny "View" link at the end of a row | The whole row is clickable. Targets are at least 44×44px |
| 36 | **Hover state** | Clickable rows that look dead under the cursor | A light background on hover, and a clear `:focus-visible` ring for keyboards |
| 37 | **Layout shift** | Images with no size, banners that push content down | Reserve the space first. Keep CLS at 0.1 or less |
| 38 | **Scrollbars** | Content that jumps sideways when the scrollbar appears | A stable gutter and a thin, neutral scrollbar that stays visible |
| 39 | **Skeletons** | Several loading states, none shaped like the page | One skeleton that matches the real layout, shown only after about 300ms |
| 40 | **Entrance animation** | Every section fades in as you scroll | Show content right away. Animate only to explain a change, in 200ms or less |

```css
/* 35 and 36: one real link covers the whole row */
.row { position: relative; }
.row a::after { content: ""; position: absolute; inset: 0; }
.row:hover { background: rgb(0 0 0 / 0.04); }

/* 37: reserve space for images */
.cover { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }

/* 38: no jump when the scrollbar appears */
.scroll { overflow-y: auto; scrollbar-gutter: stable; scrollbar-width: thin; }

/* 40: respect people who turn motion off */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
}
```

**Exception to 33:** one confirmation before something permanent, such as deleting an account.
**Buttons inside a clickable row** need `position: relative; z-index: 1` so they stay clickable.

## Character
Rules 1 to 40 remove the slop. These make the screen feel designed.

| # | Rule | Don't | Do |
|---|---|---|---|
| 41 | **Visual anchor** | A page where every block has the same size and weight | One big focal point, such as a real photo, a key number or the product. Everything else is smaller |
| 42 | **Beige theme** | Cream background, serif title, terracotta button. It's the new purple gradient | Colors that come from the brand or the subject |
| 43 | **Filters in the URL** | Filters that vanish on refresh or when someone shares the link | Keep filters, sorting, tabs and page number in the URL: `/shoes?size=42&sort=price` |
| 44 | **Separator characters** | "Drama · 2h 10m \| PG" | Columns, spacing or separate lines |
| 45 | **Squeezed text** | Text broken into one word per line because a control takes the space | Text gets the flexible width, the control stays compact |
| 46 | **Controls in place** | A "Quick actions" box far from the things it changes | "Edit" right next to the thing it edits |
| 47 | **Greetings** | "Good morning, Sam 👋" as the page title | The most useful fact: "5 orders to pack" |
| 48 | **Grouping** | The same gap between everything | Small gaps inside a group, big gaps between groups: 8px, 24px, 48px |
| 49 | **Default font and icons** | The font and icon set every template ships with | A typeface and icons that fit the product, with matching weight |
| 50 | **Logos** | A long text list of well-known apps | A grid of their logos, which people spot faster |

```css
/* 45: text takes the free space, the control keeps its own size */
.setting { display: flex; gap: 16px; align-items: center; }
.setting > .text { flex: 1 1 0; min-width: 0; }
.setting > .control { flex: none; }
```

**Exceptions:** beige and default fonts are fine when they really are the brand. Keep the name next to a logo people may not know, and always give logos an accessible name (`alt` or `aria-label`).

---

## Final check
Look at the finished screen, not the code. Fix every "no".

**Look**
- [ ] No gradients, glows, sparkles, emoji icons, grid backgrounds, colored stripes or default beige?
- [ ] Is there one thing the eye lands on first?
- [ ] Is there one primary button, and does color always mean something?
- [ ] Do edges, numbers and page widths line up exactly?
- [ ] Does this screen look like it belongs to the same app as the others?

**Words and data**
- [ ] Does every line of text say something new, in words a customer would use?
- [ ] Does every button say what it does?
- [ ] Is every number, photo and review real or clearly marked as a placeholder?

**Behavior**
- [ ] Does everything stay still while it loads and scrolls?
- [ ] Do filters and tabs survive a refresh and a shared link?
- [ ] Does it work with only a keyboard, and at 375px wide?
- [ ] Are the empty, loading and error states done?

**Then delete one more thing.** If nobody would miss it, it was slop.

---

**Credit:** the 50 rules come from the video series "How to unslop your UI" by [@gkurttech](https://x.com/gkurttech): [part 1](https://x.com/gkurttech/status/2136014514784989589), [part 2](https://x.com/gkurttech/status/2136422260567314558), [part 3](https://x.com/gkurttech/status/2137095387035128179), [part 4](https://x.com/gkurttech/status/2137453999968153607), [part 5](https://x.com/gkurttech/status/2137800281685471526). Watch it to see every fix in action. The wording, examples and code here are by [@owklama](https://x.com/owklama).
