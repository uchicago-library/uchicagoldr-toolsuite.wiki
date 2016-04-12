# Accessioning Workflow

## Introduction

Accessioning materials into the digital repository is the process whereby digital materials from any uncontrolled extra-repository source are transferred into the holdings of the digital repository. During this process the materials are minimally described for ingest, stabilized, and their fixity is established for assuring their contents during storage and transfers. The UChicago Library Digital Repository accessioning process involves several distinct steps which facilitate this process, which can be roughly separated into two categories: Staging and Archiving.

## Steps

### Staging

1. Create the staging directory, and move the files *or* continue moving new sources into a previously created staging directory

    ```basic syntax for command line stager goes here```

    * [More information on the Stager](https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-Stager-Utility)

2. Prune the staged files once all sources have been initially staged

    ```basic syntax for command line pruner goes here```

    * [More information on the Pruner](https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-Pruning-Utility)

3. Create the initial PREMIS records for the staged files

    ```premis_creator.py [path to staging directory]```

    * [More information on the Premis Creator](https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-Premis-Creator)

4. Generate preservation stable file formats for the staged materials (if required)

    ```basic syntax for command line file-converter goes here```

    * [More information on the File Converter](https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-File-Converter)

5. Generate technical metadata for the staged materials

    ```basic syntax for technical metadata creator goes here```

    * [More information on the Technical Metadata Creator](https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-Technical-Metadata-Creator)

6. Apply a restriction code to the staged materials

    ```premis_restriction_setter.py [path to staging structure] [restriction code]```

    * [More information on the PREMIS Restriction Editor] (https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-Premis-Restriction-Editor)

7. Create an accession record from the originating acquisition record

    ```basic syntax/steps for creating an accession record form a acq record goes here```

    * [More information on the accession record creation process](https://github.com/uchicago-library/uchicagoldr-primary/wiki/The-Accession-Record-Creator)
    * [The Accession Record Specification](https://github.com/uchicago-library/uchicagoldr-primary/wiki/Accession-Record-Specification)

8. Mark the record for ingest into the long term storage disk space

    ```syntax for editing acc record to ready for ingest here```
    * [The Accession Record Specification](https://github.com/uchicago-library/uchicagoldr-primary/wiki/Accession-Record-Specification)

### Archiving

1.
