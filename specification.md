> Written by Claude, an AI from Anthropic. Johnny Noble decided the rules. See the [AI disclosure](ai_disclosure.md).

# Johnny.Decimal on disk

| Field         | Value                                                   |
| ------------- | ------------------------------------------------------- |
| Version       | 0.4.0                                                   |
| Date          | 2027-01-01                                              |
| Status        | Draft                                                   |
| Canonical URL | https://github.com/johnnydecimal/spec.johnnydecimal.com |
| Licence       | [CC BY 4.0](LICENSE)                                    |

The version number is that of [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). While the major version is 0, any change can be breaking. [CHANGELOG.md](CHANGELOG.md) lists the changes.

## 1. Scope

This document defines a system as a folder of Markdown files. A program can store a system in any other form.

A program is compatible if it reads this folder and can export it. A system that is read and then exported must be the same system. A program that only reads the folder can say that it reads Johnny.Decimal.

A compatible program can use the words "compatible with Johnny.Decimal".

Sections 2 to 7 are the core. Sections 8 to 10 are optional parts: labels and locations, the files folder, and the folder `.jd/` for check-ins, the memory of AI agents, and the trash. A program that does not support a part exports the files and the properties of that part unchanged.

The rules are numbered R1 to R22, and each contains the word *must*. A Problem is a broken rule, or one of the notices N1 to N4 in section 11. An example follows each rule: the path and the text of the Problem, and the resolution. The texts and the resolutions are examples. A program can use other words.

[tests/cases.json](tests/cases.json) contains test cases for each rule. A program that reports Problems reports those of each case.

# Core

## 2. Layout

```
10-19 Life admin/                                   area
  11 Me/                                            category
    11.00 JDex for category 11.md                   standard zero: the category's properties
    11.11 Birth certificate.md                      ID, as a file
    11.12 Passports, residency, & citizenship/      ID, as a folder
      11.12 Passports, residency, & citizenship.md  the ID's own file: its properties
      11.12+ Notes.md                               Notes: the ID's text
      11.12+ Renewal 2026.md                        child, as a file
      11.12+ Visas/                                 child, as a folder
        11.12+ Visas.md                             the child's own file: its properties and text
        2026-12-30 Japan.md                         note of the child
      Opening hours.md                              note of the ID
W0000-9999 Work packages/                           W area
  W0012~11.12 Passport renewal.md                   work package, as a file or a folder
  W0009~00.09 Archive/                              archive
    W0011~11.12 Passport renewal 2016.md            archived work package
.jd/                                                section 10
.jdignore                                           section 3
```

- The system's folder is the JDex.
- An area, a category, the W area and the archive are folders.
- An ID, a work package or a child is one file, or a folder. In the folder, the file of the same name is its *own file*.
- An ID or a work package that contains a child or a note is a folder. A child that contains a note is a folder.
- The own file of an ID or a work package contains only properties. In a folder, this file is optional.
- The own file of a child contains its properties and its text. In a folder, this file is required.
- Notes is the child with the title `Notes`. It contains the text of its ID or work package, and does not contain notes.
- A note contains only text.
- The IDs `AC.00` to `AC.09` are the standard zeros. The first ID of a category is `AC.11`. `W0000` to `W0010` are reserved, and the first work package is `W0011`. A program does not assign a lower number as the next number. An item that uses one is valid. An item with a reserved number has the format of a work package, such as `W0003~00.03 Templates`.
- `AC.00` contains the properties of its category. `A0.00` contains the properties of its area and its category: `jd-description` and `jd-emoji` apply to both. `00.00` contains the properties of the system, area 00-09 and category 00.
- Area `00-09` is for the management of the system.

## 3. Names

In a format, `AC` and `ID` are each two digits, and `A` and `n` are each one digit. A digit is 0 to 9.

