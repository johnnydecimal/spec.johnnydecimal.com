> Written by Claude.

# Johnny.Decimal on disk

| Field         | Value                          |
| ------------- | ------------------------------ |
| Version       | 0.3.0                          |
| Date          | 2027-01-01                     |
| Status        | Draft                          |
| Canonical URL | https://spec.johnnydecimal.com |
| Licence       | [CC BY 4.0](LICENSE)           |

The version number is that of [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). While the major version is 0, any change can be breaking. [CHANGELOG.md](CHANGELOG.md) lists the changes.

A system is a folder of Markdown files, the JDex.

Each rule contains the word *must*, and is numbered R1 to R25. A Problem is a broken rule, or one of the four exceptions in section 9. An example follows each rule: the path and the text of the Problem, as `jd problems` prints them, and the resolution.

## 1. Layout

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
  W0009 Archive/                                    archive
    W0011~11.12 Passport renewal 2016.md            archived work package
.agents/  .log/  .trash/                            section 7
```

- An ID, a work package, Notes or a child is one file, or a folder. In the folder, the file of the same name is its *own file*.
- An ID or a work package that contains Notes, a child or a note is a folder. A child that contains a note is a folder.
- The own file of an ID or a work package contains only properties. In a folder, this file is optional.
- The own file of a child contains its properties and its text. In a folder, this file is required.
- A note contains only text.
- The IDs `AC.00` to `AC.09` are the standard zeros, and are reserved. The first ID of a category is `AC.11`.
- `AC.00` contains the properties of its category. `A0.00` contains the properties of its area and its category. `00.00` contains the properties of the system, area 00-09 and category 00.
- Area `00-09` is for the management of the system. Category `01` contains locations, and category `02` contains labels (section 4).
- `W0000` to `W0010` are reserved. The first work package is `W0011`.

## 2. Names

In a format, `AC` and `ID` are each two digits, and `A` and `n` are each one digit.

| Item         | Format                           | Example                                     |
| ------------ | -------------------------------- | ------------------------------------------- |
| Area         | `A0-A9 Title`                    | `10-19 Life admin`                          |
| Category     | `AC Title`                       | `11 Me`                                     |
| ID           | `AC.ID Title`                    | `11.12 Passports, residency, & citizenship` |
| W area       | `W0000-9999 Title`               | `W0000-9999 Work packages`                  |
| Work package | `Wnnnn~AC.ID Title`              | `W0012~11.12 Passport renewal`              |
| Archive      | `W0009 Title`                    | `W0009 Archive`                             |
| Notes        | `AC.ID+ Notes` or `Wnnnn+ Notes` | `11.12+ Notes`                              |
| Child        | `AC.ID+ Title` or `Wnnnn+ Title` | `11.12+ Visas`, `W0012+ Checklist`          |
| Note         | `Title`                          | `Opening hours`                             |

- In `A0-A9`, the two `A` digits are the same.
- The `AC.ID` after the `~` is the work package's parent ID.
- One space precedes the title.
- The words of a title are free, except Notes. No child is titled Notes.
- `11.12+ Notes` contains the text of 11.12.
- The name of a note cannot start with the number of an ID or a work package.
- The first line of a note is its title, as a heading: `# Opening hours`. Notes and children do not require this line. The file name of the note is the same title. In the file name, `-` replaces each `/`, `:` and `\`, and the characters `[ ] # ^ |` are deleted.
- The name of any other item cannot contain `/` or `:`. In the name, `-` replaces `/`, and a space and `-` replace `:`. The property `jd-title` then contains the full title, without the number. Example: `11.13 Tax - 2025-26.md` contains `jd-title: "Tax: 2025/26"`.

A program reads `.md` files, and these folders:

- At the top: areas and the W area.
- In an area: categories.
- In a category: IDs.
- In the W area: work packages and the archive. In the archive: work packages.
- In an ID or a work package: its children.

A folder in any other place breaks a rule (R1 to R6) in these cases:

- The name is in the format of an ID, a work package, the W area, the archive, Notes or a child.
- The name is in the format of an area or a category, and the folder is not in an ID, a work package or a child. There, `12 Monkeys` is not a category.
- The name starts with the number of an ID or a work package, and the folder is in an area, a category, the W area or the archive.

A program ignores any other folder, each hidden file or folder that is not in section 7, and each path that matches a pattern in `.jdignore`. `.jdignore` is a file at the top, and contains one pattern per line. A program does not read the contents of a folder that it ignores, or of a folder in the wrong place.

## 3. Places

**R1. An area and the W area must be at the top of the system. A category must be in the folder of its area.**

