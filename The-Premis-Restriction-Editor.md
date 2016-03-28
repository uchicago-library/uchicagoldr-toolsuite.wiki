# Introduction

The PREMIS Restriction Editor is a utility meant for adding (and potentially in the future manipulating) restriction element to Library Digital Repository PREMIS records. It is primarily meant to operate on LDR Staging Structures - but can be used on PREMIS records in other locations.

# Usage

The PREMIS Restriction Editor operates on files **in place** by loading them into RAM, editing them, and rewriting them to the same location. Please keep this in mind when utilizing the restriction editor to operate on PREMIS records and make backups accordingly if necessary.

To invoke the PREMIS Restriction Editor with its default parameters:

```premis_restriction_setter.py [path to directory or PREMIS file] [Restriction Code]```

# Command Line Flags
Flag | Argument | Effect
--- | --- | ---
```--reason```| [textual restriction reasoning] | Adds a restrictionReason element to the created restriction PREMIS entry
```--donor-stipulation```| [textual donor stipulated restriction text] | Adds a donorStipulation element to the created restriction PREMIS entry
```-h```/```--help```| None | Print a help message to the command line