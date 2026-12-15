# 2026/2027 Committee Notes
This page provides support for OASIS DITA TC members developing TC committee notes in 2026. 

## Notes - 12-15-2026

### DITA 2.0 features suitable for committee note development
**New features in DITA 2.0:**
 * &lt;include>
 * &lt;keytext>
 * Title management: &lt;titlealt>, &lt;titlehint>, &lt;linktitle>
 * Multimedia: &lt;video>, &lt;audio>

**Enhanced or refactored features in DITA 2.0:**
 * Glossary elements and logic
 * &lt;div>
 * Chunking attributes: combine, split
 * &lt;resourceid>: substitute for deprecated @copy-to, new @appid-role.
 * DITAVAL: supports @add-outputclass
 * Procedures: &lt;steps>, nested &lt;step>, deprecated &lt;substeps>, deprecated &lt;substep>
 * Index sorting: &lt;sort-as> replaces &lt;index-sort-as>

### Issues
1. Do we intend to make Committee Note source files available for download?

   YES - by default, OASIS makes everything available.

1. If there are test files for a Committee Note, do we intend to make those available? 

   YES - if the Committee Note author makes them available.
 
1. If a DITA 2.0 feature does not validate or process (DITA-OT) as expected, do we add draft-comments in the Committee Note drafts?

   YES -- add draft-comment elements as appropriate.

1. When a Committee Note links to a section of the DITA 2.0 spec, we link to the latest HTML5 build - yes?     

   NO - for now. Create stub keys. When more complete HTML5/PDF versions of the 2.0 spec become available, convert the stub keys to keys with real hrefs.
 
1. TC Committee Notes are companion publications to the DITA 2.0 spec.
   * Same terminology
   * Links from Committee Notes to spec sections
   * Sources are in DITA 2.0.
   * Sources maintained in OASIS GitHub repo. Authoring and review guidelines needed. 
1. DITA 2.0 support
   * If DITA 2.0 has not changed the functionality of a feature addressed in a DITA 1.2 or 1.3 article, we should still update the article with a note to that effect. This lets people know that we have reviewed the feature for DITA 2.0 and encourage people to use it. 
1. GitHub staging: The following Committee Note sources need to be reviewed and integrated with GitHub:
   * Current OASIS GitHub sources:
      * DITA 2.0 Migration Guide (Leroy)
      * DITA 2.0 Troubleshooting Guide (TBD)
   * Sources to review and upload:
      * DITA 2.0 Accessibility Guide (Bob)
      * DITA 2.0 Glossary Guide (Tony Self)
      * DITA 2.0 Feature - keytext (Stan) early July
      * Referencing a Range of Elements (Christina) early July
      * DITA 2.0 Scoped Keys (Leigh) mid-July
   * Sources to verify as ready for upload:
      * DITA 2.0 - Keys and Key Spaces (Eliot)
      * DITA 2.0 conref push (Kris)
