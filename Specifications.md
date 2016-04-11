# Data Specifications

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

## Segment Structure

## Material Suite Structure

# Implementation Specifications

## Staging Directory

## Archive Directory