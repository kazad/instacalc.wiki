General design philosophy:

* Readable lexer and grammar (~500 LOC), not a giant pile of code (example: [JSON parser code](https://github.com/douglascrockford/JSON-js/blob/master/json2.js) vs [grammar](https://github.com/kach/nearley/blob/master/examples/json.ne))
* Easy to add features (like `1/2 cm = 0.5 cm` not `1 / (2cm)`). The grammar is fairly static, the preprocessors are flexible and context-aware. 
* Easy to debug (preprocessors can log errors/set breakpoints/be disabled)

The general steps are:

* Preprocessing: Hammer input string into something the grammar can use. Implement syntax features beyond the base grammar.

* Parsing: Tokenize the string (moo), use NearleyJS grammar to create an AST (abstract syntax tree)

* Eval: Walk the AST and execute operations, set/resolve variables, apply functions, etc., returning a final result.

* Postprocessing: Format result, prepare output message and log details

In the [test suite](https://instacalc.com/src/grammar/) you can inspect the parse for any input.

----
```mermaid
flowchart LR

    markdown1["Preprocess(input)"]
    
    details1["`L1 Regex
    CurrencyAndStrings
    Symbols
    L2 Regex
    XToMultiply
    Unicode & invisible chars
    L3 Regex
    Identifiers
    XToMultiply (again)
    `"]

details1a["`
    Prefix Regex
    Plain English Ops
    In As Keyword
    L4 Regex
    L5 Regex
    Paren Unit Expressions
    Plain English Numbers
    Function with Exponent
    `"]

details1b["`
    Final Currencies
    Unit Type before Number
    Chain of Added Units
    Conversion At Order
    Dash Unit Separator
    Replace Strings
    `"]

    markdown1 --> details1 --> details1a --> details1b --> ProcessedStr

    markdown2["Parse(ProcessedStr)"] --> NearleyJSGrammar --> AST

    markdown3["Eval(AST)"] --> IC.eval --> SimpleStringFallback --> EvalResult

    markdown4["Postprocess(EvalResult)"] --> markdown["Final Result object (logs, etc.)"]
```

<details>
  <summary>Older diagram</summary>
  
```mermaid
graph TD
    A[Input String] --> B{Preprocessing}
    B --> C{Lexical Analysis}
    C --> D{Parsing}
    D --> E{Evaluation}
    E --> F{Postprocessing}
    F --> G[Output Result]

    B --> |First Filter| B1[Apply First Filter]
    B1 --> B2[Extract Comments]
    B2 --> B3[Process Currency and Strings]
    B3 --> B4[Process Symbols]
    B4 --> B5[Process X to Multiply]
    B5 --> B6[Process Function with Exponent]
    B6 --> B7[Process Unit Type Before Number]
    B7 --> B8[Process Chain of Units]
    B8 --> B9[Process Conversion At Order]
    B9 --> B10[Process Plain English Numbers]
    B10 --> B11[Replace Strings]

    C --> C1[Tokenize Input]
    C1 --> C2[Filter Whitespace Tokens]

    D --> D1[Parse Calculation Object]
    D1 --> D2[Evaluate Calculation Object]

    E --> E1[Evaluate Expression Tree]
    E1 --> E2[Handle Unit Conversions]
    E2 --> E3[Resolve Variable References]
    E3 --> E4[Apply Functions]

    F --> F1[Format Result]
    F1 --> F2[Generate Output Message]
    F2 --> F3[Log Processing Details]
```

</details>