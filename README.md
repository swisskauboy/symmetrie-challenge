# Symmetrie-Challenge · *Mirror, Mirror*

A small browser app for running the **grid symmetry task** from Adams, Converse, Hales & Klotz (*Nature*, 2021) in workshops, live or remote. Participants make an asymmetric pattern symmetric as fast as possible, or with as few clicks as possible. Most of them add squares, even though removing a few would be much quicker. The app then shows them what they did and asks them to reflect on it.

- One self-contained `index.html`: no installation, no build step, no server
- German and English, switchable with flags
- Variant, pattern and language are chosen through the link, so a facilitator can hand different groups different versions
- Nothing is stored or sent anywhere. Participants copy their result and paste it into the chat themselves.

**Try it:** <https://aragost.com/symmetrie-challenge/> (German) · <https://aragost.com/symmetrie-challenge/#zeit-1d-en> (English)

**Background article (LinkedIn):** <https://lnkd.in/p/erQrRmV3>

| Before the start | After a purely additive solution |
|---|---|
| ![Start screen with the empty grid, mirror axes and four numbered steps](docs/screenshot-start.png) | ![Result screen: 12 squares filled, none emptied; the shortest solution would have been 4 clicks](docs/screenshot-result.png) |

---

## Why we add when we could subtract

### The finding

When people try to improve something (an object, a text, a process, an organisation), they search their minds for possible changes. Adams and colleagues asked whether people are as likely to consider changes that **take something away** as changes that **add something**. Their answer, across observational studies and eight experiments with Lego structures, mini-golf designs, recipes, essays, travel itineraries and abstract grid patterns, is no:

> "Here we show that people systematically default to searching for additive transformations, and consequently overlook subtractive transformations."
> — Adams et al. (2021), abstract

A few numbers from the paper:

- **Observational studies.** When people changed grid patterns to make them symmetrical, only 20% of those who favoured one approach (18 of 91) favoured subtraction, even though it took the same effort. Of 651 improvement ideas sent to an incoming university president that could be coded as additive or subtractive, only 11% were subtractive.
- **Lego (experiment 1).** Participants had to stabilise a Lego platform that rested on a single corner brick. Every added brick cost ten cents, but simply removing the corner brick solved the problem. Without a hint, 41% found the subtractive solution. With the hint "removing pieces is free", 61% found it.
- **Mini golf (experiments 2–4).** Participants listed ideas to improve a mini-golf hole. Without a hint, 28% came up with at least one subtractive idea. Reminded that they "can add things to the hole or take them away", 43% did (experiments 2 and 3 combined).
- **Grid task (experiments 5–8).** This is the task this app reproduces (see below).

### Why it happens: subtraction is not rejected, it is never considered

The authors explain the effect with **heuristic search**. To manage the cognitive burden of searching through all possible changes, people consider only a few promising ideas, and additive ideas come to mind first. Subtractive options are not judged and rejected; most of the time they are simply never thought of. The evidence for this explanation comes from three levers that each changed the rate of subtractive solutions:

| Lever | Effect on subtraction | Experiments |
|---|---|---|
| A **cue** that subtraction is possible | more subtraction | 1–4 |
| **Repeated opportunities** to notice that adding is clumsy (practice grids) | more subtraction (49% → 63%) | 5 |
| Higher **cognitive load** (a concurrent head-movement or digit-search task) | less subtraction (2.76 → 2.45 of 4 puzzles solved subtractively) | 6–8 |

Or, in the paper's words: "Defaulting to searches for additive changes may be one reason that people struggle to mitigate overburdened schedules, institutional red tape and damaging effects on the planet."

### Why this matters in organisations

New processes, approval steps, reports, meetings, tools and features are easy to add and rarely removed. Each addition seems reasonable on its own; together they produce the overloaded calendars and red tape everyone complains about. Leidy Klotz develops this argument for design, organisations and everyday life in his book *Subtract: The Untapped Science of Less* (2021). For more background, see the LinkedIn article linked above.

The point of this exercise is not to prove the effect scientifically. It is to let people **experience** it in about two minutes, so that the discussion afterwards starts from their own behaviour rather than from a slide.

