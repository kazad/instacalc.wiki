Let's err on being helpful, vs. absolutely correct. That means trying to run a calculation, explaining what was done vs. just giving an error that it's ambiguous or unsupported.

Meet people where they are, vs. making them conform their syntax to what's easiest.

Something like `invest 300/m for 30 years at 5% return` is pretty clear. There's a time period, rate of return, a monthly deposit, but...
* Technically `m` is meter. Let it be `month` in this context!
* Function calls usually have `()` to indicate them explicitly. `invest` is pretty clear, let it be a function!
* Parameters are usually separated with commas, and in a certain order. `invest(300/m, 30 years, 5%)`. Make the parameter list ourselves, and let the function figure out which parameter is which! (It's pretty clear which is time, interest rate, deposit rate).

Overall, let people write as they think, and handle ambiguity by explaining what was done. People can always explicitly call `invest()`. 