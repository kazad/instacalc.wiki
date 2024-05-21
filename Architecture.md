General design philosophy:

* Have the grammar be readable (have a grammar file, not a giant pile of recursive-descent code that hides the overall structure)
* Make changes easy (have processing layers, apply new feature to appropriate layer)
* Make it easy to debug (have error messages at the right layer, propagated to the user)
* Make it easy to tune (sometimes we have exceptions, like `1/2 cm = 0.5 cm`. Make it easy to add exceptions when this happens.

AI-generated diagram / description from the source code:

This diagram shows the main stages of the InstaCalc parser and the key steps within each stage:

Preprocessing: The input string undergoes several preprocessing steps, including:

- Extracting comments
- Processing currency and strings
- Processing symbols
- Converting 'x' to multiplication
- Processing functions with exponents
- Processing unit types before numbers
- Processing chains of units
- Processing conversion order
- Processing plain English numbers
- Replacing strings

Lexical Analysis: The preprocessed input is tokenized, and whitespace tokens are filtered out.

Parsing: The tokens are parsed into a calculation object, which is then evaluated.

Evaluation: The expression tree is evaluated, handling unit conversions, resolving variable references, and applying functions.

Postprocessing: The evaluation result is formatted, an output message is generated, and processing details are logged.

Output Result: The final result is returned as the output of the InstaCalc parser.


----
```mermaid
flowchart LR

    markdown1["Preprocess"]
    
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

    markdown1 --> details1 --> details1a --> details1b

    markdown2["Parse"] --> NearleyJSGrammar

    markdown3["Eval"] --> IC.eval --> SimpleStringFallback

    markdown4["Postprocess"] --> markdown["Prepare result object"]
```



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