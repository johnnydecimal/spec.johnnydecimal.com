# CLAUDE.md

This repository contains the specification of a Johnny.Decimal system as files and folders. It is the master: the app in `app.johnnydecimal.com` adheres to it, and so can any other program.

- `specification.md`: the specification, in numbered rules, R1 to R22, and notices, N1 to N4.
- `tests/cases.json`: test cases for each rule. README.md describes the format.
- `CHANGELOG.md`: one entry for each version.

## To change the specification

A change to the names, the layout or the contents of files on disk starts in `specification.md`: first the rule and its test case, then the code.

1. Change the rule, its example and its resolution.
2. Change or add its test case.
3. Change the version and the date in the header, and add the change to `CHANGELOG.md`. Versions are Semantic Versioning.
4. Copy `tests/cases.json` to `App/JDData/Tests/JDDataTests/Spec/cases.json` in the app's repository, and change the code until its tests pass.
5. When Johnny publishes the version, add a git tag for it on `main`, such as `v0.3.0`, and push the tag.

## Language

- A rule is one sentence or more with *must*. No other sentence contains *must*, except the definition of a compatible program in section 1, which is Johnny's text.
- The text of a Problem is the same in the specification, the test case and the app.
- Use the shortest exact statement. The title and the description of 11.12, and the title of 15.22, are those of the Life Admin System. The other examples are invented.
- A rule keeps its number. The number of a new rule is the next one.
