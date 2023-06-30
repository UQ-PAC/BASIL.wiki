
# ADT to BASIL IR

Analysis is performed over the tool's own internal IR, [BASIL IR](#basil-ir). 

## Parsing Phase

## Walking Phase

## Translating Phase

## Derivation of the ADT grammar

The grammar of the parser is inspired by the existing parser found at [BinaryAnalysisPlatform/bap-python](https://github.com/BinaryAnalysisPlatform/bap-python), in particular, the nodes found in adt.py, br.py and bil.py. The grammar attempts to reflect the inheritance hierarchy - the alternatives of a token are its subclasses.

For example, `exp` and `term` are subclasses of `ADT`, and thus in the grammar we have `adt : exp | term | ...`.


## General Notes
- Negative numbers are encoded somewhat strangely. It takes the 2's complement representation of the number, and interprets the binary string as if it were an unsigned integer.
    - For example, the number -2 in 64 bits is 1111111111111111111111111111111111111111111111111111111111111110, which is interpreted in the ADT as
    Int(18446744073709551614, 64).

![](images/parser.png)


# BASIL IR

The internal IR is designed such that it will translate easily to Boogie's IVL. 

![](images/basil_ir.png)

# Analyses

## Analysis and Solvers

## Supported Analyses