| Item         | Format                           | Example                                     |
| ------------ | -------------------------------- | ------------------------------------------- |
| Area         | `A0-A9 Title`                    | `10-19 Life admin`                          |
| Category     | `AC Title`                       | `11 Me`                                     |
| ID           | `AC.ID Title`                    | `11.12 Passports, residency, & citizenship` |
| W area       | `W0000-9999 Title`               | `W0000-9999 Work packages`                  |
| Work package | `Wnnnn~AC.ID Title`              | `W0012~11.12 Passport renewal`              |
| Archive      | `W0009~AC.ID Title`              | `W0009~00.09 Archive`                       |
| Child        | `AC.ID+ Title` or `Wnnnn+ Title` | `11.12+ Visas`, `W0012+ Notes`              |
| Note         | `Title`                          | `Opening hours`                             |

- In `A0-A9`, the two `A` digits are the same.
- The `AC.ID` after the `~` is the work package's parent ID. The parent ID is not required to be in the JDex.
- `W0009` is the number of the archive only, and not of a work package.
- One space precedes the title. The title does not start with a space.
- Two names are the same if they are equal in Unicode NFC after Unicode default case folding.
- A name is *numbered* if it starts with a digit, or with `W` and a digit.
- A name *starts with an ID's number* if it starts with `AC.ID` or `Wnnnn`, and neither a digit nor a period and a digit follows. `11.12) Photos` does. `2026-12-30 Japan`, `12 Monkeys` and `03.01.2027 Meeting` do not.
- The name of a note does not start with an ID's number.

A program reads the files with the extension `.md`. It ignores these files and folders, and all that they contain:

- A file or a folder whose name starts with `.`, except `.jd/` and `.jdignore` directly in the system's folder.
- A file or a folder that matches a pattern in `.jdignore`.
- A file or a folder in a place where no rule in section 4 applies to it, such as `Welcome.md` in the system's folder or `Photos/` in a category.

`.jdignore` contains one pattern on each line. A pattern is that of the POSIX function `fnmatch` with no flags, so `*` also matches `/`. It is matched against the path from the system's folder, and against the name. An empty line, a line that starts with `#`, and a `/` at the end of a pattern are ignored.

## 4. Places

R1 to R8 each apply to one kind of folder. An item in the wrong place breaks the rule of the folder that it is in, and only that rule. A program does not read the item, or what the item contains.

| Rules    | The `.md` files that the rule applies to | The folders that the rule applies to           |
| -------- | ---------------------------------------- | ---------------------------------------------- |
| R1       | the name is numbered                     | the name is numbered                           |
| R2 to R5 | all                                      | the name is numbered                           |
| R6 to R8 | all                                      | the name starts with an ID's number            |

**R1. The system's folder must contain only areas and the W area.**

- Problem: `11.11 Birth certificate.md`: 11.11 must be in the folder of 11.
- Resolution: move the file. `10-19 Life admin/11 Me/11.11 Birth certificate.md`
- Problem: `10-18 Life admin/`: The system's folder must contain only areas and the W area.
- Resolution: rename the folder. `10-19 Life admin/`

**R2. An area's folder must contain only its categories.**

- Problem: `10-19 Life admin/21 Money/`: 21 must be in the folder of 20-29.
- Resolution: move the folder. `20-29 Finance/21 Money/`
- Problem: `10-19 Life admin/Opening hours.md`: An area's folder must contain only its categories.
- Resolution: move the file to the folder of an ID. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/Opening hours.md`

**R3. A category's folder must contain only its IDs.**

- Problem: `10-19 Life admin/11 Me/12.11 Electricity.md`: 12.11 must be in the folder of 12.
- Resolution: move the file. `10-19 Life admin/12 Home/12.11 Electricity.md`
- Problem: `10-19 Life admin/11 Me/11.11+ Copies.md`: 11.11+ Copies must be in the folder of 11.11.
- Resolution: convert the ID to a folder, and move the child. `10-19 Life admin/11 Me/11.11 Birth certificate/11.11+ Copies.md`

**R4. The W area's folder must contain only work packages and the archive.**

- Problem: `W0000-9999 Work packages/W0013 Visa for Japan.md`: A name in the W area must be in the format W0011~11.12 Title.
- Resolution: add the parent ID to the name. `W0000-9999 Work packages/W0013~11.12 Visa for Japan.md`

**R5. The archive's folder must contain only work packages.**

- Problem: `W0000-9999 Work packages/W0009~00.09 Archive/Readme.md`: The archive's folder must contain only work packages.
- Resolution: move the file to the folder of an ID or a work package.

**R6. The folder of an ID or a work package must contain only its own file, its children and its notes.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12) Photos.md`: 11.12) Photos must be named 11.12+ Photos.
- Resolution: rename the file. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Photos.md`
- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/14.33 Photos.md`: 14.33 must be in the folder of 14.
- Resolution: move the file.