- Problem: `10-19 Life admin/21 Money/`: 21 must be in the folder of 20-29.
- Resolution: move the folder. `20-29 Finance/21 Money/`

**R2. An ID must be in the folder of its category.**

- Problem: `10-19 Life admin/11 Me/12.11 Electricity.md`: 12.11 must be in the folder of 12.
- Resolution: move the file or the folder. `10-19 Life admin/12 Home/12.11 Electricity.md`

**R3. A child must be in the folder of its ID or work package.**

- Problem: `10-19 Life admin/11 Me/11.11+ Copies.md`: 11.11+ Copies must be in the folder of 11.11.
- Resolution: convert the ID to a folder, and move the child. `10-19 Life admin/11 Me/11.11 Birth certificate/11.11+ Copies.md`

**R4. An area's folder must contain only categories.**

- Problem: `10-19 Life admin/Opening hours.md`: An area's folder must contain only categories.
- Resolution: move an ID to its category, and any other file to the folder of an ID. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/Opening hours.md`

**R5. A category's folder must contain only its IDs.**

- Problem: `10-19 Life admin/11 Me/Opening hours.md`: A category's folder must contain only its IDs.
- Resolution: as for R4.

**R6. A work package must be in the folder of the W area or the archive, and the archive must be in the folder of the W area. The W area's folder must contain only work packages and the archive. The archive's folder must contain only work packages.**

- Problem: `W0000-9999 Work packages/W0013 Visa for Japan.md`: The W area's folder must contain only work packages.
- Resolution: add the parent ID to the name. `W0000-9999 Work packages/W0013~11.12 Visa for Japan.md`

**R7. In an ID or a work package, a file name that starts with the number of an ID or a work package must be the name of a child of that ID or work package.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12) Photos.md`: A file whose name starts with the number of an ID or a work package must be named 11.12+ Title.
- Resolution: rename the file, or move the file to the ID that the name contains. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Photos.md`

**R8. A child that is a folder must contain its own file.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/`: The folder must contain a file named 11.12+ Visas.md.
- Resolution: create the file. An empty file is valid. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/11.12+ Visas.md`

**R9. A child's folder must contain only its own file and its notes.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/11.12+ Japan.md`: A child's folder must contain only its own file and its notes.
- Resolution: move the file up one folder, or delete the number from the name. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/Japan.md`

**R10. The folder of Notes must contain only its own file.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Notes/Opening hours.md`: The folder of 11.12+ Notes must contain only its own file.
- Resolution: move the file up one folder. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/Opening hours.md`

## 4. Numbers and names that are unique

**R11. The number of an area, a category, an ID or a work package must be unique.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship.md`, and `11.12 Driving licence.md` in the same folder: The number 11.12 must be unique.
- Resolution: assign another number to one of the two: for an ID, the lowest from `AC.11` that no ID and no folder in the files folder uses, and for a work package, one more than the highest. `10-19 Life admin/11 Me/11.13 Passports, residency, & citizenship.md`

**R12. The name of a child must be unique.**

- Problem: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas/11.12+ Visas.md`, and `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas.md`: The name 11.12+ Visas must be unique.
- Resolution: rename one of the two, or merge the two files. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/11.12+ Visas 2016/11.12+ Visas 2016.md`

- A location is an ID in category 01, or a child of that ID. A label is an ID in category 02, or a child of that ID. The standard zeros (`01.00` to `01.09`, `02.00` to `02.09`), Notes and Headers are excluded.
- `@` and a name refer to a location or a label. `_` replaces each space: `@Tool_shelf` refers to `01.11+ Tool shelf`.
- A label applies to a child. In the child's title, each label precedes the other words, and one space follows each: `14.14+ @MGH @Kim_Lee Camp forms`.
- The property `jd-located-at` lists the locations of an item.
- A comparison of two names ignores case, and a space equals `_`.

**R13. The name of a location or a label must be unique in 01 and 02.**

- Problem: `00-09 System/02 Labels/02.12 Family/02.12+ MGH.md`, and `00-09 System/02 Labels/02.11 People/02.11+ MGH.md`: The name MGH must be unique in 01 and 02. 02.11+ MGH uses the same name.
- Resolution: rename one of the two. `00-09 System/02 Labels/02.12 Family/02.12+ MGH Smith.md`

## 5. Contents of a file

