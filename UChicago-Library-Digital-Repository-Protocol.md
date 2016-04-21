The University of Chicago Library Digital Repository Protocol is a protocol meant to facilitate working with digital materials in an archival setting.

# File Level | Conceptual Level

This protocol encompasses two intensely different but necessarily interconnected modes of thinking about digital archival material. These two modes of thinking are referred to as the "File Level" and the "Conceptual Level." The File Level is concerned with manipulating data as byte streams, agnostic of file contents, as representations of data. The Conceptual Level, conversely, is concerned primarily with manipulating data as intellectually meaningfully content, regardless the organization of the properties of the bytes.

It is necessary to keep these two conceptions of the archival data entirely partitioned off from each other whenever possible in order to facilitate ease of both access and use for all parties who participate in the digital repository.

# Protocol Objects

## File Level

At the file level there are two primary components

* Library Digital Repository Items: byte stream representations of the digital contents of the repository with an associated name
* Structures: Organizational units with categories. Each category has an associated one-dimensional array with holds units of all the same type, either LDR Items or Structures. Structures may also contain singular information keys with values.

### Library Digital Repository Item

A Library Digital Repository Item (LDR Item) is a byte stream representation of a digital holding. It should implement the ability to get and set an associated name, as well as the ability to retrieve the byte content of the object and the ability to write byte content into the object.

### Structure

A Structure is an organizational unit. Every structure should specify it's required component categories and provide access to the items held in each categories associated array.

All types of structures are enumerated below

#### Material Suite
A Material Suite is used to bind all of the materials pertaining to a single original file into a single structural unit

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

#### Staging

#### Archiving