In the first Problem, the new name is the number of the ID or the work package, `+`, a space and a title. The title is the name without the number, the parent ID of a work package, and each `+`, `~`, `)`, `…` and space that follows. If no characters remain, the title is `Title`.

**R7. The folder of a child, except Notes, must contain only its own file and its notes.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/11.12+ Japan.md`: A child's folder must contain only its own file and its notes.
- Resolution: move the file up one folder, or delete the number from the name. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/Japan.md`

**R8. The folder of Notes must contain only its own file.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Notes/Opening hours.md`: The folder of 11.12+ Notes must contain only its own file.
- Resolution: move the file up one folder. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/Opening hours.md`

**R9. A child that is a folder must contain its own file.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/`: The folder must contain a file named 11.12+ Visas.md.
- Resolution: create the file. An empty file is valid. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/11.12+ Visas.md`

**R10. The number of an area, a category, an ID, a work package, the W area or the archive must be unique.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship.md`, and `11.12 Driving licence.md` in the same folder: The number 11.12 must be unique.
- Resolution: assign the next number (section 7) to one of the two. `10-19 Life admin/11 Me/11.13 Passports, residency, & citizenship.md`

**R11. The name of a child or a note must be unique in the folder that it is in.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas.md`, and `11.12+ Visas/11.12+ Visas.md` in the same folder: The name 11.12+ Visas must be unique.
- Resolution: rename one of the two, or merge the two files. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas 2016.md`

Of two items that break R10 or R11, a program reads the first in this order, and the Problem is that of the other:

1. An item that is not in the archive.
2. A folder that contains its own file.
3. A folder that contains another `.md` file, if a file with the name of the folder is in the same place.
4. A file.
5. Any other folder.

If the two are equal in this order, the first is that whose name is first in the order of Unicode code points.

## 5. Contents of a file

A file is UTF-8 text. A line ends with LF or CRLF, and a byte order mark is ignored.

A file is frontmatter, then text. Both are optional, and an empty file is valid. Frontmatter is [YAML 1.2](https://yaml.org/spec/1.2.2/), with the core schema, between two `---` lines, and starts on line 1. Each key is a property. This document defines the keys that start with `jd-`. All properties are optional, and no rule applies to their values.

```
---
jd-description: Proof of where you were born and/or live.
jd-keywords:
  - travel document
jd-urls:
  - https://example.com/forms
  - "[Passport office](https://example.com/passports)"
jd-related:
  - "[[15.22 Travel insurance & claims]]"
jd-located-at:
  - "[[01.11+ Tool shelf]]"
