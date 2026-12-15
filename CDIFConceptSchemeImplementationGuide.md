---

title: CDIF Concept Scheme Profile Classes and Properties
date: 2026-09-26
---

# Purpose and scope

The **CDIF Concept Scheme profile** (`cdifConceptScheme`) describes a **SKOS concept scheme** — a controlled vocabulary of concepts used in CDIF metadata. A typical concept scheme is a community glossary or thesaurus that supplies shared definitions and terms: the concepts used to name variables, classify resources, or qualify measurements in other CDIF profiles.

**Related profile.** A *code list* is a concept scheme whose members are controlled values carrying machine notation codes (`skos:notation`). Code lists are published as the separate [profile-codelist](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist) profile. Use Concept Scheme for a general vocabulary of meanings; use Codelist when each concept is only required to carry a code and a label.

This guide is organised by **class**: each class the profile defines gets a section, and every property the schema assigns to that class is documented under it. The authoritative source is `_sources/profiles/cdifProfile/cdifConceptScheme/schema.yaml` in the CDIF [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks) register.

# Table of contents

* [Namespaces](#namespaces)
* [Conformance](#conformance)
* [Classes](#classes)

  * [skos:ConceptScheme](#skosconceptscheme)
  * [skos:Concept (cdifConcept)](#skosconcept-cdifconcept)
  * [schema:Dataset (the catalogue record)](#schemadataset-the-catalogue-record)
* [Value types](#value-types)

  * [LanguageTaggedValue](#languagetaggedvalue)
  * [ConceptRef](#conceptref)
* [Bidirectional hierarchy](#bidirectional-hierarchy)
* [Array convention](#array-convention)
* [SKOS properties beyond this profile](#skos-properties-beyond-this-profile)
* [Validation](#validation)
* [Provenance of the artefacts](#provenance-of-the-artefacts)

# Namespaces

[^ Back to TOC](#table-of-contents)

```json
"@context": {
  "skos": "http://www.w3.org/2004/02/skos/core#",
  "schema": "http://schema.org/",
  "dcterms": "http://purl.org/dc/terms/",
  "dcat": "http://www.w3.org/ns/dcat#"
}
```

Note that `schema` binds to `http://schema.org/` — the `http` form, not `https`. The two are different IRIs and only the `http` form is recognised here.

# Conformance

[^ Back to TOC](#table-of-contents)

A conforming concept scheme is typed as a `skos:ConceptScheme`. One that carries a catalogue record declares conformance to the Concept Scheme profile identifier there; the record is optional, and recommended for a concept scheme published on its own:

```json
{
  "@context": {
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "schema": "http://schema.org/",
    "dcterms": "http://purl.org/dc/terms/",
    "dcat": "http://www.w3.org/ns/dcat#"
  },
  "@id": "https://example.org/vocab/myscheme",
  "@type": ["skos:ConceptScheme"],
  "skos:prefLabel": {"@value": "My Vocabulary", "@language": "en"},
  "skos:definition": {"@value": "Shared terms for describing X.", "@language": "en"},
  "skos:hasTopConcept": [ { "@id": "https://example.org/vocab/myscheme/top" } ],
  "schema:subjectOf": {
    "@id": "https://example.org/vocab/myscheme/record",
    "@type": ["schema:Dataset"],
    "schema:additionalType": [{"@id": "dcat:CatalogRecord"}],
    "schema:about": {"@id": "https://example.org/vocab/myscheme"},
    "dcterms:conformsTo": [{"@id": "https://w3id.org/cdif/conceptscheme/2.0"}]
  }
}
```

The scheme's four required properties are `@type`, `skos:prefLabel`, `skos:definition` and `skos:hasTopConcept`. Note that **`@id` is not among them** — the schema does not require the scheme to carry an IRI, although the SHACL shapes check that a scheme has an IRI identifier, so a scheme without `@id` passes JSON Schema and fails SHACL. Always supply it.

# Classes

[^ Back to TOC](#table-of-contents)

The profile defines two classes, plus the catalogue record that carries the conformance claim.

|class|`@type` token|role|
|-|-|-|
|[skos:ConceptScheme](#skosconceptscheme)|`skos:ConceptScheme`|The vocabulary itself. The document root.|
|[cdifConcept](#skosconcept-cdifconcept)|`skos:Concept`|One concept in the vocabulary.|
|[schema:Dataset](#schemadataset-the-catalogue-record)|`schema:Dataset` (additionalType `dcat:CatalogRecord`)|The catalogue record describing the scheme as CDIF metadata. The value of `schema:subjectOf`.|

Values that are structures rather than classes in their own right — `LanguageTaggedValue`, `ConceptRef` — are described under [Value types](#value-types).

## skos:ConceptScheme

[^ Back to TOC](#table-of-contents)

The root object representing the concept scheme.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `skos:ConceptScheme`|
|`skos:prefLabel`|**Required**|string, LanguageTaggedValue, or array of LanguageTaggedValue|
|`skos:definition`|**Required**|string, LanguageTaggedValue, or array|
|`skos:hasTopConcept`|**Required**, repeatable|`cdifConcept` or ConceptRef, or array of them with at least one|
|`schema:subjectOf`|Optional (recommended)|schema:Dataset|
|`@context`|Optional|object|
|`@id`|Optional (but see [Conformance](#conformance))|string (URI)|
|`skos:altLabel`|Optional|string, LanguageTaggedValue, or array|
|`skos:notation`|Optional, repeatable|string, or array of string|
|`skos:note`|Optional|string, LanguageTaggedValue, or array|
|`schema:version`|Optional|string or number|
|`schema:url`|Optional (recommended)|string (URI)|
|`schema:creator`|Optional, repeatable|array of person, organization or object reference; or an `@list` of them|
|`schema:license`|Optional (recommended), repeatable|array of: string, object reference, or labeled link|
|`schema:conditionsOfAccess`|Optional (recommended), repeatable|array of: string, object reference, or labeled link|

### Properties shared with CDIF core

`schema:url`, `schema:license` or `schema:conditionsOfAccess`, and the `schema:subjectOf` catalogue record are properties of the CDIF core profile. This profile does not require them: a concept scheme is valid without them.

A concept scheme published as a document in its own right should carry them, together with `schema:name`, `schema:identifier` and `schema:dateModified`. Such a document composes this profile with [CDIF core](https://github.com/Cross-Domain-Interoperability-Framework/profile-core), which requires them; it then also adds `schema:Dataset` to the scheme's `@type` and declares both profiles in the catalogue record. Where a standalone concept scheme leaves one out, SHACL reports an Info result for each: "If the semantic resource is a stand alone object, the cdifCore properties should be specified", followed by the property that is missing.

### @context

* **Cardinality:** Optional
* **Content:** object
* **Description:** JSON-LD context declaring the `skos` namespace prefix and any additional prefixes used in concept URIs. When present it must bind `skos` to `http://www.w3.org/2004/02/skos/core#`.

### @id

* **Cardinality:** Optional
* **Content:** string (URI)
* **Description:** URI identifier for this concept scheme. The JSON Schema does not require it, but the SHACL shapes check that a scheme has an IRI identifier, so a scheme without `@id` passes one layer and fails the other. Supply it.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, at least one, containing `skos:ConceptScheme`
* **Description:** Types the scheme. Must contain `skos:ConceptScheme`.

### skos:prefLabel

* **Cardinality:** Required
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of [LanguageTaggedValue](#languagetaggedvalue)
* **Description:** Preferred lexical label for the concept scheme. Each language should appear at most once, enforced in SHACL by `sh:uniqueLang`. Alternate labels go on `skos:altLabel`. Note that the array form accepts **only** language-tagged values, not bare strings — mixing a plain string into an array of labels is not valid, although a single bare string on its own is.

### skos:definition

* **Cardinality:** Required
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of either
* **Description:** Formal explanation of the meaning or purpose of this concept scheme — what the vocabulary is for. Required on the scheme and on each concept.

### skos:hasTopConcept

* **Cardinality:** Required, Repeatable
* **Content:** a [cdifConcept](#skosconcept-cdifconcept) or [ConceptRef](#conceptref), or an array of them with at least one
* **Description:** The top-level concepts of the scheme — those with no `skos:broader` within it. The JSON-LD hierarchy is rooted here: all child concepts are reached by traversing `skos:narrower` from these top concepts. Items may be inline concept objects or `@id` references; a scheme built entirely from references carries no concept content of its own.

### skos:altLabel

* **Cardinality:** Optional
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of either
* **Description:** Alternative lexical labels for the scheme — acronyms, abbreviations, spelling variants.

### skos:notation

* **Cardinality:** Optional, Repeatable
* **Content:** string, or array of string
* **Description:** Classification code or notation for the concept scheme.

### skos:note

* **Cardinality:** Optional
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of either
* **Description:** General note about the concept scheme.

### schema:version

* **Cardinality:** Optional
* **Content:** string or number
* **Description:** Version identifier for the concept scheme. Accepts either a string (`"1.2.0"`) or a number (`1.2`); prefer the string form, since a numeric version cannot express a patch level.

### schema:url

* **Cardinality:** Optional (recommended)
* **Content:** string (URI)
* **Description:** Web location of a page describing the concept scheme.

### schema:creator

* **Cardinality:** Optional, Repeatable
* **Content:** array of person, organization or [object reference](#conceptref), at least one; or a JSON-LD `@list` of them
* **Description:** Author or originator of the vocabulary. Always an array, also for one creator, as in CDIF core; a single agent object is not accepted. Where the order of authors matters, use `@list`, since a plain array is unordered in RDF.

### schema:license

* **Cardinality:** Optional (recommended), Repeatable
* **Content:** array; each item a string, an [object reference](#conceptref), or a labeled link (a `schema:CreativeWork` with a `schema:url`)
* **Description:** Licence for the concept scheme. A standalone concept scheme should give at least one of `schema:license` and `schema:conditionsOfAccess`; one declaring neither still validates and gets a SHACL Info result. Always an array, also for a single licence.

### schema:conditionsOfAccess

* **Cardinality:** Optional (recommended), Repeatable
* **Content:** array; each item a string, an [object reference](#conceptref), or a labeled link (a `schema:CreativeWork` with a `schema:url`)
* **Description:** Statement of access conditions for the concept scheme. See `schema:license` above for the either-or recommendation. Always an array.

### schema:subjectOf

* **Cardinality:** Optional (recommended)
* **Content:** [schema:Dataset](#schemadataset-the-catalogue-record)
* **Description:** used with schema:additionalType = dcat:CatalogRecord to specify properties of the metadata object, distinct from the resource it describes. A concept scheme without one declares no profile. A catalogue record that is given must meet the requirements in its section below.

## skos:Concept (cdifConcept)

[^ Back to TOC](#table-of-contents)

One concept in the vocabulary: a `skos:Concept` constrained for CDIF concept-scheme use. Because JSON-LD is open-world, any other SKOS property may also be included — see [SKOS properties beyond this profile](#skos-properties-beyond-this-profile).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `skos:Concept`|
|`skos:prefLabel`|**Required**|string, LanguageTaggedValue, or array of LanguageTaggedValue|
|`@context`|Optional|object|
|`@id`|Optional|string (URI)|
|`skos:notation`|Optional|string, or array of string|
|`skos:definition`|**Required**|string, LanguageTaggedValue, or array|
|`skos:note`|Optional|string, LanguageTaggedValue, or array|
|`skos:inScheme`|**Required**|object reference, or array of object reference|
|`skos:broader`|Optional, repeatable|ConceptRef or `cdifConcept`, or array of either|
|`skos:narrower`|Optional, repeatable|ConceptRef or `cdifConcept`, or array of either|
|`skos:altLabel`|Optional|string, LanguageTaggedValue, or array|
|`skos:topConceptOf`|Optional|object reference, or array of object reference|

`@type`, `skos:prefLabel`, `skos:definition` and `skos:inScheme` are required. `@id` is not, though a concept without one cannot be referenced.

### @context

* **Cardinality:** Optional
* **Content:** object
* **Description:** JSON-LD context declaring the `skos` namespace prefix. Normally supplied once on the enclosing document rather than per concept.

### @id

* **Cardinality:** Optional
* **Content:** string (URI)
* **Description:** URI identifier for this concept. Not required by the schema, but a concept without one cannot be referenced by `skos:broader`, `skos:narrower` or `skos:hasTopConcept`, and cannot be cited from a data record. Supply it for any concept intended for reuse.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, at least one, containing `skos:Concept`
* **Description:** Types the concept. Must contain `skos:Concept`.

### skos:prefLabel

* **Cardinality:** Required
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of [LanguageTaggedValue](#languagetaggedvalue)
* **Description:** Preferred lexical label for this concept. At most one per language, enforced in SHACL by `sh:uniqueLang`. Alternate labels go on `skos:altLabel`. As on the scheme, the array form accepts only language-tagged values.

### skos:notation

* **Cardinality:** Optional
* **Content:** string, or array of string
* **Description:** Classification code for this concept within a scheme.

### skos:definition

* **Cardinality:** Required
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of either
* **Description:** Formal explanation of the meaning of this concept.

### skos:note

* **Cardinality:** Optional
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of either
* **Description:** General note about this concept — scope notes, editorial remarks, usage guidance.

### skos:inScheme

* **Cardinality:** Required
* **Content:** [object reference](#conceptref), or array of object references
* **Description:** The concept scheme(s) this concept belongs to. One value or an array; each is a sealed `{"@id": "scheme-uri"}` reference.

### skos:broader

* **Cardinality:** Optional, Repeatable
* **Content:** [ConceptRef](#conceptref) or [cdifConcept](#skosconcept-cdifconcept), or an array of either
* **Description:** Broader (parent) concepts in the hierarchy. Items are `@id` references or inline concept objects. Any concept that appears as a `skos:narrower` value should point back here — see [Bidirectional hierarchy](#bidirectional-hierarchy). Unlike the Codelist profile, this is not enforced by the JSON Schema.

### skos:narrower

* **Cardinality:** Optional, Repeatable
* **Content:** [ConceptRef](#conceptref) or [cdifConcept](#skosconcept-cdifconcept), or an array of either
* **Description:** Narrower (child) concepts in the hierarchy. Items are `@id` references or inline concept objects; inline objects are how the JSON tree is built. See [Bidirectional hierarchy](#bidirectional-hierarchy).

### skos:altLabel

* **Cardinality:** Optional
* **Content:** string, [LanguageTaggedValue](#languagetaggedvalue), or array of either
* **Description:** Alternative lexical labels: acronyms, abbreviations, spelling variants.

### skos:topConceptOf

* **Cardinality:** Optional
* **Content:** [object reference](#conceptref), or array of object references
* **Description:** The concept scheme(s) for which this is a top concept, the inverse of `skos:hasTopConcept`.

## schema:Dataset (the catalogue record)

[^ Back to TOC](#table-of-contents)

The value of [`schema:subjectOf`](#schemasubjectof): a catalogue record describing the concept scheme as CDIF-conformant metadata. This is where profile conformance is declared, and it was undocumented in earlier revisions of this guide. The record itself is optional; the cardinalities below apply to a record that is given.

The record is typed `schema:Dataset` and marked as a catalogue record through `schema:additionalType`. There is no class named `dcat:CatalogRecord` — `dcat:CatalogRecord` is an `schema:additionalType` value on the `Dataset` node that documents the metadata record itself.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string containing `schema:Dataset`|
|`schema:additionalType`|**Required**, repeatable|array containing `{"@id": "dcat:CatalogRecord"}`|
|`dcterms:conformsTo`|**Required**, repeatable|array containing `{"@id": "https://w3id.org/cdif/conceptscheme/2.0"}`|
|`@id`|Optional|string|
|`schema:about`|Optional|object reference|

### schema:additionalType

* **Cardinality:** Required, Repeatable
* **Content:** array of object reference, at least one
* **Description:** schema.org property used to assign other type names or identifiers to extend the rdf @type for semantic purposes, without adding property requirements on the object from those types

### dcterms:conformsTo

* **Cardinality:** Required, Repeatable
* **Content:** array of object reference, at least one
* **Description:** Must contain `{"@id": "https://w3id.org/cdif/conceptscheme/2.0"}`. This is the record's claim to conform to this profile. Each item is a sealed `{@id}` reference; a bare string is not accepted.

### schema:about

* **Cardinality:** Optional
* **Content:** object reference
* **Description:** an object reference to the JSON object/graph node that a subjectOf.Dataset\[additionalProperty = dcat:CatalogRecord] describes

The record's `@type` is required and must contain `schema:Dataset`. Its `@id` is optional, and is distinct from the scheme's own `@id` — the record and the vocabulary it describes are different resources.

# Value types

[^ Back to TOC](#table-of-contents)

## LanguageTaggedValue

[^ Back to TOC](#table-of-contents)

An RDF literal with a language tag, serialised as a JSON-LD value object. Accepted on `skos:prefLabel`, `skos:altLabel`, `skos:definition` and `skos:note`, on both the scheme and its concepts.

```json
{"@value": "Sampled Feature Type vocabulary", "@language": "en"}
```

### @value

* **Cardinality:** Required
* **Content:** string
* **Description:** The text content of the literal.

### @language

* **Cardinality:** Required
* **Content:** string matching the BCP 47 pattern `^[A-Za-z]{2,3}(-[A-Za-z0-9]{1,8})*$`
* **Description:** LanguageTaggedValue/properties/@language values specify the language of the element content using BCP 47 language tag (e.g. en, fr, de, en-GB, zh-Hant-TW).

No keys other than `@value` and `@language` are allowed in a LanguageTaggedValue. A label with no language tag is written as a plain string, not as a value object without `@language`.

## ConceptRef

[^ Back to TOC](#table-of-contents)

A reference to a `skos:Concept` defined elsewhere, by URI. **Sealed**: `@id` is required and no other property is permitted. Used inside `skos:broader`, `skos:narrower`, `skos:inScheme` and `skos:hasTopConcept` as the alternative to an inline concept.

```json
{"@id": "https://w3id.org/isample/vocabulary/sampledfeature/anysampledfeature"}
```

# Bidirectional hierarchy

[^ Back to TOC](#table-of-contents)

CDIF guidelines require concept hierarchies to be expressed in both directions:

* **`skos:narrower`** is needed because the JSON-LD tree is rooted at `skos:hasTopConcept`. Without `skos:narrower`, child concepts cannot be reached by traversing the JSON document from the root.
* **`skos:broader`** is needed for upward navigation and for display trees in vocabulary browsers.

Any concept that appears as a value of `skos:narrower` **must** also declare `skos:broader` pointing back to its parent. Top concepts (those in `skos:hasTopConcept`) should **not** have `skos:broader` within the scheme.

Unlike the [Codelist profile](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist), this profile does **not** enforce the back-pointer in its JSON Schema: an inline `skos:narrower` concept that omits `skos:broader` validates here. Treat the rule as a convention this profile expects but does not check.

```json
{
  "@id": "sf:anysampledfeature",
  "@type": ["skos:Concept"],
  "skos:prefLabel": "Any sampled feature",
  "skos:definition": "Top concept",
  "skos:inScheme": {"@id": "sf:sampledfeaturevocabulary"},
  "skos:narrower": [
    {
      "@id": "sf:earthmaterial",
      "@type": ["skos:Concept"],
      "skos:prefLabel": "Natural Solid Material",
      "skos:definition": "A naturally occurring solid material.",
      "skos:inScheme": {"@id": "sf:sampledfeaturevocabulary"},
      "skos:broader": [{"@id": "sf:anysampledfeature"}]
    }
  ]
}
```

# Array convention

[^ Back to TOC](#table-of-contents)

Unlike other CDIF profiles, this profile does **not** require every repeatable property to be serialised as an array. This recognises standard SKOS practice, which allows either a single value or an array for literal values. Both of these are valid:

```json
"skos:prefLabel": "Material"
```

```json
"skos:prefLabel": [
  {"@value": "Material", "@language": "en"},
  {"@value": "Matériau", "@language": "fr"}
]
```

Which properties accept which form is set per property, and the [class tables](#classes) above are authoritative. Every repeatable property of the scheme or of a concept takes a single value or an array, except `schema:license` and `schema:conditionsOfAccess`, which are always arrays, and `schema:creator`, which is an array or an `@list`. The catalogue record's `schema:additionalType` and `dcterms:conformsTo` are always arrays.

Consumers should test whether a value is a scalar or an array before iterating.

# SKOS properties beyond this profile

[^ Back to TOC](#table-of-contents)

JSON-LD validation here is open-world: properties the profile does not declare, such as `skos:related`, `skos:exactMatch`, `schema:identifier` or `schema:dateModified`, are permitted and are not rejected. No cardinality or content rule applies to them, and neither the JSON Schema nor the SHACL shapes check them. Like the [Codelist profile](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist), this profile requires no identifier, modification date or licence; a standalone concept scheme without them gets SHACL Info results (see [Properties shared with CDIF core](#properties-shared-with-cdif-core)).

# Validation

[^ Back to TOC](#table-of-contents)

* **JSON Schema** — `cdifConceptSchemeStructuredSchema.json` (Draft 2020-12), generated from the source register. Validates the scheme's required properties (`@type`, `skos:prefLabel`, `skos:definition`, `skos:hasTopConcept`), each concept's required properties (`@type`, `skos:prefLabel`, `skos:definition`, `skos:inScheme`), and the required properties of a catalogue record that is given.
* **SHACL** — `conceptSchemeRules.shacl`, which targets `skos:ConceptScheme` and checks that a scheme has an IRI identifier, at least one `skos:prefLabel` (with `sh:uniqueLang`), at least one `skos:definition`, and at least one `skos:hasTopConcept`. Each concept must have a `skos:definition` and a `skos:inScheme`, and a catalogue record that omits `conceptscheme/2.0` is a Violation. A standalone scheme that lacks a CDIF core property (`schema:name`, `schema:identifier`, `schema:dateModified`, `schema:subjectOf`, a licence or access conditions, a `schema:url` or a distribution) gets an Info result for each, never a Violation.

```bash
python FrameAndValidate.py examples/exampleSkosConceptScheme.json --validate
```

`FrameAndValidate.py` frames the document with `cdifConceptScheme-frame.jsonld`, array-wraps the multi-valued SKOS properties, then validates against the JSON Schema. Validation is **open-world**: properties beyond the profile are permitted.

The two layers do not check the same things, and neither is a superset of the other. The clearest case is `@id` on the scheme: optional in JSON Schema, required by SHACL.

# Provenance of the artefacts

[^ Back to TOC](#table-of-contents)

Generated from the canonical [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks) register:

* `cdifConceptSchemeStructuredSchema.json` ← `tools/resolve_schema.py cdifConceptScheme`
* `conceptSchemeRules.shacl` ← `tools/validate_shacl.py cdifConceptScheme --emit-shapes`

Both are written by `tools/sync_release_repos.py`. The profile schema (`_sources/profiles/cdifProfile/cdifConceptScheme/schema.yaml`) inlines the SKOS Concept and language-tagged-value definitions rather than referencing the `skosConceptScheme` building block, so the SHACL bundle is built from the profile's own `rules.shacl` and `conformance.shacl` plus the shapes of the blocks it does reference, not from `skosConceptScheme`. Re-sync these artefacts whenever the source register changes.

