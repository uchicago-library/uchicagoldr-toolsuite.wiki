# Introduction

The PREMIS Creator is a utility for automating the creation of original PREMIS object records for use in documenting archival objects and their lifecycles' in the Library Digital Repository. The PREMIS Creator primarily utilizes [pypremis](https://github.com/uchicago-library/uchicagoldr-premiswork) to construct records, and various python utilities for gathering information on files relevant to archival workflows. The PREMIS Creator is meant to be run on digital accessions while they are being staged for ingest into the Library Digital Repository in order to establish a baseline for original digital contents which will be acted on in staging.

The PREMIS Creator **does not** on its own produce PREMIS records appropriate for ingest into the Library Digital Repository, but rather provides a jumping off point for the rest of the utilities applied to digital accessions to begin with.

#Usage

The PREMIS Creator utility is meant to be used on a Library Digital Repository [staging structure](https://github.com/uchicago-library/uchicagoldr-primary/wiki/Staging-Structure-Specifications). In reads files from the data directory and creates the relevant PREMIS record stubs in the PREMIS directory of each admin prefix directory mirroring the originating data arrangement.

To use the utility invoking its default options one need only invoke it and provide it with the filepath to a properly formatted staging structure.

```premis_creator.py [path to staging structure]```

#Command Line Flags

The premis_creator.py script's behavior can be customized with several command line flags:

Flag | Argument | Effect
---|---|---
```-r``` | An absolute filepath to a directory in the staging path | Specifies an alternate root directory for the Staging directory. The default is the containing directory of the leaf of the filepath.
```--overwrite```| None | Causes the utility to overwrite any existing PREMIS records in the staging structure. The default is **not** to overwrite existing PREMIS records.
```--batch-size```| A number | Specifies the maximum number of PREMIS records to hold in RAM in a single go. When this number is reached the records are written to disk in the staging structure. The default is to construct all records in RAM before writing them to disk.
```--premis```| None | Instructs the utility to create PREMIS records for files ending in .premis.xml in the data directory. The default is to skip these files when creating PREMIS records.
```--fits``` | None | Instructs the utility to create PREMIS records for files ending in .fits.xml in the data directory. The default is to skip these files when creating PREMIS records
```-h```/```--help```| None | Display help documentation on the command line