---
```

| Key                    | Value                                                                                      | Item                                                |
| ---------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| `jd-title`             | text, only if the name is not the full title (section 7)                                   | an ID, a work package, a child                      |
| `jd-area-title`        | text, only if the name is not the full title                                               | an area, in `A0.00`                                 |
| `jd-category-title`    | text, only if the name is not the full title                                               | a category, in `AC.00`                              |
| `jd-description`       | text                                                                                       | an area, a category, an ID, a work package, a child |
| `jd-emoji`             | one emoji                                                                                  | an area, a category, an ID, a work package          |
| `jd-header`            | `true` or `false`. `true`: the ID is a Header, a divider above the IDs that follow, up to the next Header | an ID                                |
| `jd-state`             | `open` or `complete`. The default is `open`.                                               | a work package                                      |
| `jd-keywords`          | list of text                                                                               | an ID, a work package, a child                      |
| `jd-urls`              | list of URLs, or of Markdown links                                                         | an ID, a work package, a child                      |
| `jd-related`           | list of links. A relation applies to both items, and is written in one.                    | an ID, a work package, a child                      |
| `jd-located-at`        | list of links to locations (section 8)                                                     | an ID, a work package, a child                      |
| `jd-system-id`         | a letter, `A` to `Z`, and two digits: `A01`                                                | the system, in `00.00`                              |
| `jd-system-title`      | text                                                                                       | the system, in `00.00`                              |
| `jd-last-work-package` | a YAML number: the highest that was assigned, also to a deleted work package. `12` is `W0012`. | the system, in `00.00`                          |
| `jd-site-system`       | `las` or `sbs`, if the system is a copy of one from johnnydecimal.com                      | the system, in `00.00`                              |

The first line of a note is its title, as a heading: `# Opening hours`. The characters of the title are not escaped. Notes and the other children do not require this line.

**R12. A file must be UTF-8 text.**

- Problem: `11.12 Passports, residency, & citizenship.md`, saved as UTF-16: The file must be UTF-8 text.
- Resolution: save the file as UTF-8.

**R13. The frontmatter must be closed with `---`.**

- Problem: `11.12 Passports, residency, & citizenship.md`: The frontmatter must be closed with ---.

	```
	---
	jd-description: Proof of where you were born and/or live.
	```

- Resolution: add the closing line.

	```
	---
	jd-description: Proof of where you were born and/or live.
	---
	```

**R14. The frontmatter must be valid YAML keys and values.**

- Problem: `11.12 Passports, residency, & citizenship.md`: The frontmatter must be valid YAML keys and values.

	```
	---
	jd-description: Proof: where you were born and/or live
	---
	```

- Resolution: correct the YAML. A value that contains a colon and a space requires quotation marks.

	```
	---
	jd-description: "Proof: where you were born and/or live"
	---
	```

**R15. The own file of an ID or a work package must contain only properties.**

- Problem: `11.12 Passports, residency, & citizenship.md`: An ID's file must contain only properties.

	```
	The office is open on Saturdays.
	```

- Resolution: convert the ID to a folder, and move the text to `11.12 Passports, residency, & citizenship/11.12+ Notes.md`.

## 6. Links

A link is the name of an item in double square brackets, and not the `jd-title`. In a link to a note, the name of the item that contains the note precedes it. `#` precedes a heading.

```
[[11.12 Passports, residency, & citizenship]]
[[11.12 Passports, residency, & citizenship/Opening hours]]
[[11.12+ Visas]]
[[11.12+ Visas/2026-12-30 Japan]]
[[11.12+ Notes#Renewal]]
```

From outside the system, a link is a URL: `jd://`, the property `jd-system-id`, `/`, and the number of an item or the name in a link. The name is percent-encoded.

```
jd://A01/11.12
jd://A01/W0012
jd://A01/11.12+%20Visas
```

## 7. Programs that write

- A program does not change a key that this document does not define.
- A program writes a name in Unicode NFC. Some programs on Windows cannot open a file if the full path is longer than 260 characters.
- The next number of an ID is one more than the highest in its category, from `AC.11`. After `AC.99`, it is the lowest from `AC.11` that is not used. A number is used if an ID, a deleted ID in the trash, or a folder in the files folder uses it.
- The next number of a work package is one more than the highest that is used or is in `jd-last-work-package`, from `W0011`. The program writes this number to `jd-last-work-package`.
- If the title in the name is not the full title, the property `jd-title` contains the full title, without the number. Example: `11.13 Tax - 2025-26.md` contains `jd-title: "Tax: 2025/26"`. For a note, the first line contains the full title.

A title can contain any character. In the name, a program replaces these:

