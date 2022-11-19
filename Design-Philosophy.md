## Goals

* Better "back of the envelope" -- fast, fun, mostly right
* Meet people where they are. Don't try to "educate" them on perfect syntax. Make a best-guess interpretation and explain what happened.
* Make the easy things easy, and the hard things possible.

## Non-goals

* Highly-accurate scientific computing. Encyclopedia of rare units. There are better tools.
* Bulletproof parsing. The parser is flexible (variables with spaces, variables overriding keywords, etc.). There's ways to trick it, and that's ok.

## On being "Mostly right"

* Is the earth a sphere? No. It's an oblate spheroid. So is "earth == sphere" exactly true? No. Is it _mostly_ right? Yep.

Let's err on the side of being helpful. If we explain what happened, a savvy user can correct things. And a non-savvy user will be _mostly_ right.

## On making the easy things easy

In general, the default behavior should be "least surprising". Examples:

* Including `$` formats as currency: `$22/7 = $3.14` (rounded to cents). That's usually what people want. Allow `$$` for quick rounding without the symbol. (Earlier, `$` just did rounding, which was confusing! People wanted the sign.)

* Including `%` formats as percent: `50% = 50%`. Earlier, it always converted to decimal (`50% = .5`). Only convert to decimal when the percent is _used_ in a calculation: `50% * 3 = 1.75`.
