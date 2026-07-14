These are informal notes about setting up a committee note using the TC committee note template. 

### Background:

URL for DITA-OT stylesheet plugins: [https://github.com/oasis-open/dita-stylesheets](https://github.com/oasis-open/dita-stylesheets)

URL for the Committee Note DITA source template: [https://github.com/oasis-open/dita-stylesheets/tree/master/org.oasis-open.dita.publishing/template](https://github.com/oasis-open/dita-stylesheets/tree/master/org.oasis-open.dita.publishing/template)

- - - - - -
### Setup: 

Create a local folder for the DITA source files for your committee note, e.g. `D:\committee-notes\keytext`. 

If necessary, clone the dita-stylesheets repo to the root of a local drive, e.g. `C:\dita-stylesheets` or `D:\dita-stylesheets`.

### Windows 11 commands
 
From Git Bash shell:

- - - - - - 
Change to D:\ drive.

$ `cd /d`
- - - - - 
If necessary, clone the dita-stylesheets repo to root of a local drive. 
 
$ `git clone https://github.com/oasis-open/dita-stylesheets.git`

$ `ls /d/dita-stylesheets`

    CONTRIBUTING.md
    LICENSE
    README.md
    org.oasis-open.dita.publishing/
    org.oasis.committeeNote.xhtml/
    org.oasis.spec.xhtml/

===========================
From the Windows File Manager:

Copy all the files and folders in `D:\dita-stylesheets\org.oasis-open.dita.publishing\template` to your new committee note source folder, e.g. `D:\committee-notes\keytext`. 

============================
From Git Bash shell:

Verify that the template files are in the new folder. 

$ `ls -1 /d/committee-notes/keytext`

     acknowledgments/
     committee-note.ditamap
     frontmatter/
     introduction/
     out/
     resources/
     revision-history/
     spec.ditamap

### Initial editing in a DITA editor

In `subjectScheme.map`: Add outputclass subjectdef documentTitle (line 19).

In `committee-note.ditamap` (the bookmap), update the value of <mainbooktitle> (line 5).
   
     <booktitle>
       <mainbooktitle outputclass="documentTitle">DITA 2.0 keytext - Version 1.0</mainbooktitle> 
       . . . 
     </booktitle>

In `key-definitions.ditamap`, verify or update the default key definition values:

   * stage = Working Draft 01

   * stage-date = the current date, e.g. 08 July 2026.

In `key-definitions.ditamap`, ignore the following key values for now:

    <keydef keys="previous-html" scope="external" format="html"/>
    <keydef keys="previous-pdf" scope="external" format="pdf"/>
    <keydef keys="latest-html" format="html" scope="external"/>
    <keydef keys="latest-pdf" scope="external" format="pdf"/>  
    <keydef keys="latest-errata-html" . . . 
    <keydef keys="tc-comment" . . . 
    <keydef keys="oasis-ipr" . . . 

In `cover-page-information.dita`, ignore making updates for now.  

In `notices.dita`, update the referenced year. 2019 -> 2026 

Update `introduction.dita` with your content. 

Optional: change the name of `committee-note.ditamap` to something more relevant, e.g. `bookmap_keytext.ditamap`. 
 