| In the title                            | In the name     |
| --------------------------------------- | --------------- |
| `/` `\` `\|`                            | `-`             |
| `:`                                     | a space and `-` |
| `"`                                     | `'`             |
| `*` `?` `<` `>`                         | deleted         |
| `[` `]` `#` `^`, in the title of a note | deleted         |
| `.` or an ID's number, at the start of the title of a note | deleted |

One space then replaces two or more, and each space at the start, and each space or period at the end, is deleted. If the title is longer than 200 bytes in UTF-8, the characters after 200 bytes are deleted. If no character remains, the title in the name is `Untitled`.

If these replacements do not convert `jd-title` to the title in the name, a program ignores `jd-title`: another program renamed the file.

# Optional parts

## 8. Labels and locations

Category `01` contains locations, and category `02` contains labels.

- A location is an ID in category 01, or a child of that ID. A label is an ID in category 02, or a child of that ID. The standard zeros (`01.00` to `01.09`, `02.00` to `02.09`), Notes and Headers are excluded.
- `@` and a name refer to a location or a label. `_` replaces each space: `@Tool_shelf` refers to `01.11+ Tool shelf`. In a comparison, a space equals `_`.
- A label applies to a child. In the child's title, each label precedes the other words, and one space follows each: `14.14+ @MGH @Kim_Lee Camp forms`.
- The property `jd-located-at` lists the locations of an item.

**R16. The name of a location or a label must be unique in 01 and 02.**

- Problem: `00-09 System/02 Labels/02.12 Family/02.12+ MGH.md`, and `00-09 System/02 Labels/02.11 People/02.11+ MGH.md`: The name MGH must be unique in 01 and 02. 02.11+ MGH uses the same name.
- Resolution: rename one of the two. `00-09 System/02 Labels/02.12 Family/02.12+ MGH Smith.md`

`@` refers to the first of the two, in the order of the numbers. An ID precedes its children. The Problem is that of the other.

## 9. Files folder

