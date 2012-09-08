Welcome to the XAS-Data-Interchange (XDI) wiki!

XDI is a proposed specification for describing a file containing a single scan of X-ray Absorption Spectroscopy (XAS) data.  The specification is implemented as an augmented Backus-Naur Form (BNF) grammar.  Any BNF-aware application can, therefore, use the grammar to parse and interpret an XDI-compliant data file.

The intention of XDI is to specify a mechanism for encoding metadata and data for a single-scan into a plain-text file.  The metadata encoding allows an application (i.e. a data processing program, a web application, a data acquisition program, etc.) to extract useful information about a file, for instance the provenance (synchrotron and beamline) of the data or hints about how to combine data columns into useful spectra.  The XDI specification also provides a mechanism for applications to encode additional metadata into a file.

[The Xasformat mailing list](http://millenia.cars.aps.anl.gov/mailman/listinfo/xasformat) -- join in the conversation!

## The XDI Specification

 * [[XDISpec]]: This is the text of the XAS Data Interchange specification
 * [[Dictionary-of-metadata]]: The dictionary of metadata for use with XDI
 * RFCs and other specifications referenced in the specification:
    - [RFC 2119.3, _Key words for use in RFCs to Indicate Requirement Levels_](http://www.ietf.org/html/rfc2119)
    - [RFC 52344, _BNF for Syntax SpeciﬁcationsAugmented_](http://tools.ietf.org/html/rfc5234)
    - [RFC 3629, _UTF-8, a transformation format of ISO 10646_](http://tools.ietf.org/html/rfc3629)
    - [RFC 822, _Standard for ARPA Internet Text Messages_](http://tools.ietf.org/html/rfc822)
    - [An explanation of the most relevant parts of ISO 8601, the time specification standard](http://www.iso.org/iso/support/faqs/faqs_widely_used_standards/widely_used_standards_other/date_and_time_format.htm)
 * [The XDI grammer, in a single file](https://github.com/XraySpectroscopy/XAS-Data-Interchange/blob/master/grammar)

## Language implementations

Along with the formal BNF grammar, a complete specification document (written in LaTeX) is available.  To make the specification widely useful and to encourage its adoption, ipmlemetations of the specification in many programming languages are provided, including:

* [[Perl]]: A complete implementation handling import and export.  Implemented using [Moose](http://www.iinteractive.com/moose) and [Parse::RecDescent](http://search.cpan.org/~dconway/Parse-RecDescent/)
* Python:
* Java:
* C:
* C++:
* Fortran:
* LabView:
* IDL:

