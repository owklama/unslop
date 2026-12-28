# UNSLOP.md, Part 1

10 rules for UI that doesn't look AI-generated.

**How to use:** put this file in your project root and tell your AI: *"Follow UNSLOP.md for all UI work. Before you finish, run the final check and fix every fail."*

**Priority:** accessibility first, then the project's design system, then this file.

---

## 1. Accent border
The colored stripe on the side of a card. It adds color but no meaning.

| Don't | Do |
|---|---|
| `border-left: 4px solid` on cards, rows or callouts | Separate items with 8–16px of space or a 1px neutral divider |
| A different stripe color for each row | One quiet background for the whole list |
| A stripe to mark the selected item | A background tint plus bolder text |

**Exception:** color that carries real meaning, such as calendar categories. Pair it with a label.

## 2. Helper text
The small gray text that explains a field. Most of it repeats the label.

| Don't | Do |
|---|---|
| Email: "Enter your email address" | Email, with nothing under it |
| "Click the button below to save" | A button that says "Save changes" |
| Hide a rule until the form fails | "At least 12 characters", shown up front |

**Keep it only for** a format, a limit, a cost or a consequence.

## 3. Nested modal
A popup on top of another popup. People lose track of where they are.

| Don't | Do |
|---|---|
| Open a modal from a modal | Swap the content inside the same modal, with a Back button |
| A second popup to pick a person | An autocomplete field in the form |
| "Are you sure?" for small actions | Do it right away and offer Undo |
| A long form in a modal | A full page |

**Exception:** one confirmation before something permanent, such as deleting an account.

## 4. Microcopy
The small words on buttons, titles and errors. They are instructions, not marketing.

| Don't | Do |
|---|---|
| Title: "Your sound, reborn" | Title: "Songs" |
| Button: "Begin the journey", "Submit", "OK" | Button: verb + thing, such as "Add song" |
| "Oops! Something went wrong" | "Card declined. Try another card." |
| "Seamless", "effortless", "supercharge" | Say what it does |

**Use one word per action.** If it's "Delete" on the button, it's "Delete" in the dialog too.

## 5. Visual noise
Everything on screen that nobody needs. AI adds it to fill space.

| Don't | Do |
|---|---|
| "Welcome back, Sam!" above the work | Start with the work |
| Three stat cards on every page | A number only if someone acts on it |
| A card inside a card inside a card | One container, then spacing |
| An icon beside every label | Icons only where they speed up scanning |
| Made-up metrics, logos or reviews | Real data, or a marked placeholder |

**Before designing,** finish this sentence: "People open this screen to ___." Cut what doesn't help.

## 6. Status badge
A small colored label that shows status. If every row has one, none stands out.

| Don't | Do |
|---|---|
| A green "Active" on every row | Leave normal rows plain |
| Five badge colors in one table | Badge only what needs action: "Overdue", "Failed" |
| A colored dot with no text | Color plus a word |

**Exception:** when comparing status is the point of the screen, use a plain text column.

## 7. Layout shift
When the page jumps while it loads, and people click the wrong thing.

| Don't | Do |
|---|---|
| Images with no size | `width` and `height`, or `aspect-ratio` |
| Push content down with a late banner | Reserve the space, or overlay it |
| A button that resizes when it says "Saving…" | Keep the button's width fixed |

```css
.cover { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }
```

**Target:** a CLS score of 0.1 or less.

## 8. Hit area
The part you can actually click. It's often far smaller than it looks.

| Don't | Do |
|---|---|
| A tiny "View" link at the end of a row | Make the whole row open the item |
| `onClick` on a `div` | A real `<a>` or `<button>` |
| A bare 16px icon button | A 16px icon inside a 44×44px target |
| `outline: none` | A visible `:focus-visible` ring |

```css
/* One real link that covers the whole row */
.row { position: relative; }
.row a::after { content: ""; position: absolute; inset: 0; }
```

**If the row has other buttons,** give them `position: relative; z-index: 1` so they stay clickable.

## 9. Design pattern
A layout people already know. Familiar beats clever on everyday screens.

| Don't | Do |
|---|---|
| Invent a new checkout, sign in or settings page | Check how three popular apps in the category do it |
| Copy one app's look | Copy the structure they share |
| Put the total far from "Pay" | Fields, then the total, then the button |
| Rebuild selects and date pickers from scratch | Native controls or a tested library |

**Spend your originality** on the one thing your product does differently.

## 10. Skeleton
Gray shapes you see while content loads. They only help if they match what comes next.

| Don't | Do |
|---|---|
| Spinner, then skeleton, then another skeleton | One skeleton, then the content |
| Gray boxes that look nothing like the page | Same size, position and row count as the real content |
| Show it for a split second | Wait about 300ms before showing it |
| Leave it running when loading fails | Show the error and a Retry button |

**Respect** `prefers-reduced-motion`: turn off the shimmer.

---

## Final check
Look at the finished screen, not the code. Fix every "no".

- [ ] Can a new person say what this screen is for in 3 seconds?
- [ ] Is there one main button, and does it say what happens?
- [ ] Does every line of text say something new?
- [ ] Does color always mean something?
- [ ] Are badges only on the exceptions?
- [ ] Does everything stay still while it loads?
- [ ] Does it work with only a keyboard, and at 375px wide?
- [ ] Are the empty, loading and error states done?

**Then delete one more thing.** If nobody would miss it, it was slop.
