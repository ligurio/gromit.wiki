Welcome to the gromit wiki!

- Prepare grammar specification
 - Write EBNF grammar from scratch
 - Convert EBNF grammar from yacc:
   - ```yacc -v``` and get output.y
   - replace "=" to "::="
   - no TERMINALS with "-"
   - "." at the end of production
 - Convert EBNF grammar from other grammar formats using [bnfc](https://github.com/BNFC/bnfc)
- Specify EBNF grammar file and start string. Pay attention that grammar may
have more than one start string.
