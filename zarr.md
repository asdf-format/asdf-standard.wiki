# zarr considered as a data format

Some projects are using zarr storage as a data format since it explicitly is centered around chunking support (though I have not found any specific ones on searching!?)

Zarr actually supports a multitude of storage representations, the main two types being:

* Each chunk goes into a separate file, but the organization of files with directories has multiple options.
* Chunks are stored in a database, with a number of database options provided.

We will only focus on the first option for this comparison.

Zarr storage does have support in multiple languages. 

We will start on highlighting the support for how data can be organized as this is probably the biggest difference between zarr and ASDF.

Zarr allows attributes to be provided as a JSON object. S. presumably nesting in the JSON is permitted and thus one may have an arbitrarily deep hierarchy of attributes, though there is no mechanism for automatically turning these into special objects in the supporting language. Essentially you are provided a tree of dictionaries, lists, and basic types. These attributes are associated with an array.

Zarr supports groups, and groups may be nested. Each group may consist of arrays and/or groups. Each group may have attributes associated with it just as arrays do.

Zarr is heavily reliant on the file system for organization. The directory structure and the presence of .zgroup and .zarr files indicate whether the directory represents a group or an array (or both?) 

The following contrasting with ASDF presumes the implementation of ASDF chunking for ASDF v2.0 (which, in fact, for the Python implementation will use zarr underneath, although with its own implementation of a new storage class). ASDF will provide two alternate storage cases. One where all chunks are in ASDF binary blocks, and one where chunks are separate files but with a different naming scheme than zarr uses.