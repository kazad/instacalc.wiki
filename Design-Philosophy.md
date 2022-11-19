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

In general, the default behavior should be the "least surprising" interpretation. Examples:

* Including `$` auto-formats as currency: `$22/7 = $3.14` (rounded to cents). That's usually what people want. Allow `$$` for quick rounding without the symbol. (Earlier, `$` just did rounding, which was confusing! People wanted the sign.)

* Including `%` auto-formats as percent: `50% = 50%`. Earlier, it always converted to decimal (`50% = .5`). Only convert to decimal when the percent is _used_ in a calculation: `50% * 3 = 1.75`.

* Fractions like `2/3 cm` are `(2/3) cm` and not the strict `2 / (3cm)`. It's _extremely unlikely_ someone wanted inverse cm. If they do, they can write it `2 / (3 cm)` or `2/3 cm^-1`. However, if you write `x = 3cm`, then `2/x` will have units of inverse cm. Yes, yes, the "substitution" isn't the same, but it's what people expect.

## Don't make me think

[Don't make me think](https://sensible.com/dont-make-me-think/) is one of the best books on usability. That simple principle helps guide some decisions:

* If a user types fractions `1/2 + 1/3`, show the result as a decimal _and_ fraction. (They are probably using fraction math!)

<img width="611" alt="Screenshot 2022-11-19 at 9 31 00 AM" src="https://user-images.githubusercontent.com/115572/202863935-3bbb916f-6b12-4eaa-a1ce-6f45573deec8.png">

* If a user types a hex/bin/oct number (`0xff`), show the result in the other formats. (They are probably doing some bit manipulation!)

<img width="601" alt="Screenshot 2022-11-19 at 9 30 46 AM" src="https://user-images.githubusercontent.com/115572/202863922-e2e64bb1-bfa9-4403-9621-47fd5ead0794.png">

Yes, there are conversion functions (`1/2 + 1/3 as fraction` and `0xff as bin`)... but don't make people think! Just show the likely conversions they need.

* If someone writes with tape measure units (`3' 4" + 3'`), they are _probably not_ creating the string `'4" + 3'`. Don't let string parsing rules interfere with natural unit math. Display the output using the same input tape measure format, but _also_ with decimal (don't make people think about the conversion!).

<img width="638" alt="Screenshot 2022-11-19 at 9 40 53 AM" src="https://user-images.githubusercontent.com/115572/202864278-73c55d7b-6871-4c07-b01e-d14b8c865fd4.png">