### Critique and replications

The effect is well documented, but not universal. Take it as a strong tendency, not a law:

- **Fischer et al. (2021)** argue that the wording of the instructions and the design of the stimuli may have nudged participants towards adding ("More instructions make fewer subtractions").
- **Juvrud, Myers & Nyström (2024)** replicated the Lego and grid tasks with adults in Sweden and the USA and with children. They found that subtraction neglect depends on **task, culture and age**; 9–10-year-olds were more likely than adults to overlook subtraction. For the grid task they also discuss a perceptual explanation: people may see the extra block as part of a shape and "complete" it on the other three sides (Gestalt completion).
- **Meyvis & Yoon (2021)** summarise the original study in *Nature* News & Views and point out that the tendency can be overcome with deliberate effort to consider less intuitive solutions.

For a workshop this is useful rather than a problem: whether people add, and why, is exactly what the group should talk about.

---

## The grid task

In experiments 5–8 participants saw a 10 × 10 grid of white and green squares. Clicking a square toggled its colour. The task was to make the pattern "perfectly symmetrical from left to right, and from top to bottom", and participants were told: "Obviously, there are many technically correct solutions to this puzzle. However, your challenge is to make it symmetrical using the fewest possible mouse clicks."

Every pattern consisted of a symmetric figure plus a few extra squares in **one quadrant**. Because the grid has an even size, no square lies on an axis, so every square belongs to a group of four mirror images. An extra square that sits alone in its group can be fixed in two ways: remove it (1 click) or add its three mirror images (3 clicks). In all patterns of this app, subtracting is therefore three times cheaper than adding.

This app offers three patterns:

| Link key | Pattern | Remove | Add only |
|---|---|---|---|
| `1d` (default) | Original pattern from Fig. 1d of the paper (the critical trial in experiment 5): a cross with an extra 2 × 2 block in the top-left corner | 4 clicks | 12 clicks |
| `1c` | Original pattern from Fig. 1c: three bars with an extra 2 × 3 block in the top-right quadrant | 6 clicks | 18 clicks |
| `eigen` | Own pattern: four extra squares spread across all four quadrants instead of one block | 4 clicks | 12 clicks |

The original patterns were reconstructed from the vector graphics of Fig. 1 in the paper. The own pattern keeps the 4-versus-12 ratio but avoids the single block, which may make it less tempting to "complete a shape" (see the Gestalt explanation above). Whether that changes the result has not been tested.

## Two variants of the instructions

| Link key | Variant | What participants see |
|---|---|---|
| `zeit` (default) | **Time pressure.** Not part of the original study: the idea is to make the exercise more game-like. | "Make it **symmetrical as fast as possible**", a 3-2-1 countdown and a large clock counting in milliseconds. The clock stops automatically when the pattern is symmetric. |
| `klicks` | **Fewest clicks.** The original wording of the study. | "… make it symmetrical **using the fewest possible mouse clicks**". No visible clock and no countdown; time is still measured in the background. |

The time-pressure variant is a hypothesis, not a replication. Time pressure may act like the cognitive load in experiments 6–8 and push people further towards adding. Then again, it may simply make the result more striking. Comparing both variants in workshops is one of the purposes of this app: **which version helps people recognise their own bias better?**

## How a round works

1. **Read** the four short instructions.
2. **Try clicking** in the empty grid. Practice clicks don't count.
3. **Enter a name or pseudonym.** A random one is suggested, e.g. *"Anonymous Dromedary with a monocle"*. With about 245,000 combinations per language, the chance that two of 20 people get the same one is below 0.1%.
4. **Start** on the facilitator's signal. The pattern appears and the round runs until the pattern is symmetric. Participants can also give up.

After the round:

- **Question 1, before the result is shown:** "While solving, did you think of emptying squares?" (yes, from the start / yes, along the way / no)
- **Result:** time, clicks, how many squares were filled and emptied, and the grid with added squares in orange and removed squares outlined
- **Solution:** the shortest solution and how many clicks adding alone would have taken
- **Question 2:** "How strongly did this exercise make you aware that you yourself tend to add rather than remove?" (1–5)
- **Copy result:** a short text block with name, variant, pattern, time, clicks, both answers and the full click log with timestamps, ready to paste into Teams, Zoom or Slack chat

