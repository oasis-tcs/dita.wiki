# Sections that have not yet been reviewed
What we are asking folks to do is:
* Perform a close reading of the content. You can download a PDF from the Home page of the Wiki or use Jarno's web-based build of the DITA 2.0 draft spec.
* Provide feedback about what needs editing and why. Examples:
  * "ID and conref attributes": The coverage of conref attributes needs to align with the wording established as a result of the TC review of conref content

1. [DITA terminology, notation, and conventions](https://dita-lang.org/dita/archspec/base/dita-terminology) -- Stan (26 Feb), Zoe (03 March) **COMPLETED**
1. DITA map processing
    1. [DITA maps and their usage](https://dita-lang.org/dita/archspec/base/dita-maps-and-their-usage) -- Dawn (late April), Kris
1. DITA addressing:
    1. [@id attribute](https://dita-lang.org/dita/archspec/base/id) -- Bob (22 March), Frank (15 Mar) **COMPLETED** by Bob and Frank
    1. [URI-based (direct) addressing](https://dita-lang.org/dita/archspec/base/uri-based-addressing) -- Stan (06 Mar), Christina (06 Mar) **COMPLETED**
    1. [Indirect key-based addressing](https://dita-lang.org/dita/archspec/base/key-based-addressing) -- Eric (21 March), Zoe (without keyscopes, 03 Mar), Bob (29 March) **COMPLETED by Zoe and Bob**
    1. [Context hooks for user assistance](https://dita-lang.org/dita/archspec/base/context-hooks-for-user-assistance) -- Stan (20 Mar), also resourceID element **COMPLETED**
1. DITA processing
    1. [Navigation](https://dita-lang.org/dita/archspec/base/navigation) -- Eliot (15 Mar), Frank (15 Mar) **COMPLETED** by Eliot
    1. [Conditional processing](https://dita-lang.org/dita/archspec/base/condproc) -- Nancy, Dawn (17 Mar), Leroy (10 Mar) **COMPLETED by Leroy and Dawn**
    1. [Branch filtering](https://dita-lang.org/dita/archspec/base/branch-filtering) -- Eliot (01 Apr), Stan (01 Apr), Dawn (17 Mar) **COMPLETED by Eliot and Stan**
    1. [Determining effective attribute values](https://dita-lang.org/dita/archspec/base/determining-effective-attribute-values)
1. Element reference
    1. Domain elements
        1. [DITAVAL reference domain](https://dita-lang.org/dita/langref/containers/ditaval-d) -- Eliot (01 Apr), Stan (01 Apr), Dawn (17 Mar) **COMPLETED by Eliot and Stan** 
1. [Attributes](https://dita-lang.org/dita/langref/attributes/attributes) -- Kris (28 Feb) and Robert
1. [Conformance](https://dita-lang.org/dita/conformance/conformance)

# Examples for conditional processing

1. 7.4.9.1 [Setting conditional processing values](https://dita-lang.org/dita/archspec/base/example-setting-condproc-values)
   1. Goal: Show how conditional processing attributes are specified on DITA content
1. 7.4.9.2 [Simple DITAVAL document](https://dita-lang.org/dita/archspec/base/example-simple-ditaval)
   1. Goal: Show a simple DITAVAL document that specifies rules for filtering and flagging. Should work with the DITA content outlined in 7.4.9.1
1. 7.4.9.3 [Changing the default behavior to "exclude"](https://dita-lang.org/dita/archspec/base/example-ditaval-default-exclude)
   1. Goal: Shows a simple DITAVAL document that sets the default behavior to "exclude" and then specifies two rules for inclusion
1. 7.4.9.4 [Flagging with @outputclass](https://dita-lang.org/dita/archspec/base/example-flagging-outputclass)
   1. Goal: Are we trying to show new DITA 2.0 DITAVAL features here? If so, we might be trying to do too much in one example. We might need a simple example of using flagging with @platform that renders icons for Windows, MacOS, and Linux.
1. 7.4.9.5 [Filtering based on groups](https://dita-lang.org/dita/archspec/base/example-ditaval-groups)
   1. Goal:
1. 7.4.9.6 [Filtering and flagging topic content](https://dita-lang.org/dita/archspec/base/evaluating-conditional-processing-attributes)
   1. Goal: Shows DITA content with conditional processing attributes and the DITAVAL that is used with the content
1. 7.4.9.7 [Simple DITAVAL document (INCORRECT TITLE)](https://dita-lang.org/dita/archspec/base/example-ditaval-subjectscheme)
   1. Goal: Should show a DITAVAL document and a subjectScheme. Example: DITAVAL excludes "windows", and subjectScheme enumerates values that are types of "windows". Those types are excluded based on the subjectScheme enumeration.
1. 7.4.9.8 [DITAVAL with conditions for groups](https://dita-lang.org/dita/archspec/base/example-ditaval-with-conditions-for-groups)
   1. Goal:


