# DITA 2.0 -- remaining work to finish the base specification

## Internal TC reviews: base spec

Each section of the specification goes through an internal TC review as part of sign off before we consider the work complete.

The following is a rough outline of the specification, showing which sections have been reviewed and which still need review.

* Introduction: Not reviewed, but mostly boilerplate, may not need dedicated TC review
* DITA Terminology, notation, and conventions: **needs TC review**
* Overview of DITA: **Partially reviewed**
  * "DITA metadata" section is reviewed
  * Before opening review, need to ensure "DITA maps" section is organized, may need to merge content with the top level "DITA maps" content
* Accessibility and translation: Reviewed
* DITA Maps: **needs TC review**
  * Largely new content
  * Kris may want to reorganize this content in the TOC
* DITA Addressing: **Partially reviewed, the rest in progress**
  * "DITA Linking" section has completed review
  * Remainder of content opening for review Sept 2026
* DITA Processing: see individual sections
  * Navigation: **needs review, and the alt-titles topic needs to be edited, it still has a lot of prep notes**
  * Indexes: completed review
  * Content reference (conref): completed review
  * Conditional processing: **Review in progress**
  * Metadata cascading: completed review, might want another look after rework
  * Chunking: completed review, but Robert is concerned that a major 1.x use case is now missing
  * Branch filtering: **needs TC review**
  * Sorting: single topic, **needs TC review**
  * Determining effective attribute values: single topic, **needs TC review**
* Configuration and specialization: partially reviewed
  * Overview of DITA extension facilities: reviewed
  * Doctype configuration: reviewed
  * Specialization: reviewed
  * Generalization: **needs TC review**
  * Constraints: reviewed
  * Expansion modules: reviewed
* Element reference
  * A-Z elements: not reviewed but not sure needed
  * A-Z attributes: needs review for style / whether this is useful as a new topic
  * Topic elements: reviewed
  * Map elements: reviewed
  * Metadata elements: reviewed
  * Specialization elements: reviewed
  * Domain elements: 
    * Alternative titles: reviewed
    * DITAVAL reference domain: **needs TC review**
    * Emphasis domain: reviewed
    * Hazard statement: reviewed
    * Highlighting domain: reviewed
    * Mapgroup domain: reviewed
    * Utilities domain: reviewed
  * Other elements:
    * Legacy conversion elements: **needs TC review**
    * DITAVAL elements: reviewed
  * Attributes: **likely needs a look.** Many individual attributes have been part of reviews, not sure if this final organization has been reviewed.
* Conformance: **needs TC review**
* Acknowledgements: **needs update**
* Aggregated RFC: this is generated, but need to ensure final version is working and formatting is acceptable
* Coding practices for DITA grammar files: reviewed
* Constraint modules: reviewed
* Expansion modules: reviewed
* Element-by-element translation recommendations: reviewed
* Formatting expectations: **needs TC review** and an editing pass
* Migrating to DITA 2.0: **needs TC review**
* OASIS grammar files: reviewed
* Processing interoperability: **needs TC review**

## Suggested review groupings

1. Conditional processing -- **In progress Oct 2026**
1. Branch filtering + DITAVAL domain element reference
1. Miscellaneous individual topics -- re-review of "cascading attribute values" with the effective attribute value topic, plus generalization and sorting, Navigation, "Legacy conversion elements" (`required-cleanup` topic)
1. Overview of DITA (maps section), DITA Maps top level section
1. Conformance, interoperability, and migrating to DITA 2.0

## Open comments to resolve from keys review

1. Short description in "Core concepts for working with keys"
1. Request for an example section in "Setting key names with the keys attribute"
1. Request to cover conkeyref in "Referencing a key with the keyref attribute"
1. Using keys for addressing - should that be combined with previous topic?
1. A couple of open questions in "Scoping keys with the keyscope attribute"

## Open comments to resolve from conditional processing review

1. **Nice to have:** Overall, there is too little coverage of flagging. Would be good to add examples specifically about stylistic flagging, and about revision based flagging with styles and change bars. Note, our example for "Simple ditaval document" does include style-based flagging, with background color for props and revprops.
1. Question: should we note that processors INCLUDE conditionally-tagged content by default? This is not actually a requirement, is it? Declined the review but can raise with a wider audience.
1. For "About the DITAVAL document", we have a list of things you can do with the ditaval. Each is a complete sentence. Would it be better if we removed the repetitive "A DITAVAL rule can..." and turned these into phrases?
1. "Flagging based on metadata attributes". Need to clarify style-conflict. We give an example where an inner flag style on a paragraph overrides a style on the outer section. Is this not what style-conflict is used for? Is style-conflict only for a direct conflict on the same element?
1. Examples, nice to have: would be nice if the examples used the same conditions / ditaval, so that you could see how changing values modifies the result.

## Open questions

These are questions still open that need to be closed before we can finalize the spec. Some are based on draft comments, others are from active discussions elsewhere.

* Does the chunking design accidentally forbid the DITA 1.x behavior, where a branch can be chunked inside another branch that is already chunked?
* For copy-to behavior, it says to account for `dvrKeyscopePrefix` and `dvrResourceSuffix`, I think these should both use `ResourcePrefix` and `ResourceSuffix` but need to confirm
* For copy-to, can it allow query or fragment parts? Spec implies yes by not being clear

## Cleanup items and nice-to-have tasks

These may not all be required, but some are. All are things we would should or would like to complete before this is done.

* In-meeting discussion of
  * the A-Z attribute topic
  * The formatting expectations appendix
  * The attribute groups
* All `<draft-comment>` elements resolved and removed from source
* Remove empty markup leftover from reviews, such as `<ph>` containers with no purpose
* Remove "Revision history" topic, the initial 2.0 spec should start as a clean new version
* Either remove the "formatting conventions in errata" topic, or update it to refer to 2.0
* Go through issues tracker and make sure that there are no (required) outstanding tasks
* Remove some unreferenced topics that should no longer be in the repo with other spec content, and has not been reviewed

### Nice to have but not required to finish

* Wrap all examples in `<example>` markup

## Final tasks

These need to be completed, but have to wait until we are ready for reviews.

* Adding the expected copyright statements to spec files and grammar files
* Clean up most revision marking and related extra phrase containers
* Finalize acknowledgements topic