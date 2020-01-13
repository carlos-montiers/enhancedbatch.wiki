## General Issues (G):
- **G.1** - `0x00`(null) cannot be used anywhere
- **G.2** - All strings are limited to maximum of 8191 characters (often times less)
- **G.3** - No simple method to reliably transport any environment variable value across ENDLOCAL barrier
- **G.4** - Efficient nested variable expansion is limited to 4 levels (percent, FOR, delayed, SET /A)  
    Going beyond 4 levels requires either
  - One or more CALL statements coupled with percent expansion, as in `CALL %%var%%`
    - Very slow
    - Inconsistent syntax between batch and command line
      - Batch requires doubling enclosing percents for each level
      - Command line requires embeded `^`, again doubled for each level
  - Nested FOR loops coupled with delayed expansion, which is very verbose,

## Define Argument (DA):
- **DA.1** - Unquoted whitespace, `,` `;` and `=` always act as argument delimiter, cannot be escaped
- **DA.2** - Impossible to escape closing `"`

## Define Environment Variable with `SET` (DV):
- **DV.1** - Variable name cannot contain `=`.
  - All other characters are valid, though some may be difficult or impossible to expand in some contexts
- **DV.2** - Dynamic pseudo environment variables like RANDOM, TIME, DATE, etc are broken if a user defines a true environment variable of the same name.
- **DV.3** - `SET /P` is limited to reading a maximum of 1023 characters, of which the last two are typically `CR` `LF`(0x1D 0x1A).
- **DV.4** - `SET /`P only recognizes line terminators of `CR` `LF` or `LF` `CR`. So it cannot read files that use the 'nix standard of `LF`.

## Define FOR Variable (DF):
- **DF.1** - Limit of 32 variables per FOR
- **DF.2** - All variables must map within the first 32 tokens in the source string
- **DF.3** - An attempt to assign more than 32 variables with one FOR silently fails without setting ERRORLEVEL.
- **DF.4** - Order of characters is based on Unicode code point, which is not common knowledge except for a-z, A-Z, 0-9.
So it is awkward to work with character ranges that are not ASCII alpha-numeric
- **DF.5** - The following characters cannot be used as the base variable:
    `TAB`(0x09) `LF`(0x0A) `VT`(0x0B) `FF`(0x0C) `CR`(0x0D) `,` `;` `=` `NBSP`(0xFF with Western European code page)
- **DF.6** - `SUB`(0x1A) literal cannot be used as the base variable, it must be assigned indirectly through `%var%`

## Argument Percent Expansion (XA):
- **XA.1** - No more than 10 arguments (0-9) can be accessed in the same statement
- **XA.2** - Accessing 10 and above requires `SHIFT`, which is irreversible
- **XA.3** - `%*` does not honor `SHIFT`, so cannot reliably/easily strip off the first n args and pass the rest to another `CALL`
- **XA.4** - Impossible to reliably retrieve some literal values with poison characters. In some cases `%1` is required, in others `%~1`.  
    For example `&"&"`:
  - If passed as `call script ^^^&"&"` then must be retrieved as `set arg1=%1`  
        or `set ^"arg1=%1^"`
  - If passed as `call script "&"^^^&""` then must be retrieved as `set "arg1=%~1"`
- **XA.5** - `!` literals (and sometimes `^`) must be escaped by CALLer if delayed expansion is enabled during expansion. This is an extra burden on both the documenter of the script, as well as the user (CALLer)
- **XA.6** - Substring/Find-Replace modifiers not available
- **XA.7** - Impossible to receive `LF`(0x0A) and/or `CR`(0x0D) literals

## Environment Variable Percent Expansion (XVP):
- **XVP.1** - Name cannot contain `%`
- **XVP.2** - Name cannot begin with decimal digit
- If extensions are enabled:
  - **XVP.3** - Name cannot contain `:` unless it is the last character of name
  - **XVP.4** - If name ends in `:`, then substring and find/replace modifiers cannot be used
  - Find/Replace restrictions
    - **XVP.5** - Find always ignores case
    - **XVP.6** - Find cannot contain `=`
    - **XVP.7** - Find cannot begin with `*` or `~` literal
    - **XVP.8** - Replace cannot contain `%`
    - **XVP.9** - Replace cannot contain `CR`(0x0D) (stripped out by phase 1.5)
- **XVP.10** - Path and dequote modifiers not available

## For variable expansion (XF):
- **XF.1** - Parsing can be ambiguous between modifier, variable character, and literal text. Parser is greedy, such that variable character that can also function as a modifier is treated as a modifier as long as there is a subsequent character that corresponds to a defined `FOR` variable. This may not be the desired outcome.
- **XF.2** - Global scope of FOR variables can lead to nasty surprises, especially when combined with **XF.1**. A FOR loop could define `%%.` and then call out to a :routine that then defines `%%A` in a new loop. If the inner loop tries `echo Hello %%~A.`, then `A` will be treated as a modifier for the outer `%%.`, even though the :routine is not within the outer `FOR` block.
- **XF.3** - `!` literals (and possibly `^` literals) within `FOR` variable values will be corrupted if delayed expansion is enabled while expanding the FOR variable. It typically is not practical to escape the `!` and `^` within the source. Note that the delayed expansion can be exploited in a useful way for certain situations, but is problematic when trying to parse literal strings.
- **XF.4** - The following `FOR` variables cannot be expanded, even if a token is assigned to it:
         `CR`(0x0D) `NBSP`(0xFF)
- **XF.5** - The following variables can only be expanded if the `~` modifier is used:
  - `%` must be `%%~%%`
  -  `~` must be `%%~~`
- **XF.6** - Attempt to expand `~` as `%%~` at end of line can cause CMD.EXE to crash

## Environment Variable Delayed Expansion (XVD):
- **XVD.1** - Name cannot contain `!`
- If extensions are enabled:
  - **XVD.2** - Name cannot contain `:` unless it is the last character of name
  - **XVD.3** - If name ends in `:`, then substring and find/replace modifiers cannot be used
  - Find/Replace restrictions:
    - **XVD.4** - Find always ignores case
    - **XVD.5** - Find cannot contain `=`
    - **XVD.6** - Find cannot begin with `*` or `~` literal
    - **XVD.7** - Replace cannot contain `!`
- **XVD.8** - Path and dequote modifiers not available
