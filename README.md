# unslop

**50 rules that stop your AI from making slop UI.** One file. Works with any AI tool that can read your project.

<table><tr><td><a href="cards/09-rules-17-18.png"><img src="cards/09-rules-17-18.png" alt="Rules 17 and 18, shown as wrong and right examples" width="240"></a></td><td><a href="cards/14-rules-27-28.png"><img src="cards/14-rules-27-28.png" alt="Rules 27 and 28, shown as wrong and right examples" width="240"></a></td><td><a href="cards/05-rules-9-10.png"><img src="cards/05-rules-9-10.png" alt="Rules 9 and 10, shown as wrong and right examples" width="240"></a></td><td><a href="cards/21-rules-41-42.png"><img src="cards/21-rules-41-42.png" alt="Rules 41 and 42, shown as wrong and right examples" width="240"></a></td></tr></table>

## Use it

**1.** Add [`UNSLOP.md`](UNSLOP.md) to your project root:

```bash
curl -O https://raw.githubusercontent.com/owklama/unslop/main/UNSLOP.md
```

**2.** Tell your AI:

> Follow UNSLOP.md for all UI work. Before you finish, run the final check and fix every fail.

**Already have an app?** Use this instead:

> Audit this app against UNSLOP.md. List every violation with its file and rule number, worst first. Then fix them one screen at a time.

## The rules

