# gUFO-WOFF File Format 1.0 and 2.0

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/woff#`. Turtle prefix `woff`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Editions

Two editions, one ontology.

- **WOFF File Format 1.0**, W3C Recommendation 13 December 2012. Pinned as `references/REC-WOFF-20121213.html`. The catalog URL `http://dev.w3.org/webfonts/WOFF/spec/` now redirects to the W3C woff repository. The pinned file is that repository's `woff1/spec/Overview.html`, which is the 13 December 2012 Recommendation.
- **WOFF File Format 2.0**, W3C Candidate Recommendation 15 March 2016. Pinned as `references/CR-WOFF2-20160315.html`, from `https://www.w3.org/TR/2016/CR-WOFF2-20160315/`. This is the Candidate Recommendation, not the 2018 Recommendation. The publication is a host specification. It is not typed as a `markup:Recommendation`.

WOFF 2.0 cites the 13 December 2012 edition. That is the WOFF 1.0 edition modeled here, so the citation is this ontology. The two containers are disjoint. They share the metadata schema and the private-data block. WOFF 1.0 stores each table on its own, with zlib or uncompressed. WOFF 2.0 stores every table in one Brotli stream.

The incorporated documents, and why each is a citation rather than an import, are in `docs/clause-map.md`.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `woff:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

```
references/                    pinned editions
ontology/foundational.ttl      spine. Imports gUFO and markup
ontology/language.ttl          container, metadata, and data-value classes
ontology/language-abox.ttl     one file of each version, and one metadata document
ontology/alignment.ttl         markup:alignsWith only
ontology/references.ttl        citation records. Not loaded by the gate
ontology/table-order.shacl.ttl collection table order
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency questions the gate executes
docs/clause-map.md             editions, reference rows, and leaves
eventb/woff-reject/            Camille text for structural rejection
eventb/woff-reject-coverage.ttl
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Upstreams in `ci/upstream.lock` are `main`. Callers of `gufo-ci` use `@main`.
