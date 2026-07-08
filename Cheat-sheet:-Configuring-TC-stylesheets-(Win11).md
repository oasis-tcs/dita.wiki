# Win11 CMD Window commands

### Change log

* 07-07-2026: Initial upload
* 07-08-2026: Corrections - for successful installation

### Remote and local config

* **OASIS stylesheet repo**: [https://github.com/oasis-open/dita-stylesheets](https://github.com/oasis-open/dita-stylesheets)

* **Local, cloned repo**: `D:\dita-stylesheets`

* **Local folder for DITA-OT**: `D:\dita-ot-4.4`

### Windows 11 File Manager command

* Copy the following folders to D:\dita-ot-4.4\plugins

  * `D:\dita-stylesheets\org.oasis-open.dita.publishing`

  * `D:\dita-stylesheets\org.oasis.committeeNote.xhtml`

  * `D:\dita-stylesheets\org.oasis.spec.xhtml`

### Windows 11 CMD Windows commands
- - - - - - -
Change active drive

$ `d:\`

- - - - - - -
Change directory into `D:\dita-ot-4.4`

$ `cd dita-ot-4.4`

- - - - - - 
Verify that the stylesheet plugins are copied to D:\dita-ot-4.4\plugins.

$ `dir .\plugins`

    . . . 
    org.oasis-open.dita.publishing
    org.oasis.committeeNote.xhtml
    org.oasis.spec.xhtml 
    . . .

- - - - -
Install the plugins.

$ `.\bin\dita install`

    Added org.oasis-open.dita.publishing
    Added org.oasis.committeeNote.xhtml
    Added org.oasis.spec.xhtml

- - - - - 
Verify successful installation

$ `.\bin\dita plugins`

    com.elovirta.pdf@0.8.0
    org.dita.base@4.4.0
    org.dita.eclipsehelp@3.4.0
    org.dita.html5@4.4.0
    org.dita.htmlhelp@4.4.0
    org.dita.index@2.0.0
    org.dita.init@1.0.0
    org.dita.normalize@2.0.0
    org.dita.pdf2@4.4.0
    org.dita.pdf2.axf@3.6.1
    org.dita.pdf2.fop@4.4.0
    org.dita.pdf2.xep@3.6.3
    org.dita.specialization.dita11@1.1
    org.dita.validate@4.4.0
    org.dita.xhtml@4.4.0
    org.lwdita@5.9.1
    org.oasis-open.dita.publishing@1.0
    org.oasis-open.dita.techcomm.v2_0@0.0.0
    org.oasis-open.dita.v1_2@1.2
    org.oasis-open.dita.v1_3@1.3
    org.oasis-open.dita.v2_0@0.0.0
    org.oasis-open.xdita.v0_3_0@0.3.2
    org.oasis.committeeNote.xhtml@0.0.0
    org.oasis.spec.xhtml@0.0.0