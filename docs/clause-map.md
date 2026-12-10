# Clause-to-phase map

WOFF File Format 1.0, W3C Recommendation 13 December 2012, and WOFF File Format 2.0, W3C Candidate Recommendation 15 March 2016.

The catalog member `http://dev.w3.org/webfonts/WOFF/spec/` now redirects to the W3C woff repository. The pinned WOFF 1.0 file is that repository's `woff1/spec/Overview.html`, which is the 13 December 2012 Recommendation. The pinned WOFF 2.0 file is `https://www.w3.org/TR/2016/CR-WOFF2-20160315/`. It is the Candidate Recommendation of 15 March 2016, not the 2018 Recommendation. WOFF 2.0 cites the 13 December 2012 edition, which is the WOFF 1.0 edition modeled here, so that citation is this ontology.

No corrigendum or erratum is in force for either pinned edition. There is one ontology. The two containers are disjoint subkinds. They share the metadata element schema and the private-data block.

Pinned copies:

- `references/REC-WOFF-20121213.html`
- `references/CR-WOFF2-20160315.html`

## Reference rows

Written before any class in `ontology/language.ttl`. The same rows are in the spine comment.

| Construct | Row | Decision |
|---|---|---|
| gUFO | Import | Every core module imports `http://purl.org/nemo/gufo#` |
| markup | Import | The spine imports `https://hiltonroscoe.com/ns/gufo/markup#`. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| Grove, XDM, functions, serialization | T1, no match | Not incorporated. Not imported. No classes in those namespaces |
| RFC 2119, March 1997 | T2 | Citation. Modeled edition is BCP 14 (RFC 2119 as clarified by RFC 8174). The spine does not import `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels` |
| BCP 47, undated in the WOFF 1.0 reference list | T2 | Citation, and `markup:alignsWith` from the metadata language tag to `https://hiltonroscoe.com/ns/gufo/bcp47#LanguageTag`. Modeled edition is RFC 5646 (September 2009) and RFC 4647 (September 2006). Not a subclass. Not an import |
| Well-formed XML, edition not dated | T2 | Citation, and `markup:alignsWith` from the metadata document and its elements to `https://hiltonroscoe.com/ns/gufo/xml#Document` and `https://hiltonroscoe.com/ns/gufo/xml#Element`. Modeled edition is XML 1.0 Fifth Edition, 26 November 2008. Not a subclass. Not an import |
| ISO/IEC 14496-22:2009 and ISO/IEC 14496-22:2015 | T4 | Citation. No font-table classes |
| RFC 1950, May 1996 | T4 | Citation. No zlib classes |
| draft-alakuijala-brotli-08, December 2015 | T4 | Citation. No Brotli classes |
| draft-ietf-justfont-toplevel-01, February 2016 | T4 | Citation. The media-type individuals name the types. They do not restate the registry |
| CSS Fonts Module Level 3, 4 October 2011 | T4 | On the informative list, and required from the general requirements. Citation. Not an import of `https://hiltonroscoe.com/ns/gufo/css#` |

`gufo-deflate` has no axioms and is not imported. WOFF 2.0 is not a subclass of WOFF 1.0.

A WOFF 2.0 decoder must not reject a non-zero reserved field, and must not reject a decompressed size that differs from `totalSfntSize`. Those fields are not validity conditions of `woff:Woff2File`.

## Phases

| Phase | Module | What it holds |
|---|---|---|
| P1 | `ontology/language.ttl` | The two languages, the two files, headers, directories, compression layouts, data values, metadata elements, and the private-data block |
| P1 | `ontology/alignment.ttl` | `markup:alignsWith` only |
| P1 | `ontology/references.ttl` | Citation individuals. The gate does not load this file |
| P1 | `ontology/table-order.shacl.ttl` | Collection table order |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Shared HTML ids are one leaf. A childless heading is a leaf. The opening of Introduction, FileStructure, DataTypes, font_directory, table_format, and glyf_table_format is a leaf because that opening states the construct. `title` and `References` are parents and are not leaves.

Glyph reconstruction and the zlib and Brotli streams are `recorded`. The rebuilt table and the inflated bytes are cited editions, and no ontology of those editions is imported. Table order is `shacl-encoded`.

Competency questions are in `cq/foundational-cq.ttl`. A negative is an inconsistency probe or an asserted `owl:disjointWith`.

Structural rejection is the Event-B development `eventb/woff-reject/`. Camille text only. The registry is `eventb/woff-reject-coverage.ttl`. It imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and is not a reasoned module.