1. GitHub staging:
   * Stan, Oliver, Bob, Christina, and Leroy met with Kris to review the structure of the [Committee Notes repo](https://github.com/oasis-tcs/dita-committee-notes/tree/master).
   * Oliver to implement structural changes.
   * Writers to test/implement staging procedures.
   * Stan's [cheat sheet for Windows 11](https://github.com/oasis-tcs/dita/wiki/Cheat-sheet:-Win11-GitHub-Bash-Commands) and Git Bash.  
1. OASIS stylesheets:
   * Writers met with Kris to review the available [OASIS DITA stylesheets](https://github.com/oasis-open/dita-stylesheets).
      * org.oasis-open.dita.publishing
      * org.oasis.committeeNote.xhtml
      * org.oasis.spec.xhtml
   * Writers to test/implement stylesheet integration with DITA-OT 4.4.0. 
   * Stan's [cheat sheet for plugin configuration - Win11](https://github.com/oasis-tcs/dita/wiki/Cheat-sheet:-Configuring-TC-stylesheets-(Win11)) and Git Bash.
1. TC content template: 
   * Stan's [Cheat sheet](https://github.com/oasis-tcs/dita/wiki/Cheat-sheet:-Using-the-TC-Committee-Note-template-(Win-11))  
1. [**Update**] Stan - need to refresh the inventory and report back to TC.

### Committee Notes with authors
| # | Note title | 2.0 author | Source format | GitHub link | Status |
| --- | ---------- | ---------- | ------------- | ----------- | ------ |
| 1 | DITA 2.0 Migration Guide | Leroy   | DITA 1.3? | [DITA 2.0 Migration Guide](https://github.com/oasis-tcs/dita-committee-notes/tree/migrating) | Updated work in January    |
| 2 | Glossary Adoption article updates | Tony Self | DITA 2.0 | link | Not started |
| 3 | Referencing a Range of Elements | Christina | PDF | link | Updated work in January |
| 4 | DITA 1.2 Conref Push | Kris | DITA 1.3? | link | Updated |
| 5 | Understanding keys and keyspaces | TBD | DITA 1.3? | link | Not started |
| 6 | DITA 2.0 and accessibility | Bob Johnson | New writing | link | In progress |
| 7 | DITA 2.0 feature review: keytext | Stan Doherty | New writing | link | Drafted |

### Committee Notes topics without authors
| # | Note title | 2.0 author | Source format | GitHub link | Status |
| --- | ---------- | ---------- | ------------- | ----------- | ------ |
| 1 | Troubleshooting Guide | TBD | DITA 1.3? | [Troubleshooting Guide](https://github.com/oasis-tcs/dita-committee-notes/tree/troubleshooting) | Not started |
| 2 | Keyref: Feature Description | TBD | DITA 2.0 | link | Not started |
| 3 | Understanding Scoped Keys in DITA 1.3 | TBD | DITA 1.3? | link | Not started |
| 4 | DITA 2.0 spec examples gallery | TBD | Mostly metadata work | link | Not started |

### DITA 2.0 features - committee note candidates?
NEW 2.0 FEATURES
* keytext usage (see #10 above)
* include usage

UPDATED FEATURES IN 2.0
* copy-to updates
* chunking updates

## Notes - 04-28-2026
* _[DITA 2.0 Migration Guide](https://github.com/oasis-tcs/dita-committee-notes/tree/migrating)_: LeRoy in on the case and working with the existing sources in TC GitHub.
* _[Troubleshooting Guide](https://github.com/oasis-tcs/dita-committee-notes/tree/troubleshooting)_: Needs an author. Sources in TC GitHub.
* _Glossary Adoption article updates_: 
   * Authoring: Tony Self has agreed to work on this article after he finishes up a couple of projects in the next month or two. Great news. 
   * Source format: Stan converted the content in the Adoption TC PDF to DITA 2.0 maps and topics. 
* _[Referencing a Range of Elements](https://groups.oasis-open.org/higherlogic/ws/public/download/34833/DITA1.2ReferencingARangeofElementsFeatureDescription_Final.pdf) article update_: 
   * Authoring: Joe Gelb indicated that he has moved on to other things. He wishes us the best. 
   * Source format: Stan will convert the Adoption TC PDF to DITA 2.0 maps and topics. 
* _[Keyref: Feature Description](http://www.oasis-open.org/committees/download.php/35292/DITA%201.2%20KeyRef%20Feature%20Description_Final.pdf)_:
   * Authoring: Stan contacted Sowmya Kannan (IBM AI Alliance) about her interest in updating her Adoption article of keyrefs. No response yet. Moving on to find someone to do the update. 
   * Source format: Stan converted the Adoption PDF to DITA 2.0 maps and topics.   
* _[Tools and DITA awareness/conformance](https://groups.oasis-open.org/higherlogic/ws/public/download/39829/Tools_and_DITA-Awareness.pdf/latest)_:
   * Authoring: Stan to contact Su-Laine Yeo (syeo@interelement.ca) about her interest in updating her October 2010 Adoption whitepaper. No response yet. Will look to recruit a new writer next week.
   * Source format: Stan will convert the PDF content to DITA 2.0 maps and topics. 
* _[Understanding Scoped Keys in DITA 1.3](https://groups.oasis-open.org/higherlogic/ws/public/download/56472/Understanding%20Scoped%20Keys%20In%20DITA%201.3.pdf/latest)_:
   * Authoring: Leigh White has agreed to update this feature article. 
   * Source format: Will check in with her. 
* _[DITA 1.2 Conref Push](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=35297)_:
   * Authoring: Kris Eberlein
   * Source format: In DITA
* _[Understanding keys and keyspaces](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=40936)_: 
   * Authoring: Elliot Kimber (January 2011) - DRAFT


## Notes - 04-21-2026
* _DITA 2.0 Migration Guide_: LeRoy in on the case and working with the existing sources.
* _Glossary Adoption article updates_: 
   * Authoring: Tony Self has agreed to work on this article after he finishes up a couple of projects in the next month or two. Great news. 
   * Source format: Stan converted the content in the Adoption TC PDF to DITA 2.0 maps and topics. 
* _[Referencing a Range of Elements](https://groups.oasis-open.org/higherlogic/ws/public/download/34833/DITA1.2ReferencingARangeofElementsFeatureDescription_Final.pdf) article update_: 
   * Authoring: Joe Gelb indicated that he has moved on to other things. He wishes us the best. 
   * Source format: Stan will convert the Adoption TC PDF to DITA 2.0 maps and topics. 
* _[Keyref: Feature Description](http://www.oasis-open.org/committees/download.php/35292/DITA%201.2%20KeyRef%20Feature%20Description_Final.pdf)_:
   * Authoring: Stan contacted Sowmya Kannan (IBM AI Alliance) about her interest in updating her Adoption article of keyrefs. No response yet. 
   * Source format: Stan converted the Adoption PDF to DITA 2.0 maps and topics.   
* _[Tools and DITA awareness/conformance](https://groups.oasis-open.org/higherlogic/ws/public/download/39829/Tools_and_DITA-Awareness.pdf/latest)_:
   * Authoring: Stan to contact Su-Laine Yeo (syeo@interelement.ca) about her interest in updating her October 2010 Adoption whitepaper. 
   * Source format: Stan will convert the PDF content to DITA 2.0 maps and topics. 
* _[Understanding keys and keyspaces](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=40936)_: 
   * Authoring: Elliot Kimber (January 2011) - DRAFT
* _[Understanding Scoped Keys in DITA 1.3](https://groups.oasis-open.org/higherlogic/ws/public/download/56472/Understanding%20Scoped%20Keys%20In%20DITA%201.3.pdf/latest)_:
   * Authoring: Leigh White, September 2015


## Notes - 04-07-2026
* _DITA 2.0 Migration Guide_: LeRoy in on the case and working with the existing sources.
* [Introduction to DITA for Writers](https://github.com/oasis-tcs/dita/wiki/WORKING-OUTLINE:-Brief-Introduction-to-DITA-for-Writers): Stan is continuing work on it, but it is outside the scope of a committee note. This is the last report. 
* _Glossary Adoption article updates_: 
   * Authoring: Tony Self has agreed to work on this article after he finishes up a couple pf projects in the next month or two. Great news. 
   * Source format: Stan converted the content in the Adoption TC PDF to DITA 2.0 maps and topics. 
* _[Referencing a Range of Elements](https://groups.oasis-open.org/higherlogic/ws/public/download/34833/DITA1.2ReferencingARangeofElementsFeatureDescription_Final.pdf) article update_: 
   * Authoring: 04-09-2026 Update - Stan contacted Joe Gelb about getting involved in updating his October 2009 Adoption article. Joe indicated that he has moved on to other things. He wishes us the best. 
   * Source format: Stan will convert the Adoption TC PDF to DITA 2.0 maps and topics. 
* _[Keyref: Feature Description](http://www.oasis-open.org/committees/download.php/35292/DITA%201.2%20KeyRef%20Feature%20Description_Final.pdf)_:
   * Authoring: Stan attempting to contact Sowmya Kannan (IBM AI Alliance) to inquire about her interest in updating her Adoption article of keyrefs. 
   * Source format: Stan will convert the Adoption PDF to DITA 2.0 maps and topics. Stan will begin an update.  


## Notes - 03-31-2026
* _DITA 2.0 Migration Guide_: LeRoy in on the case and working with the existing sources.
* [Introduction to DITA for Writers](https://github.com/oasis-tcs/dita/wiki/WORKING-OUTLINE:-Brief-Introduction-to-DITA-for-Writers): My writing continues to go well, but the draft is now 100+ pages. It seems well outside the scope of a committee note and needs a different home.  
* _Glossary Adoption article update_: I have been taking a close look at Tony Self's December 2009 Adoption [Improved glossary and terminology handling](http://www.oasis-open.org/committees/download.php/35766/glossary_and_term_management.pdf). Between DITA 1.3 and now DITA 2.0, there have been significant technical changes. Tony did a fabulous job with the original write-up, so updates for DITA 2.0 should not be onerous. I have reached out to Tony about his getting involved with the update, but not have heard back. By default, I am converting the content that we have in PDF to DITA 2.0 topics. It would be available for upload to the OASIS repo at some point later this month.

## Notes from our kick-off meeting (01-22-2026) ##
Attendees: Leroy, Zoe, Christina, Stan 

### Updated mission ###
The November proposal to the DITA TC focused on developing one, comprehensive user guide. Per TC discussion in December, we abandon that goal in favor of the following:

We propose developing and publishing a library of OASIS DITA TC Committee Notes focused initially on three audiences:
* Beginner writers who have had little or no exposure to DITA concepts, tools, or basic coding practices.
* Intermediate DITA writers who know the basics, but want to learn best practices for using specific DITA features. 
* Software engineers who need to understand how structured markup and DITA in particular benefit software development, e.g. LLM training, semantic markup, SEO, and content maintenance. 

Along the way, we want to recruit new DITA TC members to support both these committee notes and the DITA 2.0 spec. We see many options for soliciting review feedback from writing teams in the field. We hope that this will encourage increased DITA TC participation. 

### Working assumptions ###
1. _Focus on DITA 2.0_: Whatever we document or exemplify will focus on DITA 2.0 functionality.
1. _Authoring environment_: Content being developed will live in the [OASIS DITA TC GitHub wiki](https://github.com/oasis-tcs/dita-committee-notes).
1. _TC approval_: The DITA TC must review and approve all documents prior to publication as a TC committee note. 
1. _Style guide_: We depart from the [DITA Spec writing guidelines](https://github.com/oasis-tcs/dita/wiki/Style-guidelines-for-the-DITA-specification)  when necessary and document departures. 
1. _DITA 2.0 templates_: The topic and map templates will be different from the spec. Probably best to start simply.
1. _Phases (Agile)_: Initially, the writing and reviewing will be performed by this subset TC members. When we know more, we can recruit other writers to join the TC from member companies and other professional groups (ACM, W3C, IEEE).  

### Topics and interested writers ###
We have many possible topics to develop. Wisely, folks on the call opted to look them all over for some time before making decisions about writing. Two exceptions:
* Leroy signed up to work on the [_DITA 2.0 Migration Guide_](https://github.com/oasis-tcs/dita-committee-notes/tree/migrating).
  * Touch base with Robert about his spec migration to 2.0 and related presentations.
  * [Jarno's write-up](https://dita-lang.org/dita/non-normative/information-about-migrating-to-dita-2-0)
  * Dawn's clients on 2.0
* Stan signed up to work on the _Brief Introduction to DITA for Writers_.  
   * See [working outline](https://github.com/oasis-tcs/dita/wiki/WORKING-OUTLINE:-Brief-Introduction-to-DITA-for-Writers).
* Open - [_Troubleshooting Guide_](https://github.com/oasis-tcs/dita-committee-notes/tree/troubleshooting) 

### New topics to consider ###
We did some great brainstorming and identified some new topics to consider. 
* Introduction to DITA taxonomies.
* Getting Started with the DITA Open Toolkit.
* Introduction to DITA metadata.
* Organizing and managing DITA content in GitHub. 
* Introduction to DITA for software developers. 
* Integrating DITA with software development tools, e.g. Elastic Search, Swimming Pool, or Semaphore.
* Prepping DITA content for AI training.
* Best practices for using DITA keys on large teams.  
 
## Kick-off meeting notes/inventory (01-22-2026)
Did my best to organize these possible writing efforts into categories. It's a start.

### A. Possible new committee notes ###
1. History of DITA?
1. Introduction to DITA.
1. Generic - How to use an element. (Maybe examples of how some elements can be/have been abused?)
1. How to use Metadata elements (including how to abuse).
1. Othermeta was to mimic HTML Meta element
1. Interaction between Metadata elements that have the same name as profiling attributes
1. How metadata is inherited from maps (what cascades, what doesn't)
1. Conditional Text/Profiling
1. How to specialize.
1. Nesting ditavals in maps.
1. How to use @prop (Reworking element reference vs architecture content in an 'easy to use' way?
1. Keys, conrefs, conkeyrefs - content, phrases, images (The whole reuse thing). _See Adoption TC articles C16, C17, C19, and C21 below._
1. Preparing for translation. _See Adoption TC articles C9, C10, C11, C22, and C23 below._
1. DITA and AI.
1. Glossaries (might be challenging to find best practice). _See Adoption TC articles C13, C18, C20 below._
1. subjectScheme maps (make them easier to understand?) 
1. Learning and training resources
1. Machine industry resources
1. Anything that can't be used out of the box (release mgmt domain, classification maps for example)
1. How to use ditamaps (TOC, Submaps, Keys, relationship tables, etc., etc.)
See conversation from 5 August 2025 about DITAMAPs and DITAVALs: https://groups.oasis-open.org/HigherLogic/Security/SAML/localSAMLLoginService.aspx?ReturnUrl=https%3a%2f%2fgroups.oasis-open.org%2fHigherLogic%2fSecurity%2fLoginBounce.aspx%3fReturnURL%3dhttps%253A%252F%252Fgroups.oasis-open.org%252Fhigherlogic%252Fws%252Fgroups%252Fc2c11e3a-c9cd-43d9-840b-018dc7cd5db9%252Fdocuments%252Fmeetings%252Fdocument%253Fdocument_id%253D72955

### B. Current DITA TC committee notes in progress ###
1. DITA 1.3 to DITA 2.0 migration guide.
1. Troubleshooting topics in DITA 2.0.

### C. DITA Adoption Articles - in need of updates to DITA 2.0 ###
1. [DITA 1.3 Feature Article: User Assistance Enhancements in DITA 1.3](https://www.oasis-open.org/committees/download.php/58723/userAssistanceDITA1_3.pdf)
1. [DITA 1.3 Feature Article: Don't (XML) Mention It: Tagging XML Constructs in DITA 1.3](https://www.oasis-open.org/committees/download.php/58537/xml_mention_feature_article.pdf)
1. [DITA 1.3 Feature Article: Writing effective short descriptions](https://www.oasis-open.org/committees/download.php/57803/DITA-Adoption_2016_Writing-Effective-Short-Descriptions.pdf)
1. [DITA 1.3 Feature Article: About the DITA 1.3 release management domain](https://www.oasis-open.org/committees/download.php/56339/Release_Management_WP.pdf)
1. [DITA 1.3 Feature Article: Understanding Scoped Keys in DITA 1.3](https://www.oasis-open.org/committees/download.php/56472/Understanding%20Scoped%20Keys%20In%20DITA%201.3.pdf)
1. [DITA 1.3 Feature Article: Making the Most of the New Math Domains in DITA 1.3](https://www.oasis-open.org/apps/org/workgroup/dita-adoption/download.php/55488/MathSpecializationFeatureArticle.pdf)
1. [DITA 1.3 Feature Article: Using DITA 1.3 Troubleshooting](https://www.oasis-open.org/committees/download.php/53517/DITA13TroubleshootingArticle_FINAL_03jul14.pdf)
1. [DITA 1.2 Feature Article: Roles and Responsibilities of a DITA Implementation](https://www.oasis-open.org/committees/download.php/50770/DITA_Roles_Responsibilities_final.pdf)
1. [DITA 1.2 Feature Article: Using XLIFF to Translate DITA Projects](https://www.oasis-open.org/committees/download.php/48340/DITA12XLIFFArticle.pdf)
1. [DITA to XLIFF and Back - Reducing the Costs and Risks of Translating XML Content](http://wiki.oasis-open.org/xliff/XLIFF-DITA)
1. [DITA to XLIFF and Back - Understanding the Technical Solution](http://wiki.oasis-open.org/xliff/XLIFF-DITA)
1. [DITA 1.2 Feature Article: Tools and DITA Awareness](http://www.oasis-open.org/committees/download.php/39829/Tools_and_DITA_Awareness.pdf)
1. [DITA 1.2 Feature Article: Acronym Best Practices](http://www.oasis-open.org/committees/download.php/38692/DITA1.2FeatureDescriptionAcronym.pdf)
1. [DITA 1.2 Feature Article: Task Model](http://www.oasis-open.org/committees/download.php/38690/DITA1.2FeatureArticle_TaskModel.pdf)
1. [DITA 1.2 Feature Article: Domain and topic integration](http://www.oasis-open.org/committees/download.php/36619/domain_and_topic_integration_v0_4.pdf)
1. [DITA 1.2 Feature Description: Conref Push](http://www.oasis-open.org/committees/download.php/35297/dita1.2_feature_article_conref_push_rev1.pdf)
1. [DITA 1.2 Keyref: Feature Description](http://www.oasis-open.org/committees/download.php/35292/DITA%201.2%20KeyRef%20Feature%20Description_Final.pdf) 
1. [DITA 1.2 Glossary and Terminology Specialization Feature Description](http://www.oasis-open.org/committees/download.php/34831/GlossarySpecializationBestPractice_Final.pdf)
1. [DITA 1.2 Referencing a Range of Elements: Feature Description](http://www.oasis-open.org/committees/download.php/34833/DITA1.2ReferencingARangeofElementsFeatureDescription_Final.pdf)
1. [DITA 1.2 Feature Description: Improved glossary and terminology handling](http://www.oasis-open.org/committees/download.php/35766/glossary_and_term_management.pdf)
1. [Best Practices for Using the DITA Conref Attribute in DITA for Translation](https://www.oasis-open.org/apps/org/workgroup/dita-translation/download.php/27580/ConrefBestPracticesWhitePaper%5b1%5d.pdf)
1. [Best Practice for Indexing DITA Topics for Translation](https://www.oasis-open.org/apps/org/workgroup/dita-translation/download.php/27581/IndexingBestPracticesWhitePaper.pdf)
1. [Best Practice for Leveraging Legacy Translation Memory when Migrating to DITA](https://www.oasis-open.org/apps/org/workgroup/dita-translation/download.php/27582/TranslationMemoryLeveragingBestPracticesWhitePaper.pdf)

### D. DITA 2.0 spec review content ###
The PDFs for all the 2.0 spec reviews are posted. Identifying the "user guide" content will require some digging. 
1. [DITA 2.0, base spec](https://wiki.oasis-open.org/dita/DITA2.0Reviews#preview)
1. [DITA 2.0, technical content spec](https://wiki.oasis-open.org/dita/DITA2.0TechnicalContentReviews)