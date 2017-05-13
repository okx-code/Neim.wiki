Here's the list of tokens that manipulate items on the stack. Nilads take no values from the stack, monads take one, and dyads take two.

The general rule for the character chosen for a function: 
- Nilad; standard alphabetical character
- Monad taking `int`; uppercase bold
- Monad taking `list`; lowercase bold
- Dyads; double struck
- Loops, conditionals etc; uppercase greek
- Variables; lowercase greek.

| Token | Input | Function |
|-------|-------|----------------------|
| `I` | | Take one line of input
| `R` | | Randomly choose 1 or 0
| `𝐈` | int | (0 .. n]
| `𝐍` | int | Multiply by -1 |
| `𝐏` | int | Prime factors |
| `𝐑` | int | [0 .. n)
| `𝐔` | int | Unique prime factors |
| `𝐩` | list | Product |
| `𝐬` | list | Sum |
| `𝐮` | list | Uniquify |
| `ℂ` | int, int | Check for coprimality
| `𝔼` | int, int | Check for equality
| `𝕄` | int, int | Modulo
| `𝕞` | int, int | Check that `a` is a multiple of `b`