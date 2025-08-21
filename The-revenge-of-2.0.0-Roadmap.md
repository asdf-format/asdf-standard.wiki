I'm proposing that we make some changes to the file format to address a few issues that have been encountered over the past few years of ASDF use. Some of these changes are "breaking" and will require a major version bump.

# Changes for both the current and later versions

## Remove link between format and schemas

The current standard contains the following [statement](https://www.asdf-format.org/projects/asdf-standard/en/1.1.1/versioning.html#relationship-of-version-numbers):

> The major number in the standard version is incremented whenever the major number in the file format version is incremented.

I propose we remove this link between the file format version and schema versions from the **current standard**. I see no reason why a format 2.0 would require an update to every standard schema.

Link between format and schemas removed in https://github.com/asdf-format/asdf-standard/pull/473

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

New terminology introduced in https://github.com/asdf-format/asdf-standard/pull/473

# Decouple schemas and format

The current specification [contains](https://www.asdf-format.org/projects/asdf-standard/en/1.1.1/versioning.html#handling-version-mismatches):

> Writing out a file that mixes versions of schema from different versions of the ASDF standard is not recommended, though such a file should be accepted by readers given the rules above.

The python asdf library may not follow this (see https://github.com/asdf-format/asdf/issues/1916) but my proposal here is to remove this recommendation and instead treat the core schemas the same as schemas from other extensions. The wording might change to:

> It is recommended that extension maintainers and implementation developers avoid writing files that mix tags from different versions of the same extension in a single file. However all implementations must support loading files with tags from different versions of the same extension and deserialize the tagged contents when deserialization is requested.

The above text is an attempt at formalizing the way the current asdf library handles tags from different versions of a given extension. Perhaps asdf could warn on write if multiple versions are used but that could be left up to the implementation or defined in the specification if we want to be more prescriptive about warnings.

The end result of this change would be that files could contain for example ndarray-1.0.0 and ndarray-1.1.0 (for whatever reason). This would also remove the need for the `ASDF_STANDARD` comment that is currently not described by the specification (see https://github.com/asdf-format/asdf-standard/issues/254).

# Block index

## Store the block index in a block

The block index is currently an optional YAML document that must contain an ascending list of ints (but has no schema to enforce this). Using YAML to store this is highly inefficient and an ASDF block would be more efficient. I can't think of any instance where having the index be human readable is helpful.

We could designate a block as an index by setting a [flag](https://www.asdf-format.org/projects/asdf-standard/en/1.1.1/file_layout.html#flags) although I think we should consider adding a few magic bytes to the end of the file. If we write out `%INDEX` after the ASDF block containing the index (the last block in the file) implementations could seek to the end of the file, read the last 6 bytes, and if this matches the INDEX_MAGIC continue to seek backwards until the last BLOCK_MAGIC is found then parse that block as an index. Handling of a missing block index is discussed below.

## Treat offsets as relative on failure

The current specification has [several recommendations] about handling the block index:

> - Always ensure that the first offset entry matches the location of the first block in the file. This will catch the common use case where the YAML tree was edited by hand without updating the index. If they do not match, do not use the entire block index.
> - Ensure that the last entry in the index refers to a block magic token, and that the end of the allocated space in the last block is immediately followed by the block index. If they do not match, do not use the entire block index.
> - When using an offset in the block index, always ensure that the block magic token exists at that offset before reading data.

Ignoring the entire block index when the first block offset is incorrect throws away useful information. For a file where the tree was modified (and changed size) all offsets in the index will be incorrect. However the relative offsets will be correct.

I propose that we reword this to say something like:

> As the ASDF tree is human-readable and human-editable. Edits to the ASDF tree that change it's size will cause the absolute byte offsets in the block index to be invalid. Implementations must handle this gracefully, providing access to the block data even if the index is invalid. It is recommended that implementations adopt the following process. The first time a block is requested from an ASDF file search the file for a block index. If no block index is found, search for the requested block by finding the first BLOCK_MAGIC in the file, reading the block header, then seeking ahead as needed to read the requested block. If a block index is found load it and seek to the absolute offset for the requested block. If BLOCK_MAGIC is not found at that offset search the file for the first BLOCK_MAGIC then regenerate the index assuming relative offsets between blocks as determined from the absolute index offset by the found position of the first BLOCK_MAGIC. Then seek to the newly generated offset and if BLOCK_MAGIC is still not found regenerate the block index as if none existed.

The second recommendation currently listed in the specification:
> - Ensure that the last entry in the index refers to a block magic token, and that the end of the allocated space in the last block is immediately followed by the block index. If they do not match, do not use the entire block index.

I am unsure what use case this is attempting to address. If a file is modified in a way that the blocks don't match (let's say there is some bug that always writes out an invalid block index) it seems more efficient to only throw out the index if the second offset (assuming the above rewording) is also not found.

# Multiple documents per file

## Forest for the trees

YAML parsing is expensive. ASDF file currently store all the following in a single yaml document:
- user metadata
- library metadata
- file history

Let's say a user has 1000 arrays they want to save in a file each with additional metadata and some "top-level" metadata that applies to the collection of arrays. As every ASDF document currently has 1 tree they could use a "meta" key for the top-level meta and "arrays" key with a list of arrays for the 1000 arrays. However let's say the user opens this file and wants to access only a single array. The ASDF implementation would need to parse the YAML for all 1000 arrays and associated metadata to access that one array.

An alternative structure would be to allow ASDF files to have multiple YAML documents. The specification is [worded in a way](https://www.asdf-format.org/projects/asdf-standard/en/1.1.1/file_layout.html#tree) that makes me think this is not supported:
> The tree must contain exactly one YAML document, starting with --- (YAML document start marker) and ending with ... (YAML document end marker), each on their own line. Between these two markers is the YAML content.

For the above example the user could chose to have:
- document 1: top-level metadata and information about the number of additional documents
- document 2: first array and metadata
- document ...

Reading 1 array would involve:
- (optionally) parsing document 1 to get the top level metadata
- parsing the document corresponding to the array

I mention the optional parsing of document 1 because that could contain references (using a new tag) to the other documents (although at a cost of additional parsing to read document 1).

## Put library and history into a separate document

Putting `asdf_library` and `history` in the same tree as the user data creates a few issues.

- `history` and `asdf_library` are reserved keys that users have no control over
- the top level mapping is tagged with `asdf-1.*` which has it's own schema that is not user controllable

Putting this library added metadata in a separate document would fix both issues. To elaborate on the second point (the top-level schema), removing the need for the `asdf-1.*` tag would allow a user specified top level tag and allow the top level container to be an array instead of a mapping. The top level tag could aid in file identification (for example roman or other application-specific files could be identified by checking the tag prefix of the top level tag).

# YAML 1.2

I think we should take this opportunity to update the YAML version to 1.2. As any implementation will need to continue to read old files (both ASDF and schema files) we'll need to support reading both 1.1 and 1.2.

See https://github.com/asdf-format/asdf-standard/issues/262

# Add checksum to block header

See https://github.com/asdf-format/asdf-standard/issues/460

# Drop Integer

See https://github.com/asdf-format/asdf-standard/issues/453

# Drop JSON pointer

See https://github.com/asdf-format/asdf-standard/issues/261 for some context. For within document references anchors and aliases can be used (and can be automatically resolved by YAML parsers). External references could be handled by an extension.

# Drop ExternalArrayReference

This could be implemented as an extension.

# Change complex to be 2 numbers instead of a string

See https://github.com/asdf-format/asdf-standard/issues/263

# Merge structured array and table schemas

Issue TBD

# Relationship with existing roadmap

I started this page before discovering [2.0.0-roadmap](2.0.0-roadmap). That document contains some items that have already been addressed, some that overlap with what are discussed below and some that are not part of this roadmap. I updated the other document with comments about what was already addressed. The following items from that other roadmap are not included here:

- Upgrade to JSON Schema draft-07: https://github.com/asdf-format/asdf-standard/issues/243
- Replace "extensions" part of the metadata: https://github.com/asdf-format/asdf-standard/issues/247
- Additional metadata about compression: https://github.com/asdf-format/asdf-standard/issues/248
- Schema for a "number or quantity": https://github.com/asdf-format/asdf-standard/issues/255
- Drop style-related items from metaschema: https://github.com/asdf-format/asdf-standard/issues/256

These are all worth additional discussion.