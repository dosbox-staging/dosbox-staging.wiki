# DOS ROM Format

# Requirements

This section lists what's needed from the DOS ROM Format to provide value to the
community. 

_**Shall**_ is used to indicate hard make-or-break requirements. These must be
met and their implementations verified.

If a phrase doesn't use the word _shall_, then it's not a requirement. Shall is
an awkward word, however the goal of this document is to ensure everyone's
working with the same understanding, so it's important we use unambiguous
wording.

If you see a _shall_ requirement that would not deter you from using the DOS ROM
Format, then please speak up so it can be considered as an optional requirement.

_**Should**_ is used to indicate optional requirements that are not
make-or-break. These may be implemented after the hard requirements, or in the
worse case, not at all. If you see a _should_ requirement that, if not
implemented, will prevent you from using the DOS ROM format - then please speak
up so it can be moved to a shall.

Remember that requirements describe _**what's**_ needed or wanted, as opposed to
_**how**_ they will be provided.

## It Shall be Self-Contained

Zero or more files and/or subdirectories may be packaged into the ROM and the
result will be a single file, and only a single file, capable of meeting the
requirements listed here.

## It Shall be Immutable

All content in the ROM will not modifiable when mounted.

## It Shall be User Friendly

Adoption of the ROM format will hinge on minimizing the extra effort it takes to
create a ROM and iteratively work on a game packaged in an ROM. Therefore, it
needs to be as simple as possible to both pack and unpack a ROM.

If an emphasis is to be made on packing or unpacking, then it should go toward
packing - because the integrator is likely to maintain a master tree of game
directories from which ROMs are generated.

## It Shall be Compressible

If deemed compressible, ROM content will be compressed using best-in-class,
widely used, and well supported compression codec(s).

The resulting ROM size need to be competitive against current compression
formats (Circa 2020 examples include ZIP, RAR, 7zip, and tar.xz/gz)  that users
deem the ROM format an acceptable choice for storing DOS games.

Context: compression codecs (deflate, gzip, LZMA, ZStandard, ..) are
mathematical algorithms that compressed some input data into output data.
Container formats, which aren't discussed in this requirement, describe how the
output data is stored and organized in a file (ZIP, RAR, tar, ...).

## It Shall be No Slower Than Baseline

When a ROM is in use, reading content from it will be just as fast versus if the
ROM format was not used.

Note that if performance tests are conducted, fair cache states must be ensured.
That is, both the ROM and external directory should be in cold-cache prior to
testing.

## It Shall be Lossless and Reversible

The files, directory structure, and their date/time stamps placed into the ROM
format will be restorable exactly as such, in bit-identical form. 

## It Shall Detect Corruption 

Data checksum record(s) will be generated at the time of ROM creation, and will
allow the integrity of the content to be verified.

Integrity records should (typically) make up no more than 1% of the total ROM
size.

Well maintained, open-standard, and 3rd party tested technology should be used
as the basis of the integrity records. In addition, the solution should provide
best-in-class false positive rates (to minimize collision-odds) and throughput
(to maximize performance).

## It Shall be Future-Proof

The format will allow extraction by one or more ubiquitous off-the-shelf tools,
in the event the main project becomes defunct or unmaintained.  This will permit
archival restoration and avoid the ROMs being "locked up" due to employing a
bespoke format.

## It Shall be Versioned

The version will identify the ROM format being used. 

The ROM will provide a way (or be capable of) being asked for its version.

All future ROM formats will provide the version content in the same place and
form, such that older software implementations will be able to query newer
versions of the ROM format (and not read garbage or an absent file).

All versions used in the ROM format must be sortable as strings without
requiring numeric inference. For example (this is merely an illustrative
example; the design will specify the actual format):

- 2020.01.01
- 2020.07.20
- 2020.11.02

## It Should Define a Default Executable Entry Point

The format shall define a default executable filename (likely a .bat file), that
if it exists, will be launched automatically on startup (see requirement below).

The ROM should provide a way (or be capable of) being asked if a default entry
point exists. 

## It Should Define an Alternate (non-Default) Executable Entry Point

The format shall define an alternate executable filename (likely a .bat file),
that if it exists, will be launched instead of the default startup, when
requested.

The ROM should provide a way (or be capable of) being asked if an alternate
entry point exists. 

## It Should Accept an Integration Version and Date 

The integrator should be able to apply a version (in the format described above)
and current or specified date-stamp.

The purpose of this is to version the _integration_ task, to allow the same
content to to undergo additions and fixes over-time, and for those ROMs to be
easily differentiated and compared (and deprecated versions easily pruned).

## It Should Define a Drive-Mount Layout

(describe or add sub-requirements)

## It Should Define an Extensible Metadata File and Format 

(describe or add sub-requirements)

## It Should Define a Layout for Metadata Files

(describe or add sub-requirements)

## It Should Allow Addition of a Digital Signature

(describe or add sub-requirements)

## It Should Allow Authentication of the Digital Signature

(describe or add sub-requirements)
