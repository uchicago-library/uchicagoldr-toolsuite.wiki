# Data Specifications

The UChicago Library Digital Repository data specifications are meant to model archival material effectively for operation on in RAM via compliant utilities, serialization to a variety of formats and destinations via compliant writers, and repopulation of memory structures via compliant readers.

## Staging Environment

The Staging Environment is the domain in which Staging Structures reside. It should be addressable through some implementation specific location identifier.

## Archive Environment

The Archive Environment is the domain in which the Archive Structures reside. It should be addressable through some implementation specific location identifier.

## Structure

A structure is the organizational cornerstone of the the UChicago Library Digital Repository file level specifications. A structure is defined as a unit which contains named parts which are ordered lists or either other structures or LDRItems. Structures specify the parts of themselves that must be present in order for them to be considered "valid".

## LDR Item

An LDR Item is an object representing an implementation agnostic digital content location. This location may or may not contain data. An LDRItem provides byte-level access to a digital space for reading and writing, as well as the ability to determine whether or not it's location exists or not. It is necessarily composed of an indication of a location, as well as an "LDR name" which should identify it uniquely in the domain of its containing structure.

## Staging Structure

A Staging Structure is an organization of materials optimized for manipulating those materials prior to their long term storage in the archival portion of a digital repository. A Staging Structure contains and provides access to Segment Structures via their identifiers. It's own identifier is a "Staging ID" which should uniquely identify it in the domain of the Staging Environment.

## Archive Structure

An Archive Structure is an organization of materials optimized for long term storage of those materials and taking archival action on those materials inside of of the archival portion of the digital repository. An archival structure contains and provides access to Segment Structures via their identifiers. It's own identifier is an "Archive ID" which should uniquely identify it in the domain of the Archive Environment.

## Segment Structure

A Segment Structure is a portion of a larger structure. Segment Structures contain an identifier which is composed of an indicative plaintext string and a numerical identifier. These two pieces of information concatenated together (eg: cd1, dvd74) become the Segment Structure identifier. Segment Structures contain a list of material suites and provide access to them.

## Material Suite Structure

A Material Suite is a collection of several LDRItems bound together and organized which represent a single "resource unit." Most often this is an original file and its associated metadata files an alternate copies. Material Suites provide access to their component parts sequentially via their category. 

# Implementation Specifications

The provided implementation specifications are meant to provide options for serializing the data held in UChicago Library Digital Repository data specifications into different formats for storage/transfer/viewing with the most appropriate tools and technologies.

## Staging Directory

A Staging Directory is a common serialization of the staging environment which facilitates easy browsing of the staged materials via a standard file system browser. It also allows for easy re-ingestion into the abstract Staging Structure data format. This is the Staging Directory implementation used by the UChicago Library Digital Repository Tool Suite.

The layout of each Staging Directory is as follows:

> Italicized portions represent variable values explained in relation to the Staging Structure in the explanation section.

> Entries with an appended "/" represent directories.

> "..." is used to imply repeating entries

> "[...]" is used to imply omitted repeated information

### Directory Layout

* _Staging Root_/
    * _Staging ID_/
        * admin/
            * notes/
                * <i>administrative note.txt</i>
                * <i>note_about_particular_issue_in_segment.pdf</i>
            * legal/
                * <i>legal_agreement.txt</i>
                * <i>scanned_doc.pdf</i>
            * accession_records/
                * <i>accession_record.json</i>
            * _prefix1_/
                * PREMIS/
                    * <i>examplefile.txt</i>.premis.xml
                    * <i>thistoo.jpg</i>.premis.xml
                    * <i>thistoo.jpg.presform.tif</i>.premis.xml
                    * <i>originating_dir</i>/
                        * <i>file_in_dir.docx</i>.premis.xml
                        * <i>file_in_dir.docx.presform.txt</i>.premis.xml
                        * <i>file_in_dir.docx.presform.pdf</i>.premis.xml
                * TECHMD/
                    * <i>examplefile.txt</i>.fits.xml
                    * <i>thistoo.jpg</i>.fits.xml
                    * <i>thistoo.jpg.presform.tif</i>.fits.xml
                    * <i>originating_dir</i>/
                        * <i>file_in_dir.docx</i>.fits.xml
                        * <i>file_in_dir.docx.presform.txt</i>.fits.xml
                        * <i>file_in_dir.docx.presform.pdf</i>.fits.xml
                * manifest.txt
            * _prefix2_/
                * [...]
            * ...
        * data/
            * _prefix1_/
                    * <i>examplefile.txt</i>
                    * <i>thistoo.jpg</i>
                    * <i>thistoo.jpg.presform.tif</i>
                    * <i>originating_dir</i>/
                        * <i>file_in_dir.docx</i>
                        * <i>file_in_dir.docx.presform.txt</i>
                        * <i>file_in_dir.docx.presform.pdf</i>
            * _prefix2_/
                * [...]
            * ...

### Explanations

* <b>Staging Root</b>: The identifier of the Staging Environment
* <b>Staging id</b>: The identifier of the Staging Structure
* <b>data</b>: A containing folder for data items. Contains a folder for each Segment Structure
* <b>admin</b>: A containing folder for support administrative data about the accession. Contains several accession level directories for elements of the Staging Structure and "prefix directories" for each Segment Structure.
* <b>prefix#</b>: The identifier of the Segment Structure
* <b>accession_records</b>: A directory which contains all the LDR Items in the Staging Structures accession_records array. Serialized to files on disk according to their ldr_name
* <b>legal</b>: A directory which contains all of the LDR Items in the Staging Structures legal array. Serialized to files on disk according to their ldr_name.
* <b>notes</b>: A directory which contains all of the LDR Items in the Staging Structures notes array. Serialized to files on disk according to their ldr_name.
* <b>admin prefix dir contents</b>
    * <b>PREMIS</b>: A directory which contains all the LDR Items in the Staging Structures premis array. Serialized to files on disk according to their ldr_name. These files are representative of PREMIS objects for all of the originating files as well as all of the preservation copies created which track their associated rights, agents, and events.
    * <b>TECHMD</b>: A directory which contains all the LDR Items in the Staging Structures technical metadata array. Serialized to files on disk according to their ldr_name. These files are the output of technical metadata tools (at the moment FITS) run over the file contents.
    * <b>manifest.txt</b>: The transfer manifest for the contents of each prefix directory, formatted appropriately for the type of transfer which took place.
* <b>data prefix dir contents</b>
    * <b><i>originating data</i></b>: The originating file and folder structure of the source. Or a flat file listing in the absence of an originating directory structure.
    * <b><i>originating data</i>.presform.*</b>: Preservation stable file conversations for the originating files when a converter exists



## Archive Directory

[Archive Directory Specification coming soon]