| Topic | What it covers | Rules |
|---|---|---|
| [**Plan**](UNSLOP.md#plan) | Design patterns, visual noise, consistency, reuse components | 1–4 |
| [**Words**](UNSLOP.md#words) | Helper text, plain copy, button labels, AI words, jargon, error messages, odd characters | 5–11 |
| [**Data**](UNSLOP.md#data) | Invented numbers, one format, tabular figures, step numbers | 12–15 |
| [**Decoration**](UNSLOP.md#decoration) | Accent borders, glows and gradients, emoji as icons, sparkles icon, eyebrow labels, grid backgrounds, button arrows, fake photos, too many borders | 16–24 |
| [**Emphasis**](UNSLOP.md#emphasis) | Color with meaning, status badges, live dots, one primary button | 25–28 |
| [**Layout**](UNSLOP.md#layout) | Type scale, alignment, page width, nested corners | 29–32 |
| [**Interaction**](UNSLOP.md#interaction) | Nested modals, toasts, hit area, hover state, layout shift, scrollbars, skeletons, entrance animation | 33–40 |
| [**Character**](UNSLOP.md#character) | Visual anchor, beige theme, filters in the URL, separator characters, squeezed text, controls in place, greetings, grouping, default font and icons, logos | 41–50 |

Every rule has a Don't and a Do. The file also has exceptions, CSS for the tricky ones and a final check.

## See all 50

<details>
<summary><b>Open the 25 cards</b></summary>

<table>
<tr><td><a href="cards/01-rules-1-2.png"><img src="cards/01-rules-1-2.png" alt="Rules 1 and 2, shown as wrong and right examples" width="240"></a></td><td><a href="cards/02-rules-3-4.png"><img src="cards/02-rules-3-4.png" alt="Rules 3 and 4, shown as wrong and right examples" width="240"></a></td><td><a href="cards/03-rules-5-6.png"><img src="cards/03-rules-5-6.png" alt="Rules 5 and 6, shown as wrong and right examples" width="240"></a></td><td><a href="cards/04-rules-7-8.png"><img src="cards/04-rules-7-8.png" alt="Rules 7 and 8, shown as wrong and right examples" width="240"></a></td></tr>
<tr><td><a href="cards/05-rules-9-10.png"><img src="cards/05-rules-9-10.png" alt="Rules 9 and 10, shown as wrong and right examples" width="240"></a></td><td><a href="cards/06-rules-11-12.png"><img src="cards/06-rules-11-12.png" alt="Rules 11 and 12, shown as wrong and right examples" width="240"></a></td><td><a href="cards/07-rules-13-14.png"><img src="cards/07-rules-13-14.png" alt="Rules 13 and 14, shown as wrong and right examples" width="240"></a></td><td><a href="cards/08-rules-15-16.png"><img src="cards/08-rules-15-16.png" alt="Rules 15 and 16, shown as wrong and right examples" width="240"></a></td></tr>
<tr><td><a href="cards/09-rules-17-18.png"><img src="cards/09-rules-17-18.png" alt="Rules 17 and 18, shown as wrong and right examples" width="240"></a></td><td><a href="cards/10-rules-19-20.png"><img src="cards/10-rules-19-20.png" alt="Rules 19 and 20, shown as wrong and right examples" width="240"></a></td><td><a href="cards/11-rules-21-22.png"><img src="cards/11-rules-21-22.png" alt="Rules 21 and 22, shown as wrong and right examples" width="240"></a></td><td><a href="cards/12-rules-23-24.png"><img src="cards/12-rules-23-24.png" alt="Rules 23 and 24, shown as wrong and right examples" width="240"></a></td></tr>
<tr><td><a href="cards/13-rules-25-26.png"><img src="cards/13-rules-25-26.png" alt="Rules 25 and 26, shown as wrong and right examples" width="240"></a></td><td><a href="cards/14-rules-27-28.png"><img src="cards/14-rules-27-28.png" alt="Rules 27 and 28, shown as wrong and right examples" width="240"></a></td><td><a href="cards/15-rules-29-30.png"><img src="cards/15-rules-29-30.png" alt="Rules 29 and 30, shown as wrong and right examples" width="240"></a></td><td><a href="cards/16-rules-31-32.png"><img src="cards/16-rules-31-32.png" alt="Rules 31 and 32, shown as wrong and right examples" width="240"></a></td></tr>
<tr><td><a href="cards/17-rules-33-34.png"><img src="cards/17-rules-33-34.png" alt="Rules 33 and 34, shown as wrong and right examples" width="240"></a></td><td><a href="cards/18-rules-35-36.png"><img src="cards/18-rules-35-36.png" alt="Rules 35 and 36, shown as wrong and right examples" width="240"></a></td><td><a href="cards/19-rules-37-38.png"><img src="cards/19-rules-37-38.png" alt="Rules 37 and 38, shown as wrong and right examples" width="240"></a></td><td><a href="cards/20-rules-39-40.png"><img src="cards/20-rules-39-40.png" alt="Rules 39 and 40, shown as wrong and right examples" width="240"></a></td></tr>
<tr><td><a href="cards/21-rules-41-42.png"><img src="cards/21-rules-41-42.png" alt="Rules 41 and 42, shown as wrong and right examples" width="240"></a></td><td><a href="cards/22-rules-43-44.png"><img src="cards/22-rules-43-44.png" alt="Rules 43 and 44, shown as wrong and right examples" width="240"></a></td><td><a href="cards/23-rules-45-46.png"><img src="cards/23-rules-45-46.png" alt="Rules 45 and 46, shown as wrong and right examples" width="240"></a></td><td><a href="cards/24-rules-47-48.png"><img src="cards/24-rules-47-48.png" alt="Rules 47 and 48, shown as wrong and right examples" width="240"></a></td></tr>
<tr><td><a href="cards/25-rules-49-50.png"><img src="cards/25-rules-49-50.png" alt="Rules 49 and 50, shown as wrong and right examples" width="240"></a></td></tr>
</table>

</details>

## Credit

The rules come from the video series "How to unslop your UI" by [@gkurttech](https://x.com/gkurttech): [part 1](https://x.com/gkurttech/status/2136014514784989589), [part 2](https://x.com/gkurttech/status/2136422260567314558), [part 3](https://x.com/gkurttech/status/2137095387035128179), [part 4](https://x.com/gkurttech/status/2137453999968153607), [part 5](https://x.com/gkurttech/status/2137800281685471526). Watch it, it's great.

The wording, examples, code and cards are by [@owklama](https://x.com/owklama).
