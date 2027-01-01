# Changelog

One entry per version, newest first. Each entry groups its changes as the core specification's Versioning section defines them: breaking, compatible, editorial.

## 0.3.0 – 2027-01-01

### Breaking

- `specification.md` is replaced. It now specifies a system as files and folders (#12), in 25 numbered rules, each with an example of the Problem and its resolution. It no longer specifies a system independently of a medium, and no longer defines conformance classes.
- The sub-note, `11.14) Title`, is removed. A note of an ID or a work package is a file without a number, in the folder of that item.
- A child of a work package is `W0012+ Title`, without the parent ID. 0.2.0 permitted only `W0012~11.14) Title`.
- A child can contain properties, and can contain notes if it is a folder.
- 14 more keys that start with `jd-` are defined. 0.2.0 defined only `jd-header`.

## 0.2.0 – 2026-08-11

### Breaking

- A work package takes no extension (#24). After a work package's parent reference, the only valid characters are a space and `)`. `W0011~11.14+ Title` is no longer a valid written form, and `+` in that position is reserved for future versions.
- JSON representation: on a work-package record, a child's `kind` must be `"sub-note"`.

### Compatible

- The core specification and both representations use semantic versioning. The core gains a Versioning section. The version and the date are now separate header fields.
- Title comparison is defined: case-sensitive, code point for code point, after NFC normalisation.

### Editorial

- Work packages: a parent reference names an ID, never a child. A child has no number, so this was always true. It is now stated, in the work-package constraints and in the Children rationale.
- Work packages: a number is claimed by writing it. There is no reservation mechanism.

## 0.1.0 – 2026-08-11

The draft as it stood when it adopted a version number. In brief:

- The core model: system, area, category, ID, work package, child.
- Conformance classes: system, document, parser, validator.
- Title rules: allowed characters, the 200-byte limit, NFC normalisation.
- Work packages: the `~` parent reference, and `W0000` through `W0010` reserved.
- Children: extensions and sub-notes, no grandchildren, no orphans.
- Metadata: key rules, five value types, no null, the `jd-header` key.
- Two representations: the plain-text index and JSON.
