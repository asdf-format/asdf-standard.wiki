# Why not use HDF5?

Though HDF5 was likely the best choice out of the existing data formats, there were some key drawbacks that are important to the use-cases of ASDF.  A full discussion on the subject is contained in the [ASDF paper](http://www.sciencedirect.com/science/article/pii/S2213133715000645), but a short summary follows.

1. HDF5 is an entirely binary format, where FITS and ASDF support human readability and edit-ability with very primitive tools.

2. HDF5 is not self-documenting.  Because of the largely human-readable format, ASDF can be reasonably inferred even without the specification document.  This plays an important role in the data format's applicability as an interchange and archive format.

3. HDF5 did not contain a flexible enough data model to represent all the needed structures, particularly generalized World Coordinate Systems (WCS).