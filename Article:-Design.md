
V0: Eval
* Dangerous `eval(str)` in a REPL

V1: Token stream

* Pre-processors and regex tokenizers
* For operators (like `a^b`), tokenize the input string, then figure out how to `Math.pow(a, b)`.
** Include parens, etc. when considering what a token is: `(3 + 4)^2 => Math.pow((3+4), 2)`
** Various piles of regexes for `50k => 50*1000`, etc.

V2: Lexing and Parsing

* Use lexer to split input stream into tokens (`decimal`, `hex`, `string`, `id`, etc.) 
* Grammar defines valid structure
* Pre- and post-processors analyze incoming string
** Tokenize, and apply some transformations if needed (deciding whether `in` is a unit (`inch`) or conversion operator (`->`)
** Pass the analyzed string to the grammar

Lessons

* Keep things simple. Piles of recursive-descent code are hard to scan and modify
* Handle things in layers. Some features are at the grammar level, or the lexer level, or the pre-processor level
* Have room for customization. The grammar has the wildcard `:operator:`, giving flexiblity.