The files folder is a second folder, and contains all files that are not Markdown, such as a PDF. The [configuration file](https://johnnydecimal.com/documentation/configuration) of Johnny.Decimal, version 2, can contain the paths of the JDex and the files folder of each system.

The files folder contains folders for areas, categories and IDs. The layout and the names are those of the JDex: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`. Each folder is optional. The names of the files are free. A program ignores any other folder.

The folder of an ID contains the folders of its children. The name of a child's folder is `+ Title`: `11.12 Passports, residency, & citizenship/+ Visas/`. The W area and the archive contain the folders of work packages. R17 to R21 apply only to the folders of areas, categories and IDs. A folder breaks only the first of these rules that applies. A program does not read the contents of a folder that breaks R17.

**R17. The number of a folder must be in the JDex.**

- Problem: `10-19 Life admin/11 Me/11.15 Tax file number/`: 11.15 must be in the JDex.
- Resolution: create 11.15 in the JDex, or rename the folder.

**R18. A folder must be in the folder of its area or category.**

- Problem: `10-19 Life admin/12 Home/11.12 Passports, residency, & citizenship/`: The folder of 11.12 must be in the folder of 11.
- Resolution: move the folder. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`

**R19. The folder of a number must be unique.**

- Problem: `10-19 Life admin/11 Me/11.12 Passport/`, and `11.12 Passports, residency, & citizenship/` in the same folder: The folder of 11.12 must be unique. 10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship uses the same number.
- Resolution: move the files to one folder and delete the other, or rename one of the two.

A program uses the folder that does not break R21. If there is none, or more than one, it uses the first in the order of Unicode code points. The Problem is that of the other.

**R20. The name of a folder must contain a title.**

- Problem: `10-19 Life admin/11 Me/11.12/`: The folder's name must contain the title of 11.12.
- Resolution: rename the folder. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`

**R21. The title of a folder must be the title in the JDex, or the full title.** Case, the characters in the Unicode categories So, Sk, Me and Cf, such as emoji, and variation selectors are ignored.

- Problem: `10-19 Life admin/11 Me/11.12 Travel documents/`: The folder's title must be the title of 11.12.
- Resolution: rename the folder, or the ID. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`

## 10. The folder `.jd/`

`.jd/` is in the system's folder. Each folder in it is optional, and a program ignores all other files and folders in it.

| Folder        | Contains                                          | File                                     |
| ------------- | ------------------------------------------------- | ---------------------------------------- |
| `.jd/agents/` | the memory of AI agents                           | `.jd/agents/11.12/<computer>.md`         |
| `.jd/log/`    | check-ins: time worked on an ID or a work package | `.jd/log/11.12/2026-12-29T000200Z.md`    |
| `.jd/trash/`  | deleted items, for 30 days                        | `.jd/trash/2026-11-30T100400Z/11.12 Passports, residency, & citizenship.md` |

In the trash, a folder `.jd/` in the same folder contains the memory and the check-ins of the deleted item, and of all items in that item: `.jd/trash/2026-11-30T100400Z/.jd/log/11.12 Passports, residency, & citizenship/11.12/2026-12-29T000200Z.md`.

`agents/` and `log/` contain a folder for each address. In `log/`, an address is an ID or a work package: `11.12`, `W0012~11.12`. In `agents/`, an address can also be a child, a category, an area or the system: `11.12+ Visas`, `11`, `10-19`, `system`.

All times are UTC, in the form `YYYY-MM-DDTHH:MM:SSZ`. In the name of a file or a folder, the form is `YYYY-MM-DDTHHMMSSZ`. A value of `person` or `agent` is in lower case, and `_` replaces each space.

An agent adds an entry to the file of its computer, and does not change an earlier entry. `<computer>` is the host name, without the domain. `agent` and `person` are required.

```
## 2026-12-29T00:02:00Z agent=claude-code person=alex

The application form requires two photos.
```

A check-in is one file, named with the start time. `end` is the end of the check-in. `until` is the automatic end, the first 03:00 in local time after the start. If `end` is absent, the check-in is open, and ends at `until`. Only `person` is required.

```
## 2026-12-29T00:02:00Z person=alex until=2026-12-29T18:00:00Z end=2026-12-29T01:14:00Z

Renewed the passport online.
```

**R22. The first line of a check-in must be a heading that contains the start and `person`, and `end` must not be before the start.**

- Problem: `.jd/log/11.12/2026-12-29T000200Z.md`: The first line must be a heading such as `## 2026-12-29T00:02:00Z person=johnny`, and `end` must not be before the start.

	```
	Renewed the passport online.
	```

- Resolution: add the heading, or correct `end`.

	```
	## 2026-12-29T00:02:00Z person=alex

	Renewed the passport online.
	```

# Problems

## 11. Levels and notices

| Level     | Meaning                            | Rules and notices      |
| --------- | ---------------------------------- | ---------------------- |
| **Error** | the item, or its data, is not read | R1 to R14, R22, N1, N2 |
| **Warn**  | the item is read                   | R15 to R21             |
| **Info**  | no rule is broken                  | N3, N4                 |

For R9 and R12 to R14, a program reads the item without the data of the file. For each other error, it does not read the item.

A notice is a Problem that is not a broken rule:

- **N1**: the operating system denies access to a file or a folder. The text is the operating system's error. Resolution: change the permissions.
- **N2**: The files folder cannot be found, or cannot be read. Resolution: connect the drive, or choose the folder again.
- **N3**: @Bob does not exist in 01 or 02. Resolution: create the location or the label, or none.
- **N4**: No folder exists for 11.12. N4 applies to each area, each category and each ID, except category 01, its IDs and a Header, if no folder in the files folder uses the number. A folder that breaks R18 uses the number. Resolution: create the folder in the files folder, or none.

The path of a Problem is that of the item's own file, or of the item's folder if the folder does not contain that file. The path of a folder ends with `/`. The path for N4 is that of the folder that does not exist. The path of an item in the files folder starts at the files folder.
