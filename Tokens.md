Here's the list of tokens that manipulate items on the stack. Nilads take no values from the stack, monads take one, and dyads take two.

The general rule for the character chosen for a function: 
- Nilad; standard alphabetical character
- Monad taking `int`; uppercase bold
- Monad taking `list`; lowercase bold
- Dyads; double struck
- Loops, conditionals etc; uppercase greek
- Variables; lowercase greek.

Special Cases:
- For `Λ` and `Σ`, the `)` character is not required at the end if the end is the end of the file.


| Token | Input | Function |
|-------|-------|----------------------|
| `Θ` | | Push currently looped value or `100` if not in loop
| `Λ .. )` | list | Keep those in the list where `<elem> ..` is equal to `1`
| `Σ .. )` | list | Keep those in the list where `<elem> ..` is equal to `0`
| `)` | n/a | Close loop/conditional etc.
| `I` | | Take one line of input
| `R` | | Randomly choose 1 or 0
| `𝐈` | int | (0 .. n]
| `𝐍` | int | Multiply by -1 
| `𝐏` | int | Prime factors
| `𝐑` | int | [0 .. n)
| `𝐔` | int | Unique prime factors
| `𝐥` | list | Get largest element
| `𝐬` | list | Get smallest element
| `𝐩` | list | Product 
| `𝐬` | list | Sum 
| `𝐮` | list | Uniquify 
| `ℂ` | int, int | Check for coprimality
| `𝔼` | int, int | Check for equality
| `𝕄` | int, int | Modulo
| `𝕆` | int int | Logical OR
| `𝕔` | list, int | Get closest value to `int` in `list`
| `𝕞` | int, int | Check that `a` is a multiple of `b`