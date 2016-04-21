The University of Chicago Library Digital Repository Protocol is a protocol meant to facilitate working with digital materials in an archival setting.

# File Level | Conceptual Level

This protocol encompasses two intensely different but necessarily interconnected modes of thinking about digital archival material. These two modes of thinking are referred to as the "File Level" and the "Conceptual Level." The File Level is concerned with manipulating data as byte streams, agnostic of file contents, as representations of data. The Conceptual Level, conversely, is concerned primarily with manipulating data as intellectually meaningfully content, regardless the organization of the properties of the bytes.

It is necessary to keep these two conceptions of the archival data entirely partitioned off from each other whenever possible in order to facilitate ease of both access and use for all parties who participate in the digital repository.

# "Environment"

The term "Environment" is used several times in this document in order to express the idea of an abstract bounded domain which may be affected by a single set of environmental attributes, addressed in its entirety, and provide a space in which to store other protocol components.

# Protocol Objects

## File Level Protocol Objects

At the file level there are two primary components

* Library Digital Repository Items: byte stream representations of the digital contents of the repository with an associated name
* Structures: Organizational units with categories. Each category has an associated one-dimensional array with holds units of all the same type, either LDR Items or Structures. Structures may also contain singular information keys with values.

### Library Digital Repository Item

A Library Digital Repository Item (LDR Item) is a byte stream representation of a digital holding. It should implement the ability to get and set an associated name, as well as the ability to retrieve the byte content of the object and the ability to write byte content into the object.

### Structure

A Structure is an organizational unit. Every structure should specify it's required component categories and provide access to the items held in each categories associated array.

All types of structures are enumerated below

#### Material Suite
A Material Suite is a collection of several LDRItems bound together and organized which represent a single "resource unit." Most often this is an original file and its associated metadata files an alternate copies. Material Suites provide access to their component parts via their category.

**Categories**

|Required Category|Explanation of Contents|
|---|---|
|original|the LDR Item containing the original data|
|presform|any number of LDR Items containing reformatted versions of the original LDR Item|
|technicalmetadata|an LDR Item containing a representation of a technical metadata record|
|premis|an LDR Item containing a representation of a PREMIS record|

**Keys**

|Key|Value|
|---|---|
|identifier|an identifier unique in the domain of the containing segment|

#### Segment

A Segment Structure is a portion of a larger structure. Segment Structures contain an identifier which is composed of an indicative plaintext string and a numerical identifier. These two pieces of information concatenated together (eg: cd1, dvd74) become the Segment Structure identifier. Segment Structures contain a list of material suites and provide access to them.

**Categories**

|Required Category|Explanation of Contents|
|---|---|
|materialsuites|the material suites contained in this segment|

**Keys**

|Key|Value|
|---|---|
|identifier|an identifier unique in the domain of the containing structure|

#### Staging

A Staging Structure is an organization of materials optimized for manipulating those materials prior to their long term storage in the archival portion of a digital repository. A Staging Structure contains and provides access to Segment Structures via their identifiers. It's own identifier is a "Staging ID" which should uniquely identify it in the domain of the Staging Environment.

**Categories**

|Required Category|Explanation of Contents|
|---|---|
|accessionrecords|LDR Items representative of records containing metadata pertaining to a whole accession|
|legalnotes|LDR Items representative of any legal documents pertaining to the accession or its segments|
|adminnotes|LDR Items representative of any administrative materials related to the accession|
|segments|Segment Structures which are part of the Staging Structure|

**Keys**

|Key|Value|
|---|---|
|identifier|an identifier unique in the domain of the staging environment|

#### Archive

An Archive Structure is an organization of materials optimized for long term storage of those materials and taking archival action on those materials inside of of the archival portion of the digital repository. An archival structure contains and provides access to Segment Structures via their identifiers. It's own identifier is an "Archive ID" which should uniquely identify it in the domain of the Archive Environment.

**Categories**

|Required Category|Explanation of Contents|
|---|---|
|accessionrecords|LDR Items representative of records containing metadata pertaining to a whole accession|
|legalnotes|LDR Items representative of any legal documents pertaining to the accession or its segments|
|adminnotes|LDR Items representative of any administrative materials related to the accession|
|segments|Segment Structures which are part of the Staging Structure|

**Keys**

|Key|Value|
|---|---|
|identifier|an identifier unique in the domain of the archive environment|

## Conceptual Level Protocol Objects

### File Pointer

A file pointer is an object meant to be contained in a family. It is necessarily a leaf of any family tree structure. File Pointers contain an identifier that can be resolved by another system to a specific LDR Item.

### Family

A family is the primary organizational and descriptive unit of the conceptual level. It contains an ordered one dimensional array containing "children" which are either families themselves or file pointers. In addition to this array it contains a hierarchical record which contains descriptive metadata pertinent to itself.

# Protocol Workflows

Using the above protocol objects it is possible to model several major components of archival workflows

## Accessioning

1. Digital content is packed into LDR Items
2. LDR Items are added to the original array in Material Suites
3. Material Suites are added to a segment, deriving their identifier from their original data source
4. A segment is added to a Staging Structure, deriving its identifier from the source of the original data
5. Steps 1-4 are repeated for every segment which constitutes a single accession
6. Accession level metadata is created, packed into LDR Items, and added to the associated Staging Structure arrays.

## File Processing
1. For each Material Suite file specific technical metadata, descriptive metadata (PREMIS) and preservation copies are created and added to the associated Material Suite categories

## Archiving
1. The Staging Structure is translated by a process into an Archive Structure

## Processing
1. The organization of the Archive Structure is translated into a family
2. The LDR Item contents of the Archive Structure are translated into File Pointers in the family
3. The family organization is manipulated and the organizational units described.