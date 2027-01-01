# Johnny.Decimal specification

| Field         | Value                                          |
| ------------- | ---------------------------------------------- |
| Version       | 0.2.0                                          |
| Date          | 2026-08-11                                     |
| Status        | Draft                                          |
| Canonical URL | https://spec.johnnydecimal.com                 |
| Licence       | [CC BY 4.0](LICENSE)                           |

This document defines the structure and requirements for a Johnny.Decimal system.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

# Conformance

## Conformance classes

Four things can conform to this specification:

| Class     | Definition                                                                                      |
| --------- | ----------------------------------------------------------------------------------------------- |
| System    | A collection of areas, categories, IDs, work packages, and children, independent of any medium. |
| Document  | A concrete artifact holding a system in one representation.                                     |
| Parser    | Software that reads a document.                                                                 |
| Validator | A parser that reports violations.                                                               |

A requirement that names a parser or a validator applies to that class alone. Every other requirement applies to a system or to a document.

A system conforms when it satisfies every MUST-level requirement in this specification that applies to a system.

A document conforms when its system conforms and it satisfies every MUST-level requirement that applies to a document, in this specification and in its representation.

A parser conforms when it satisfies every MUST-level requirement that names a parser, in this specification and in the representation that it reads.

A validator conforms when it conforms as a parser and it reports as defined below.

## Reporting

- A validator MUST report a violation of a MUST or MUST NOT requirement as an **error**.
- A validator MUST report a violation of a SHOULD or SHOULD NOT requirement as a **warning**.
- A validator MUST NOT report a violation that does not exist.

## Partial conformance

There is no partial conformance. A system, document, parser, or validator conforms, or it does not.

# Versioning

This specification uses [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html): MAJOR.MINOR.PATCH. For a specification, the parts mean:

- MAJOR: a breaking change. A system, document, or parser that conforms to the previous version can fail to conform to this one.
- MINOR: a compatible addition, for example a new `jd-` key. Everything that conforms to the previous version conforms to this one.
- PATCH: an editorial change: a clarification, a rationale, a fixed typo. Conformance does not change.

While the major version is 0, this specification is a draft, and any change can be breaking.

Each representation has its own version, in the same scheme. Its header states the version of the core specification that it targets.

# Terminology

- **Domain**: a group of systems whose numbers share one namespace. You decide where a domain's boundary is. Systems in separate domains do not conflict.
- **Item**: a system, area, category, ID, work package, or child.
- **Number**: every area, category, ID, and work package has a number. A system number is optional (see Systems). Examples: `A01`, `10-19`, `11`, `11.01`, `W0011`.
- **Pattern**: a rule for the exact characters of a number, a key, or a value. A pattern matches only when it matches the whole text. A period in a pattern is the period character.
- **Title**: the text that follows a number, a parent reference, or a marker.
- **Representation**: a set of rules for writing a system in a medium. Each representation is specified in [representations/](representations/).
- **JDex**: the document that defines a system – a plain-text file, a database; any concrete form that conforms to this specification. An item that is not in the JDex is not in the system. The name is short for Johnny.Decimal index.

---

# Titles

Every system, area, category, ID, work package, and child MUST have a title.

## Format

A title:

- MUST contain at least 1 character.
- MUST NOT be longer than 200 bytes when encoded as UTF-8.
- When a title is written after a number, after a work package's parent reference, or after a child's marker, a single space MUST separate them. The five forms for an ID, a work package, and their children are:

```text
11.11 Title
11.11+ Title
11.11) Title
W0011~11.14 Title
W0011~11.14) Title
```

## Markers

When a numbered item is written, the character that follows its number – for a work package, its parent reference – MUST be one of:

| Character | What follows          |
| --------- | --------------------- |
| a space   | The item's title.     |
| `+`       | An extension's title. |
| `)`       | A sub-note's title.   |

Extensions and sub-notes are children (see Children). Not every item takes every marker:

- After an ID's number, all three characters are valid.
- After a work package's parent reference, the character MUST be a space or `)`. A work package takes no extension (see Children).
- After the number of a system, an area, or a category, the character MUST be a space. Systems, areas, and categories take no children.

All other characters in this position are reserved for future versions of this specification. So is `+` after a work package's parent reference.

## Characters

A title:

- MUST NOT contain these characters: `/ \ : * ? " < > | # ^ [ ]`
- MUST NOT contain control characters (Unicode category Cc). This forbids newlines and tabs.
- MUST NOT start or end with a space.
- MUST NOT start with `+` or `)`. A title that opens with a marker character imitates a child.
- MUST NOT end with a period.
- MAY contain all other Unicode characters. This includes emoji.

## Normalisation

The normal form of a title is Unicode Normalization Form C (NFC), as [UAX #15](https://www.unicode.org/reports/tr15/) defines it.

- A title SHOULD be written in NFC.
- A title MUST be normalised to NFC before its bytes are counted and before it is compared with another title.

## Uniqueness

- Two items MAY have the same title. There is one exception (see Children).
- Title comparison is case-sensitive. Two titles are equal when their NFC forms are identical, code point for code point. `Foo` and `foo` are different titles.

## Rationale

- These rules make a title safe on macOS, Linux, and Windows, and in Obsidian. The rules come from the strictest of these targets.
- 200 bytes ensures this fits in the 255-byte filename limit with plenty of room to spare. You should prefer shorter titles.
- One character can be written more than one way. macOS writes 'é' as `e` plus a combining accent; most other systems write it as one code point. The two look the same, do not compare equal, and differ in byte count. NFC picks the single code point, so one title has one length and one identity. NFC is the form that the web and most tools already produce.
- Comparison is case-sensitive because the alternative needs Unicode case folding, which is large and locale-dependent. A medium that folds case itself – a default macOS or Windows volume – gets its own rules in its representation.

# Systems

## Definition

A **system** is a collection of areas, categories, IDs, work packages, and children.

## System number

A system number is OPTIONAL.

If present, the system number:

- MUST match the pattern `[A-Z][0-9][0-9]`.
- MUST be unique in its domain.

You decide where a domain's boundary is, so a validator cannot see it. This rule binds the person who runs the domain, not the validator.

## Constraints

- A system without a number is valid. A representation MAY omit an unnumbered system's title.
- A system contains zero or more areas.
- A system contains zero or more work packages.

# Areas

## Definition

An **area** is a high-level grouping of categories. Think of it as an 'area of your life'.

## Format

An area's number MUST be one of: `00-09`, `10-19`, `20-29`, `30-39`, `40-49`, `50-59`, `60-69`, `70-79`, `80-89`, `90-99`.

## Constraints

- An area's number MUST be unique within its system.
- An area contains zero or more categories.

# Categories

## Definition

A **category** is a grouping of related IDs.

## Format

A category's number MUST match the pattern `[0-9][0-9]`.

## Constraints

- A category's number MUST be unique within its system.
- A category MUST belong to exactly one area: the area whose first digit matches the category's first digit. Example: category `11` belongs to area `10-19`.
- A category's area MUST exist in the system.
- A category contains zero or more IDs.

# IDs

## Definition

An **ID** is the fundamental unit of organisation in a Johnny.Decimal system. An ID represents a single project, topic, or collection of related items.

## Format

An ID's number MUST match the pattern `[0-9][0-9].[0-9][0-9]`.

The part before the `.` is the **category component**. The part after the `.` is the **ID component**.

## Constraints

- An ID's number MUST be unique within its system.
- An ID MUST belong to exactly one category: the category whose number matches the ID's category component. Example: ID `15.52` belongs to category `15`.
- An ID's category MUST exist in the system.

# Work packages

## Definition

A **work package** is a discrete piece of work that belongs to an ID. An ID represents a thing that persists; a work package represents work related to that thing.

## Format

A work package's number MUST match the pattern `W[0-9][0-9][0-9][0-9]`.

A work package's number MUST be written with its **parent reference**: a `~` followed by the number of the ID the work package belongs to. The title follows the parent reference. Example: `W0011~11.14 Renew driver licence` is work package `W0011`, which belongs to ID `11.14`.

## Constraints

- A work package's number MUST be unique within its system.
- A work package MUST belong to exactly one ID: the ID whose number matches its parent reference. Example: work package `W0011~11.14` belongs to ID `11.14`.
- A parent reference names an ID, never a child. A child has no number (see Children), so a work package cannot belong to an extension or a sub-note.
- A work package's ID MUST exist in the system.

## Reserved numbers

- Work package numbers `W0000` through `W0010` are reserved for system management. This mirrors the standard zeros (see Metadata).
- The first user work package should be `W0011`. A validator cannot tell a user work package from a system-management one, so this is guidance, not a rule.
- This version of the specification assigns no meaning to any reserved number.

## Rationale

- A number is claimed by writing it into the JDex. There is no reservation mechanism: a filesystem has no sequence generator, and this specification does not invent one. When two people claim one number at the same time, the duplicate violates the uniqueness rule, and a validator reports it after the fact. Prevention is the operator's job.

# Children

## Definition

A **child** is an item that belongs to an ID or a work package. A child is one of two kinds:

- An **extension**: a child that repeats across the system. Its marker is `+`. An extension belongs to an ID.
- A **sub-note**: a one-off child. Its marker is `)`. A sub-note belongs to an ID or a work package.

## Format

A child is written as its parent's number, then its **marker**, then the child's title. When the parent is a work package, the marker follows the parent reference.

A single space MUST separate the marker and the title. The space is a separator, not part of the title.

A sub-note's title MAY contain `)` or `+`. An extension's title MAY contain `)` but MUST NOT contain `+`. This reserves a future form in which one child carries more than one extension title.

Examples:

- `11.14) Notes from the licence office` is a sub-note of ID `11.14`.
- `11.14+ Belinda` is an extension of ID `11.14`.
- `53.07+ E32` is an extension of ID `53.07`.
- `W0012~31.13) Video production checklist` is a sub-note of work package `W0012`.

## Constraints

- A child MUST belong to exactly one ID or work package: the item whose number – for a work package, its parent reference – precedes the marker.
- A work package's child MUST be a sub-note. Only an ID takes an extension.
- A child's parent MUST exist in the system.
- Two children of one parent MUST NOT have the same kind and the same title.
- A child MUST NOT have children.
- A child has no metadata of its own: it inherits its parent's metadata.

## Rationale

- Extensions are systematic: related extensions share one title across the system – `11.11+ Belinda`, `13.42+ Belinda`. A search for `+ Belinda` finds them all. The mandatory space is what makes this search reliable. There is exactly one way to write an extension, so the bytes always match.
- In contrast, sub-notes are one-offs.
- A work package takes no extension. When a work package needs more room, create another work package. This rule also keeps the written form unambiguous: `W0011~11.11+ Title` cannot mean 'work package `W0011`, related to the extension `11.11+ Title` of ID `11.11`'. A parent reference names an ID, never a child.
- A validator cannot check intent, so when to use which kind is guidance, not a rule.
- Characters this specification does not claim, such as `@`, are free for you to use – multi-tagging inside a title, for example. You look after your own parsing.

# Metadata

## Definition

**Metadata** is a collection of key/value pairs attached to an ID or a work package.

## Applicability

- Metadata MAY be attached to IDs and work packages.
- Metadata MUST NOT be attached to systems, areas, categories, or children.

### Rationale

IDs and work packages are the only places in a Johnny.Decimal system where data exists. A child inherits its parent's metadata (see Children). Metadata about higher-level structures is stored using **standard zeros**:

| Structure     | Standard zero |
| ------------- | ------------- |
| System        | `00.00`       |
| Area `20-29`  | `20.00`       |
| Category `21` | `21.00`       |

To store metadata about category `21`, attach it to ID `21.00`. To store metadata about area `20-29`, attach it to ID `20.00`. To store metadata about the system itself, attach it to ID `00.00`.

Standard zeros are a convention. This specification does not reserve these numbers, and a validator does not check them.

## Keys

Keys that start with `jd-` are reserved for this specification. All other keys belong to the user.

A metadata key:

- MUST contain at least 1 character.
- MUST match the pattern `[a-z][a-z0-9_-]*`. This forbids uppercase: keys compare byte-for-byte in every representation.
- MUST be unique within the metadata of a single ID or work package.
- SHOULD NOT start with `jd-` unless this specification defines it.

A later version of this specification may define more `jd-` keys. This rule is a SHOULD NOT so that a validator reports an unknown `jd-` key as a warning, not an error. A document written for a later version still conforms to this one.

## Reserved keys

This version defines one reserved key.

| Key         | Type    | Meaning                                                    |
| ----------- | ------- | ---------------------------------------------------------- |
| `jd-header` | Boolean | The item is a header. It labels the items that follow it. |

- `jd-header` is OPTIONAL. An item without the key is not a header.
- `jd-header` is the only source of truth for this fact. A representation MAY also show a header with a visual mark, but that mark is decoration. A parser MUST NOT read a header from it, and a document MUST NOT rely on it.

### Rationale

One fact has one home. The file-system representation writes a header's filename with a `■`, which a person reads at a glance in a folder listing. A person may not want that character in a filename, and a representation with no filenames cannot use it at all. So the mark is optional and the key is not.

## Values

A metadata value MUST be one of these types:

- **Text**: a sequence of zero or more Unicode characters. It MUST NOT contain control characters (Unicode category Cc), except tab, line feed, and carriage return.
- **Integer**: a whole number from -(2^53 - 1) to 2^53 - 1. This is the interoperable range of [I-JSON](https://www.rfc-editor.org/rfc/rfc7493): the largest that survives every representation, including JSON parsed as IEEE 754 doubles.
- **Boolean**: true or false.
- **List**: an ordered sequence of zero or more values.
- **Map**: a set of key/value pairs. A key in a map MUST follow the metadata key rules and MUST be unique within its map.

There is no null value. To clear a value, remove its key.

Each representation defines how it writes each type.
