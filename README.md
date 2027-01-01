> The specification is written by Claude, an AI from Anthropic. See the [AI disclosure](ai_disclosure.md).

# Johnny.Decimal system specification

This repository contains:

## [specification.md](specification.md)

The specification of a Johnny.Decimal system as files and folders.

## [tests/cases.json](tests/cases.json)

Test cases for each rule of the specification. A program that reports Problems can run them to check that it reports the same Problems.

Each case contains the files of a JDex and the Problems that they cause. In `jdex`, a key is a path, and its value is the contents of the file. The value is `null` for an empty folder, and `{"base64": "…"}` for a file that is not UTF-8. `files-folder` lists the folders in the files folder, if the case requires one. `problems` is empty if the files break no rule. The rule, the level and the path of each Problem must be the same. The order of the Problems and the words of `text` can differ. The path of a folder ends with `/`.

## [Changelog](CHANGELOG.md)

What changed in each version.

## [AI disclosure](ai_disclosure.md)

What Claude wrote, what Johnny did, and how the text was checked.

## [Licence](LICENSE)

Prose is CC BY 4.0. Code is MIT.

## Discussion

[This Discord thread](https://discord.com/channels/822215537589354566/1425015604192083998) is the best place to discuss the spec.

PRs are welcome.
