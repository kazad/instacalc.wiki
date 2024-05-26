Instacalc hits my personal sweet spot for a calculation tool.

Thoughts on finding the best tool for the job.

## Basic: Calculators
<img src="https://github.com/kazad/instacalc/assets/115572/f9582570-6020-48cb-988d-2553274f2ae6" height="200">

Ah, the old trusty calculator.

* Pros: Simple, easy to read, familiar, preinstalled
* Drawbacks:
** Great for one-time calculations (Typos? Previous results? Multiple steps?)
** Hard to share editable version (just share result, not thought process)

I still reach for this when I need a quick number crunch.

## Intermediate: Text-based calc scratchpads

Soulver, Numi, etc. have a text-first approach.

<img src="https://github.com/kazad/instacalc/assets/115572/79c37494-69a9-49ab-9868-634695a7ac58" height="200">

<img src="https://github.com/kazad/instacalc/assets/115572/03a4cbf4-6dcc-404e-9830-07a61819309d" height="200">

The mental model is you are writing text, with calculations added. Instacalc is more like a spreadsheet: you are crunching numbers, with text added.

* Pros: Simple to edit, copy/paste multiple lines

### Drawbacks

* Hard to separate editable variables from gnarly computed results:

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

* These tools tend to have limited syntax or are based on MathJS, without the flexible syntax I wanted (`15 sales/day in minutes per sale`).

Overall, I do like the clean look. I've experimented with an "instacalc text scratchpad" interface at https://calcr.com/.

<img src="https://github.com/kazad/instacalc/assets/115572/13f92dad-e56c-450c-9d4d-e8b781a1fc5a" height="200">

## Advanced: Excel

## Advanced: Programming tools (Frink, JS)