A file is frontmatter, then text. Both are optional, and an empty file is valid. Frontmatter is YAML between two `---` lines, and starts on line 1. Each key is a property. This document defines the keys that start with `jd-`. A program does not change any other key. All properties are optional, and no rule applies to their values.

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
| `jd-title`             | text, only if the name is not the full title                                               | an ID, a work package, a child                      |
| `jd-area-title`        | text, only if the name is not the full title                                               | an area, in `A0.00`                                 |
| `jd-category-title`    | text, only if the name is not the full title                                               | a category, in `AC.00`                              |
| `jd-description`       | text                                                                                       | an area, a category, an ID, a work package, a child |
| `jd-emoji`             | one emoji                                                                                  | an area, a category, an ID, a work package          |
| `jd-header`            | `true` or `false`. `true`: the ID is a Header, a divider above the IDs that follow, up to the next Header | an ID                                               |
| `jd-state`             | `open` or `complete`. The default is `open`.                                               | a work package                                      |
| `jd-keywords`          | list of text                                                                               | an ID, a work package, a child                      |
| `jd-urls`              | list of URLs, or of Markdown links                                                         | an ID, a work package, a child                      |
| `jd-related`           | list of links. A relation applies to both items, and is written in one.                                     | an ID, a work package, a child                      |
| `jd-located-at`        | list of links to locations                                                                 | an ID, a work package, a child                      |
| `jd-system-id`         | a letter and two digits, `A01`                                                             | the system, in `00.00`                              |
| `jd-system-title`      | text                                                                                       | the system, in `00.00`                              |
| `jd-last-work-package` | a YAML number: the highest that was assigned, also to a deleted work package. `12` is `W0012`.                 | the system, in `00.00`                              |
| `jd-site-system`       | `las` or `sbs`, if the system is a copy of one from johnnydecimal.com                      | the system, in `00.00`                              |

**R14. A file must be UTF-8 text.**

- Problem: `11.12 Passports, residency, & citizenship.md`, saved as UTF-16: The file must be UTF-8 text.
- Resolution: save the file as UTF-8.

**R15. The frontmatter must be closed with `---`.**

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

**R16. The frontmatter must be valid YAML keys and values.**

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

**R17. The own file of an ID or a work package must contain only properties.**

- Problem: `11.12 Passports, residency, & citizenship.md`: An ID's file must contain only properties.

	```
	The office is open on Saturdays.
	```

- Resolution: convert the ID to a folder, and move the text to `11.12 Passports, residency, & citizenship/11.12+ Notes.md`.

R17 and R18 do not apply to a child. In the file of an ID or a work package, text that breaks R18 or R19 also breaks R17. Resolve R19 first, then R18, then R17.

**R18. The description must be in the property `jd-description`.**

- Problem: `11.12 Passports, residency, & citizenship.md`: The description must be in the property jd-description.

	```
	> Proof of where you were born and/or live.
	```

- Resolution: move the description to the property.

	```
	---
	jd-description: Proof of where you were born and/or live.
	---
	```

**R19. Metadata must be in properties.**

- Problem: `11.12 Passports, residency, & citizenship.md`: Metadata must be in properties.

	```
	- Related:
		- [[15.22 Travel insurance & claims]]
	- Owner: Alex

	- - -
	```

- Resolution: convert the ID to a folder. Move Related, URL and Location to `jd-related`, `jd-urls` and `jd-located-at`, and all other lines to a note, `11.12 Passports, residency, & citizenship/Imported properties.md`.

	```
	---
	jd-related:
	  - "[[15.22 Travel insurance & claims]]"
	---
	```

## 6. Links

A link is the name of an item in double square brackets, and not the `jd-title`. In a link to a note, the name of the item that contains the note precedes it. `#` precedes a heading.

```
[[11.12 Passports, residency, & citizenship]]
[[11.12+ Visas]]
[[11.12+ Visas/2026-12-30 Japan]]
[[11.12+ Notes#Renewal]]
```

From outside the system, a link is a URL that contains the system's ID: `jd://A01/11.12`.

## 7. Hidden folders

These folders are at the top of the system, and are optional. `.agents/` and `.log/` contain a folder for each address. In `.log/`, an address is an ID or a work package: `11.12`, `W0012~11.12`. In `.agents/`, an address can also be a child, a category, an area or the system: `11.12+ Visas`, `11`, `10-19`, `system`.

| Folder     | Contains                      | File                                    |
| ---------- | ----------------------------- | --------------------------------------- |
| `.agents/` | the memory of AI agents       | `.agents/11.12/<computer>.md`           |
| `.log/`    | check-ins: time worked on an ID or a work package | `.log/11.12/2026-12-29T000200Z.md` |
| `.trash/`  | deleted items, for 30 days    | `.trash/2026-11-30T100400Z/11.12 Passports, residency, & citizenship.md` |

All times are UTC. A value of `person` or `agent` is in lower case, and `_` replaces each space.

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

