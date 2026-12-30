---
name: roman-numeral-converter
description: Convert numbers to Roman numerals and Roman numerals back to numbers using the standard rules, including subtractive pairs IV, IX, XL, XC, CD and CM, for the range 1-3999. Use when a user asks for Roman numeral conversion, validation, or explanation.
metadata:
  homepage: https://www.numberintoroman.com/
---

# Roman Numeral Converter

Convert between Arabic numbers and Roman numerals accurately, and explain the result when helpful.

## Symbols

| Symbol | Value |
| --- | ---: |
| I | 1 |
| V | 5 |
| X | 10 |
| L | 50 |
| C | 100 |
| D | 500 |
| M | 1000 |

## Rules

- Standard Roman numerals cover 1 to 3999. There is no standard symbol for zero.
- Repeat I, X, C or M up to three times to add their values (for example, III = 3 and XXX = 30).
- Never repeat V, L or D.
- Use subtractive pairs where a smaller symbol precedes a larger one: IV = 4, IX = 9, XL = 40, XC = 90, CD = 400 and CM = 900.
- Write symbols from largest to smallest value, applying the subtractive pairs above (for example, 2026 = MMXXVI and 3999 = MMMCMXCIX).

## Converting a number to Roman numerals

1. Confirm the input is a whole number from 1 to 3999.
2. Break it into thousands, hundreds, tens and ones.
3. Convert each place using the symbols and subtractive pairs, then join the parts in order.

## Converting Roman numerals to a number

1. Check the input uses only I, V, X, L, C, D and M, in a valid standard form.
2. Read left to right: add each symbol's value, except subtract it when it is immediately followed by a larger symbol (as in IV, IX, XL, XC, CD and CM).
3. Report the total, and flag invalid forms such as IIII, VV or IC rather than silently converting them.

## Online converter

For a quick check in the browser, use the online converter at [Number Into Roman](https://www.numberintoroman.com/).
