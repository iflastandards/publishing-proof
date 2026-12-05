# Personal Name Subfields

The descriptions of subfields $a to $8 for the personal name fields. A field page names this file in its front matter (`subfield_text_from`), and the build puts these descriptions into the page. The text is that of field 700 in the 2025 edition.

### $a Entry Element

The portion of the name used as the entry element in the heading; that part of the name by which the name is entered in ordered lists. Mandatory when the field is present. Not repeatable.

### $b Part of Name Other than Entry Element

The remainder of the name, used when the entry element is a surname or family name (EX 1-11, 14). It contains forenames and other given names. The form of name indicator should be set to 1 when this subfield is used. Printing expansions of initials should be entered in $g. Not repeatable.

### $c Additions to Names Other than Dates

Any additions to names (other than dates) which do not form an integral part of the name itself including titles, epithets or indications of office (EX 6, 7, 8, 12, 15, 16). Repeatable for second or subsequent occurrences of such additions (EX 8, 16).

### $d Roman Numerals

Roman numerals associated with names of certain popes, royalty and ecclesiastics (EX 12). If an epithet (or a further forename) is associated with the numeration, this too should be included (EX 17). The form of name indicator should be set to 0 when this subfield is used. Not repeatable.

### $f Dates

The dates attached to personal names together with abbreviations or other indications of the nature of the dates. Any indications of the type of date (e.g., flourished, born, died) should be entered in the subfield in full or abbreviated form (EX 15). All the dates for the person named in the field should be entered in $f. Not repeatable.

### $g Expansion of Initials of Forename

The full form of forenames when initials are recorded in subfield $b as the preferred form and when both initials and the full form are required (EX 2). Not repeatable.

### $k Attribution Qualifier

Attribution information for names when the responsibility is unknown, uncertain, fictitious, or pseudonymous. Qualifiers should be used that follow the name of a known artist for the work. Repeatable.

### $o International Standard Identifier for the Name

The ISNI or another international identifier assigned to the name recorded in the field.

The first four-character positions contain an alphabetic code specifying the nature of the identifier; in the case of an ISNI, this code corresponds to the letters preceding the number. Repeatable.

### $p Affiliation/Address

This subfield contains the institutional affiliation of the individual at the time the work was prepared (EX 18). Not repeatable.

### $2 Source

An identification in coded form for the relator code schema from which the code in $4 is derived, when the code is not from UNIMARC Relator Codes. Not repeatable.

### $3 Authority Record Identifier or Standard Number

The identifier for the authority record for the access point. This subfield is for use with UNIMARC/Authorities format. (EX 3). Not repeatable.

### $4 Relator Code

A code used to designate the relationship between the person named in the field and the bibliographic resource to which the record refers.

Relator codes can be either numerical or alphabetical. The list of numerical codes is to be found in Appendix B. If greater precision is required for performers, a list of alphabetical codes is found at the end of field [146](146.md). An agency requiring greater precision should use the numeric code followed by the more specific alphabetic code in a repeated subfield. If other systems are used $4 can be used to carry other codes, followed by $2. Repeatable.

### $8 Materials Specified

Part of the described materials to which the field applies. Repeatable.
