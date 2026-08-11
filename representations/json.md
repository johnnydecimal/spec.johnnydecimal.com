# JSON representation

| Field              | Value                             |
| ------------------ | --------------------------------- |
| Version            | 0.2.0                             |
| Date               | 2026-08-11                        |
| Status             | Draft                             |
| Core specification | [0.2.0](../specification.md)      |
| Canonical URL      | https://spec.johnnydecimal.com    |
| Licence            | [CC BY 4.0](../LICENSE)           |

This document defines the JSON representation of a Johnny.Decimal system. It is the form that software reads and writes.

The [Johnny.Decimal specification](../specification.md) is the core specification. A document in this representation conforms when its system conforms and it satisfies every MUST-level requirement that applies to a document, in the core specification and in this representation.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14) ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

# Overview

This is an example document, shown with whitespace for reading. The written form has none (see Canonical form).

```json
{
  "10-19": { "type": "area", "title": "Life admin" },
  "11": { "type": "category", "title": "Me" },
  "11.01": { "type": "id", "title": "Birth certificate" },
  "11.02": {
    "type": "id",
    "title": "Passport",
    "children": [
      { "kind": "sub-note", "title": "Notes from the passport office" },
      { "kind": "extension", "title": "Belinda" }
    ],
    "metadata": {
      "expires": "2028-04-15",
      "pages": 34,
      "relates-to": ["11.01"]
    }
  },
  "A01": { "type": "system", "title": "My life" },
  "W0011": { "type": "work-package", "parent": "11.02", "title": "Renew passport" }
}
```

# Specification

## File

- A document MUST be a single JSON value: an object, as defined in [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259).
- A document MUST be encoded as UTF-8.
- A document MUST NOT start with a byte order mark.
- A document SHOULD use the extension `.jd.json`.

## Records

Each key of the top-level object is an item's number. Each value is that item's **record**, an object.

- A key MUST match the number pattern for its item type, as the core specification defines it.
- A key MUST NOT appear more than once in the top-level object. A parser MUST report a repeated key as an error.
- A record MUST contain a `type` field and a `title` field.
- A record MUST NOT contain a field that this document does not define.

| Type           | Key pattern             | Example key | `type` value     |
| -------------- | ----------------------- | ----------- | ---------------- |
| System         | `[A-Z][0-9][0-9]`       | `A01`       | `"system"`       |
| Area           | `[0-9]0-[0-9]9`         | `10-19`     | `"area"`         |
| Category       | `[0-9][0-9]`            | `11`        | `"category"`     |
| ID             | `[0-9][0-9].[0-9][0-9]` | `11.01`     | `"id"`           |
| Work package   | `W[0-9][0-9][0-9][0-9]` | `W0011`     | `"work-package"` |

- The `type` field MUST match the key's pattern. A key of `11` with a `type` of `"id"` is an error.
- The `title` field MUST be a string, and MUST satisfy the core specification's title rules.

### Rationale

The number is the key, so JSON's own rule that a name is unique in an object carries the core specification's uniqueness rule. A number that repeats is a broken document, not a last-value-wins merge.

The core specification's marker characters, `+` and `)`, do not appear in this representation. A marker joins a number and a title in a written line. This representation keeps them apart, so the `kind` field takes the marker's place (see Children).

## Fields

| Field      | Applies to                | Required                | Type   |
| ---------- | ------------------------- | ----------------------- | ------ |
| `type`     | Every record              | REQUIRED                | String |
| `title`    | Every record              | REQUIRED                | String |
| `parent`   | Work packages             | REQUIRED                | String |
| `children` | IDs and work packages     | OPTIONAL                | Array  |
| `metadata` | IDs and work packages     | OPTIONAL                | Object |

- A record MUST NOT contain a field that does not apply to its type. `metadata` on an area is an error.
- An empty `children` array and an empty `metadata` object are permitted. A writer SHOULD omit the field instead.

## Systems

A system's number is OPTIONAL in the core specification. This representation records the system only when the number exists:

- If the system has a number, the document MUST contain a system record.
- If the system has no number, the document MUST NOT contain a system record. This representation does not record an unnumbered system's title.
- A document MUST NOT contain more than one system record.

## Containment

The document holds the whole system, so an item's parent MUST appear in it. A parent with no children is valid. Orphans are not permitted.

- A category's area MUST appear in the document.
- An ID's category MUST appear in the document.
- A work package's `parent` field MUST hold the number of an ID that appears in the document.

The core specification defines which parent an area, a category, or an ID belongs to. This document does not repeat those rules.

## Children

A child has no number, so it cannot be a key. A child appears as an object in its parent's `children` array.

- A child object MUST contain a `kind` field and a `title` field, and no other field.
- The `kind` field MUST be `"sub-note"` or `"extension"`.
- On a work-package record, a child's `kind` MUST be `"sub-note"`. A work package takes no extension (see the core specification's Children section).
- The `children` field MUST NOT appear on a system, an area, or a category record.
- Children MUST appear in ascending order of `kind`, then `title`, compared by Unicode code point. Sub-notes thus come before extensions.

```json
"children": [
  { "kind": "sub-note", "title": "Notes from the licence office" },
  { "kind": "extension", "title": "Belinda" }
]
```

### Rationale

A JSON array has an order, and that order survives canonicalisation. This document must therefore define it, or two writers produce two different files for one system. The rule matches the plain-text index representation, where `)` (U+0029) sorts before `+` (U+002B).

## Metadata

The core specification defines metadata: the key rules, the value types, and the items that can have metadata. This section defines only the written form.

The `metadata` field is an object. Each name is a metadata key. Each value is a metadata value.

| Core type | JSON form |
| --------- | --------- |
| Text      | String    |
| Integer   | Number    |
| Boolean   | `true` or `false` |
| List      | Array     |
| Map       | Object    |

- A metadata key MUST satisfy the core specification's key rules. A key in a map MUST satisfy them too.
- A number MUST be an integer within the core specification's range: no fraction, no exponent.
- `null` MUST NOT appear. The core specification has no null: to clear a value, remove its key.
- The `metadata` field MUST NOT appear on a system, an area, or a category record.

### Rationale

The core specification's five value types are the five JSON types that are not null. No mapping is needed and none is invented.

## Canonical form

A document MUST use the canonical form of [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785), the JSON Canonicalization Scheme:

- No insignificant whitespace.
- Object names sorted by their UTF-16 code units.
- Shortest string escapes.

A parser MUST accept a document that is valid JSON but is not canonical. A writer MUST produce the canonical form.

### Rationale

A JSON object has no defined name order, so two writes of equal data can differ byte for byte. Synchronisation tools then report a conflict between two files that hold the same system. RFC 8785 removes the choice: one system has one written form, and a diff shows a change in the system, never a change in style. The plain-text index representation reaches the same result by other means.

Sorted names also put the document in reading order at no cost. Numbers are fixed width, so `10-19` sorts before `11`, which sorts before `11.01`. An area comes before its categories, and a category before its IDs. Systems and work packages sort after the numbers, because `A` and `W` follow the digits.

A parser accepts non-canonical input because JSON is written by many tools, and a document that a person edited by hand is still a document. Only the writer carries the cost.
