
# BASIL Wiki


This Wiki is no longer updated, for current documentation see: [/docs](https://github.com/UQ-PAC/BASIL/tree/main/docs)

## What is BASIL?

BASIL generates semantically correct Boogie source files (`.bpl`) from AArch64/ARM64 binaries, with the intent of reasoning about concurrent programs through a rely-guarantee framework.

We use a lifter (currently [BAP](https://github.com/BinaryAnalysisPlatform/bap)) to take a binary to an intermediate representation, BASIL's IR (IR). We then perform a series of conservative analyses on this to obtain an accurate representation of the program's structure. This is then translated into [Boogie's IVL](https://boogie-docs.readthedocs.io/en/latest/). 

![](images/overall_project.png) 

## Wiki Contents

### [Developing](/uq-pac/bil-to-boogie-translator/wiki/development)
- [Intellij](/uq-pac/bil-to-boogie-translator/wiki/development#getting-started-with-intellij)
- [VSCode](/uq-pac/bil-to-boogie-translator/wiki/development#getting-started-with-vscode)

### [Program Structure](/uq-pac/bil-to-boogie-translator/wiki/program-structure)
- [ADT to BASIL IR translating](/uq-pac/bil-to-boogie-translator/wiki/program-structure#adt-to-basil-ir)
- [BASIL IR](/uq-pac/bil-to-boogie-translator/wiki/program-structure#basil-ir)
- [CFG](/uq-pac/bil-to-boogie-translator/wiki/program-structure#cfg)
- [Analyses](/uq-pac/bil-to-boogie-translator/wiki/program-structure#analyses)

### Misc
- [`.dot` files for this Wiki](/uq-pac/bil-to-boogie-translator/wiki/dot-files)
- [Verification status of examples](/uq-pac/bil-to-boogie-translator/wiki/examples)

## Open Source Licence

Copyright 2022 The University of Queensland

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at:

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.