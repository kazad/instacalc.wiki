Instacalc hits my personal sweet spot for a calculation tool:
 
* Easy access (no install)
* Anonymous sharing / embeds
* Powerful yet flexible syntax
* Can hide complexity (show variables, hide computations)
* User-friendly (reasonably pretty themes)

Thoughts on finding the best tool for the job.

## Basic: Calculators
<img src="https://github.com/kazad/instacalc/assets/115572/f9582570-6020-48cb-988d-2553274f2ae6" height="200">

Ah, the old trusty calculator.

* Likes: Simple, easy to read, familiar, preinstalled
* Wishlist: Does one-time calculations, but not typos/previous results/multi-step calculations. Hard to share editable version with thought process, just copy-paste result.

I still reach for this when I need a quick number crunch.

## Intermediate: Text-based calc scratchpads

Soulver, Numi, etc. have a text-first approach.

<img src="https://github.com/kazad/instacalc/assets/115572/79c37494-69a9-49ab-9868-634695a7ac58" height="200">

<img src="https://github.com/kazad/instacalc/assets/115572/03a4cbf4-6dcc-404e-9830-07a61819309d" height="200">

The mental model is you are writing text, with calculations added. Instacalc is more like a spreadsheet: you are crunching numbers, with text added.

* Likes: Simple to edit, copy/paste multiple lines, minimalist UI
* Wishlist: Hard to separate editable variables from gnarly computed results:

<img src="https://github.com/kazad/instacalc/assets/115572/1fa33fda-25dc-4310-9dec-318141c96e70" height=300 />

As a text scratchpad:

```
Bayes Theorem

Actual_probability = 1%                        = 1%
Prob_true_positive = 80%                       = 80%
Prob_false_positive = 9.6%                     = 9.6%
Chance positive test means positive result
$$(r1 * r2)/((r1 * r2) + r3*(1-r1)) * 100      = 7.76 %
```

Wishlist: Most of the tools have limited syntax / are based on MathJS, without the flexibility I wanted: `15 sales/day in minutes per sale`.

* Desktop apps make it difficult to share or embed (some are web-based)

Overall, I do love the clean look. I experimented with a "instacalc + scratchpad" UI here: https://calcr.com/.

<img src="https://github.com/kazad/instacalc/assets/115572/13f92dad-e56c-450c-9d4d-e8b781a1fc5a" height="200">

## Advanced: Excel

Spreadsheets are the big-boy number crunching tool.

<img src="https://github.com/kazad/instacalc/assets/115572/2c78a14d-bb3a-4396-ae90-87a7223befd0" height=200 />


Like: Very powerful, well, known

Drawback: Intimidating for most users. Thousands of 1-inch wide cells. Tiny fonts. Difficult syntax (no commas in numbers!). Feels formal and stodgy. Difficult sharing/embedding (possible, but a pain -- want anonymous).

## Advanced: Programming tools (Frink, JS)

Frink and JS/Python REPLs can work.

Like: Powerful
Drawback: Intimidating, finicky (not user friendly). Too formal. Not easily shareable/embeddable.