## Links and parameters

Append a hash to the URL. The parts can be combined in any order with hyphens; anything missing falls back to the default.

| Part | Values | Default |
|---|---|---|
| Variant | `zeit` (time pressure), `klicks` (fewest clicks) | `zeit` |
| Pattern | `1d`, `1c`, `eigen` | `1d` |
| Language | `en` for English, otherwise German | German |

Examples:

- `…/#zeit-1d`: time pressure, original pattern, German
- `…/#klicks-1d-en`: fewest clicks, original pattern, English
- `…/#klicks-eigen`: fewest clicks, own pattern, German

Participants can switch the language with the flags at the top right; the variant and pattern stay the same.

## Running it in a workshop

A suggested flow, for example as a 15-minute block:

1. **Don't mention the bias.** Call it a symmetry challenge. The page title ("Mirror, Mirror") deliberately gives nothing away.
2. **Split the group** if you want to compare variants: send one half the `zeit` link and the other half the `klicks` link, e.g. in two breakout rooms. Each person should do only one round; once they know the trick, a second round measures nothing.
3. **Start together.** Everybody clicks Start on your signal.
4. **Collect the results.** Everyone pastes their copied result into the chat.
5. **Debrief.** How many people added, how many removed? Who thought of removing, and when? Then introduce the research.
6. **Transfer.** Where does the same pattern show up in your team or organisation? Ask everyone for one thing that could be removed.

Results from small groups are anecdotes, not data. They are still a good starting point for the conversation.

## Technical notes

- **Run locally:** download `index.html` and open it in any current browser (Chrome, Edge, Firefox, Safari).
- **Host it:** the live version runs on [aragost.com](https://aragost.com/symmetrie-challenge/). Any static web hosting works: upload `index.html` as a standalone file into its own folder. Don't paste it into a CMS page, which may strip the script.
- **Fonts:** the page uses *Inter* and *Open Sans* and loads them from `/css/google-fonts.css` on the hosting site. If that file doesn't exist (e.g. when you open the file locally), the browser falls back to system fonts.
- **Privacy:** no cookies, no analytics, no server, no requests to third parties. Names and results stay in the participant's browser until they copy them.
- **Layout:** fits on one screen on a laptop or desktop (tested down to 1280 × 720 and 1366 × 650) and stacks vertically on phones. The design follows the aragost corporate look (light mode only). A small link at the top leads back to aragost.com; it is hidden while the clock runs so nobody leaves mid-task.

## References

1. Adams, G. S., Converse, B. A., Hales, A. H., & Klotz, L. E. (2021). People systematically overlook subtractive changes. *Nature, 592*(7853), 258–261. <https://doi.org/10.1038/s41586-021-03380-y>
2. Meyvis, T., & Yoon, H. (2021). Adding is favoured over subtracting in problem solving. *Nature, 592*, 189–190. <https://doi.org/10.1038/d41586-021-00592-0>
3. Fischer, M. H., Winter, B., Felisatti, A., Myachykov, A., Mende, M. A., & Shaki, S. (2021). More instructions make fewer subtractions. *Frontiers in Psychology, 12*, 720616. <https://doi.org/10.3389/fpsyg.2021.720616>
4. Juvrud, J., Myers, L., & Nyström, P. (2024). People overlook subtractive changes differently depending on age, culture, and task. *Scientific Reports, 14*, 1086. <https://doi.org/10.1038/s41598-024-51549-y>
5. Klotz, L. (2021). *Subtract: The Untapped Science of Less*. Flatiron Books.
6. Original study materials and data on the Open Science Framework: <https://osf.io/7v6r2/>
7. *Adams Task*, an implementation of the grid task for Inquisit by Millisecond: <https://www.millisecond.com/library/adamstask>

Background article on LinkedIn: <https://lnkd.in/p/erQrRmV3>
