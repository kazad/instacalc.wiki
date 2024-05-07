General design philosophy:

* Have the grammar be readable (have a grammar file, not a giant pile of recursive-descent code that hides the overall structure)
* Make changes easy (have processing layers, apply new feature to appropriate layer)
* Make it easy to debug (have error messages at the right layer, propagated to the user)
* Make it easy to tune (sometimes we have exceptions, like `1/2 cm = 0.5 cm`. Make it easy to add exceptions when this happens.

AI-generated diagram / description from the source code:

<img src="https://www.mermaidchart.com/raw/d7832a0d-1aa7-47ec-b093-b0eec5f2fc20?theme=light&version=v0.1&format=svg"></img>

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