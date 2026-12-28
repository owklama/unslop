# unslop

Rules that stop your AI from making slop UI. New parts get added here.

| Part | What's inside |
|---|---|
| [**Part 1**](part-1/UNSLOP.md) | 10 rules: accent borders, helper text, nested modals, microcopy, visual noise, badges, layout shift, hit area, design patterns, skeletons |

## Use it

1. Run this in your project root:

   ```bash
   curl -s https://raw.githubusercontent.com/owklama/unslop/main/part-1/UNSLOP.md >> UNSLOP.md
   ```

   When a new part comes out, run its command too. It gets added to the same file.

2. Tell your AI:

   > Follow UNSLOP.md for all UI work. Before you finish, run the final check and fix every fail.

## Part 1

| # | Term | The slop | The fix |
|---|---|---|---|
| 1 | **Accent border** | Colored stripes on every card | Spacing or a thin divider |
| 2 | **Helper text** | Text that repeats the label | Only what people can't guess |
| 3 | **Nested modal** | A popup on a popup | Finish the task in one place |
| 4 | **Microcopy** | "Begin the journey" | "Add song" |
| 5 | **Visual noise** | Greetings, stat cards, extra icons | Only what helps the main task |
| 6 | **Status badge** | A badge on every row | A badge only on the problem |
| 7 | **Layout shift** | The page jumps while it loads | Space reserved up front |
| 8 | **Hit area** | A tiny "View" link | The whole row is clickable |
| 9 | **Design pattern** | A checkout nobody has seen before | A layout people already know |
| 10 | **Skeleton** | Gray boxes that match nothing | The same shape as the real content |

[**Read the full rules, with do's and don'ts →**](part-1/UNSLOP.md)

Part 1 is a companion to the video "How to unslop your UI, Part 1" by [@gkurttech](https://x.com/gkurttech).