**R20. The first line of a check-in must be a heading that contains the start and `person`, and `end` must not be before the start.**

- Problem: `.log/11.12/2026-12-29T000200Z.md`: The first line must be a heading such as `## 2026-12-29T00:02:00Z person=johnny`, and `end` must not be before the start.

	```
	Renewed the passport online.
	```

- Resolution: add the heading, or correct `end`.

	```
	## 2026-12-29T00:02:00Z person=alex

	Renewed the passport online.
	```

## 8. Files folder

The files folder is a second folder, and contains all files that are not Markdown, such as a PDF. It contains folders for areas, categories and IDs. The layout and the names are those of the JDex: `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`. Each folder is optional. The names of the files are free. A program ignores any other folder.

The folder of an ID contains the folders of its children. The name of a child's folder is `+ Title`: `11.12 Passports, residency, & citizenship/+ Visas/`. The W area and the archive contain the folders of work packages. R21 to R25 apply only to the folders of areas, categories and IDs.

**R21. The number of a folder must be in the JDex.**

- Problem: `10-19 Life admin/11 Me/11.15 Tax file number/`: 11.15 must be in the JDex.
- Resolution: create 11.15 in the JDex, or rename the folder.

**R22. A folder must be in the folder of its area or category.**

- Problem: `10-19 Life admin/12 Home/11.12 Passports, residency, & citizenship/`: The folder of 11.12 must be in the folder of 11.
- Resolution: move the folder. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`

**R23. The folder of a number must be unique.**

- Problem: `10-19 Life admin/11 Me/11.12 Passport/`, and `11.12 Passports, residency, & citizenship/` in the same folder: The folder of 11.12 must be unique. 10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship uses the same number.
- Resolution: move the files to one folder and delete the other, or rename one of the two.

**R24. The name of a folder must contain a title.**

- Problem: `10-19 Life admin/11 Me/11.12/`: The folder's name must contain the title of 11.12.
- Resolution: rename the folder. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`

**R25. The title of a folder must be the title in the JDex.** Case, emoji and symbols are ignored.

- Problem: `10-19 Life admin/11 Me/11.12 Travel documents/`: The folder's title must be the title of 11.12.
- Resolution: rename the folder, or the ID. `10-19 Life admin/11 Me/11.12 Passports, residency, & citizenship/`

## 9. Every Problem

- **Error**: the item, or its data, is not read.
- **Warn**: the item is read.
- **Info**: no rule is broken.

| Class            | Level | Rules            |
| ---------------- | ----- | ---------------- |
| `metadata-block` | warn  | R19              |
| `description`    | warn  | R18              |
| `text`           | warn  | R17              |
| `file-name`      | error | R7, R9           |
| `place`          | error | R1 to R6, R10    |
| `missing-file`   | error | R8               |
| `unreadable`     | error | R14, R15, R16, R20 |
| `clash`          | error | R11, R12         |
| `name`           | warn  | R13              |
| `files-folder`   | warn  | R21 to R25       |
| `missing-name`   | info  | none             |
| `no-folder`      | info  | none             |

A file or a folder in the wrong place is one Problem. Its place determines the rule:

| Place of the file                    | The first of these that applies |
| ------------------------------------ | ------------------------------- |
| an area                              | R4                              |
| a category                           | R2, R3, R5                      |
| the W area, the archive              | R3, R6                          |
| an ID, a work package                | R7                              |
| a child                              | R9                              |
| Notes                                | R9, R10                         |

For a folder in the wrong place (section 2), the name determines the rule:

| Name of the folder                                    | Rule                                |
| ----------------------------------------------------- | ----------------------------------- |
| an area, the W area, a category                       | R1                                  |
| an ID                                                 | R2                                  |
| a child, Notes                                        | R3                                  |
| a work package, the archive                           | R6                                  |
| any other that starts with the number of an ID or a work package | the rule of the place: R4, R5 or R6 |

In the files folder, the first of R21, R22, R23, R24 and R25 that applies determines the rule.

Two items that are not unique (R11, R12, R13, R23) are one Problem. For R11 and R12, only one of the two is read.

Four Problems are not broken rules:

- `unreadable`, error: the operating system denies access to a file or a folder. The text is the operating system's error. Resolution: change the permissions.
- `files-folder`, error: The files folder cannot be found, or cannot be read. Resolution: connect the drive, or choose the folder again.
- `missing-name`, info: @Bob does not exist in 01 or 02. Resolution: create the location or the label, or none.
- `no-folder`, info, for an area, a category or an ID, but not for a Header: No folder exists for 11.12. Resolution: create the folder, or none.
