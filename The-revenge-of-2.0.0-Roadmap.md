I'd like to make a roadmap for ASDF 2.0. I started this page before discovering [2.0.0-roadmap](2.0.0-roadmap) and will combine these once I've read that page. I first want to transfer my largely personal notes to this page for feedback.

I'm proposing that we make some changes to the file format to address a few issues that have been encountered over the past few years of ASDF use. Some of these changes are "breaking" and will require a major version bump.

# Changes for both the current and later versions

## Remove link between format and schemas

The current standard contains the following [statement](https://www.asdf-format.org/projects/asdf-standard/en/1.1.1/versioning.html#relationship-of-version-numbers):

> The major number in the standard version is incremented whenever the major number in the file format version is incremented.

I propose we remove this link between the file format version and schema versions from the **current standard**. I see no reason why a format 2.0 would require an update to every standard schema.

## Terminology

The use of "standard" to refer to:
- the document describing the file format
- the collection of core schemas
- the python package that provides the above schemas

is confusing. Especially since the above are each versioned separately (we're currently using file format 1.0.0, core schemas 1.6.0 and python package 1.1.1). Use of "standard" also leads to confusion among astronomers who assume that "ASDF standard" should define keywords like the "FITS standard".

I propose that we rename:
- the document describing the file format to the "specification"
- the collection of core schemas as the "core schemas"
- the python package ideally to "asdf-core-schemas" (although this renaming would be the most disruptive change as all downstream packages would need to change imports, so perhaps we leave this one as "asdf-standard")

We can continue to use ASDF (all uppercase) when referring to the file format but when additional context is needed use "ASDF file format" instead of "ASDF standard".

This document will use the above new terminology.

# Decouple schemas and format

The current specification [contains](https://www.asdf-format.org/projects/asdf-standard/en/1.1.1/versioning.html#handling-version-mismatches):

> Writing out a file that mixes versions of schema from different versions of the ASDF standard is not recommended, though such a file should be accepted by readers given the rules above.

The python asdf library may not follow this (see https://github.com/asdf-format/asdf/issues/1916) but my proposal here is to remove this recommendation and instead treat the core schemas the same as schemas from other extensions. The wording might change to:

> It is recommended that extension maintainers and implementation developers avoid writing files that mix tags from different versions of the same extension in a single file. However all implementations must support loading files with tags from different versions of the same extension and deserialize the tagged contents when deserialization is requested.

The above text is an attempt at formalizing the way the current asdf library handles tags from different versions of a given extension. Perhaps asdf could warn on write if multiple versions are used but that could be left up to the implementation or defined in the specification if we want to be more prescriptive about warnings.

The end result of this change would be that files could contain for example ndarray-1.0.0 and ndarray-1.1.0 (for whatever reason).

# Block index

## Store the block index in a block

The block index is currently an optional YAML document that must contain an ascending list of ints (but has no schema to enforce this). Using YAML to store this is highly inefficient and an ASDF block would be more efficient. I can't think of any instance where having the index be human readable is helpful.

## Store relative offsets in the index

I am of 2 minds on this one. The main issue is that most manual edits of the ASDF tree invalidates the block index (if a character is added to the tree all byte offsets in the block index will be off by 1). If we change the block index to use offsets relative to the first block we no longer have this issue. To work through an example let's say we have a file with 3 blocks:
```
TREE bytes 0 - 1000
BLK0 bytes 1001 - 1100
BLK1 bytes 1101 - 1200
BLK2 bytes 1201 - 1300
INDEX
```
The current absolute offset index would contain `[1001, 1101, 1201]`. Using relative offsets we'd have `[0, 100, 200]`.
...

TODO mention %INDEX


# Multiple documents per file

asdf_library
history

large trees

# YAML 1.2

