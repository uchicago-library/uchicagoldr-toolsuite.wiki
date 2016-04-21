The UChicago LDR Tool Suite is composed of several parts and organized according to several axioms in order to effectively provide an effective and extensible and usable implementation of the UChicago LDR Protocol.

# File | Conceptual

In accordance with idea of separating the idea of a "file" from a "digital object" posited in the UChicago LDR Protocol the UChicago LDR Tool Suite represents each component from each of these partitions as separate **entirely non-connected** objects. This respects the differences between these ideas and insulates development from issues that would arise from convoluting the two, even when functionalities are similar.

In brief, the file level views archival holdings as collections of file like objects which can provide byte streams and are representative of a regular file sitting on disk, with a file size, a file hash, potentially an encoding, etc. The conceptual level views archival holdings as various arbitrary organizational units including description which are representative of some larger whole composed of file contents understood in some pre-determined way, whether as files on disk, pages in a book, images in an album, etc.

# File Level

## LDRItems

LDRItems are the base object of the file level. These items expose all digital content as byte streams and assign each of them a "name". Data sources expressed as LDR items needn't be actual files on disk, but instead provide a standardized interface which can be used to consider any data source a "file like object."

## Structures

Structures are the primary organizational object of the file level. Structures are tightly controlled organizational units which apply categories to their components. Structures can contain either other structures (generally, or recursively if specified) and LDRItems when specified.

## SerializationReaders

SerializationReader objects are the tools which read structures which can be written to a free-standing serialization through some specification mapping the UChicago LDR Protocol to a material organization in a location. SerializationReaders are paired with their respective SerializationWriter to allow for bidirectional communication between a storage medium and the tools which operate on abstract organizations.

## SerializationWriters

SerializationWriter objects are the tools which write structures from RAM into locations as free-standing units. SerializationWriters are paired with their respective SerializationReader to allow for bidirectional communication between a storage medium and the tools which operate on abstract structure organizations.

## Packagers

Packager objects are separated into two distinct groups: Internal and External. Packagers generally accept a location which correlates to a serialized structure which is not freestanding (requires the context of a larger organizational unit to be understandable). And create some kind of "dummy structure" populated with the appropriate data which is meant to be operated on and inserted into some parent structure.

### Internal Packagers

Internal packagers are utilized by readers to package the component parts of the structures they are reading. The readers then handle the output of the internal packager in an automated fashion in order to construct their specified free standing structure from a location.

### External Packagers

External packagers are utilized by application code in order to package external locations into structure skeletons which can then be altered and filled-out by more application code. These packagers typically either make assumptions about the location they are pointed to (eg: every file here is an original, there are no metadata files or preservation format conversions) or know some modicum of information about a location (eg: all files are originals except for those ending .md5 which contain the files md5 hashes). External packagers are most often used in minting new structures from external locations.

## Roles

Roles are objects which contain an environment for ingesting one LDRItem, performing an operation on it or involving it, and outputting a new LDRItem. Roles should perform exactly one job, delegating to other roles if necessary to perform more specific operations required in multiple jobs. Role base classes always operate on a single LDRItem and emit a single LDRItem. Role implementation specific subclasses handle the particulars of a given implementation for packing an LDRItem if required.

## Configuration Readers

Configuration Reader objects' primary jobs are to contain a dictionary allowing application code access to pre-configured options. These readers can draw from a variety of sources in order to compile a canonical dictionary of pre-specified options to the application code, which can then decide how to act on that information in relation to its own actions, the output of roles, or the presence of user specified options. 

## Apps

App(lication)s are the primary tools used in the UChicago LDR Tool Suite. Applications expose some higher level functionality to the user in order to facilitate the user taking a step in a workflow. Applications accept complex inputs, interactivity, and display outputs as required by the workflow step and as dictated by their interface. All applications are derived from the master ```App``` class which provides assurances about supporting some low level inter-module interfaces. Applications then inherit from an interface specific App subclass which provides methods for interaction between LDR components and the interface. Applications which want to implement multiple interfaces should utilize multiple inheritance from several of these interface-centric App subclasses.

# Conceptual Level

## File Pointers

File pointers are the base unit of the conceptual level, these pointers refer to a file by identifier and in concert with descriptive metadata or organizational constructions of families funnel file contents into some sort of representation.

## Families

Families are the primary organizational unit of the conceptual level. Families are recursive data structures which contain an ordered list of child elements (either families or file pointers) and a hierarchical metadata record (also potentially recursive). These child elements in concert with the provided metadata allow for arbitrary organization of materials into any number of different conceptual units, and also allow for the same file contents to be arranged in an infinite number of ways.