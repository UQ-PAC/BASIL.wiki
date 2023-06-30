
# Basil Wiki
Welcome to the BASIL wiki! 

## What is BASIL?

BASIL generates semantically correct Boogie source files (`.bpl`) from AArch64/ARM64 binaries, with the intent of reasoning about concurrent programs through a rely-guarantee framework.

We use a lifter (currently [BAP](https://github.com/BinaryAnalysisPlatform/bap)) to take a binary to an intermediate representation, BASIL's IR (IR). We then perform a series of conservative analyses on this to obtain an accurate representation of the program's structure. This is then translated into [Boogie's IVL](https://boogie-docs.readthedocs.io/en/latest/).  

![](images/overall_project.png) 

## Wiki Contents

### [Developing](Development.md)
- [Intellij](Development.md#getting-started-with-intellij)
- [VSCode](Development.md#getting-started-with-vscode)

### [Program Structure](Program-Structure.md)
- [ADT to BASIL IR translating](Program-Structure.md#adt-to-basil-ir)
- [BASIL IR](Program-Structure.md#basil-ir)
- [Analyses](Program-Structure.md#analyses)

### Misc
- [`.dot` files for this Wiki](Dot-Files.md)