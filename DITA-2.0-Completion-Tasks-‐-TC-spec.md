# DITA 2.0 -- remaining work to finish the technical communications specification

The base specification needs to be completed first or at the same time. See: https://github.com/oasis-tcs/dita/wiki/DITA-2.0-Completion-tasks

## Internal TC Reviews: technical communications spec

Nearly all sections have been reviewed. Remaining sections are:
* Introduction (about the spec, terminology, references); may not need a dedicated TC review

* glossref domain (container topic and single element ref topic for `glossref`)
* syntax diagram domain
* conformance topic
* Attributes topics in the appendix: these are copied in from base to significantly improve linking in the self-contained TC spec, and should not need a dedicated review here
* element-by-element translation recommendations

## Cleanup items and nice-to-have tasks

These may not all be required, but some are. All are things we would should or would like to complete before this is done.

* All `<draft-comment>` elements resolved and removed from source
* Remove empty markup leftover from reviews, such as `<ph>` containers with no purpose
* Remove / replace "Revision history" topic, I don't think we need a revision history in the first 2.0 spec
* Go through issues tracker and make sure that there are no (required) outstanding tasks
* Remove some unreferenced topics that should no longer be in the repo with other spec content, and has not been reviewed

### Nice to have but not required to finish

* Wrap all examples in `<example>` markup

## Final tasks

These need to be completed, but have to wait until we are ready for reviews.

* Adding the expected copyright statements to spec files and grammar files
* Clean up most revision marking and related extra phrase containers
* Finalize acknowledgements topic