# Win11 CMD Window commands

### Change log

* 07-07-2026: Initial upload

### Remote and local config

* **OASIS stylesheet repo**: [https://github.com/oasis-open/dita-stylesheets](https://github.com/oasis-open/dita-stylesheets)

* **Local folder for downloaded stylesheet plugins**: `D:\dita-ot_plugins\dita-stylesheets-master`

  * org.oasis-open.dita.publishing

  * org.oasis.committeeNote.xhtml

  * org.oasis.spec.xhtml

* **Local folder for DITA-OT**: `d:\dita-ot-4.4`

### Windows 11 CMD Windows commands
- - - - - - -
Change active drive

$ `d:\`

- - - - - - -
Change directory into `D:\dita-ot-4.4`

$ `cd dita-ot-4.4`

- - - - - - 
Copy plugins from the locally cloned repo to the DITA-OT `plugins` folder.

$ `dir /B ..\dita-ot_plugins\dita-stylesheets-master`

org.oasis-open.dita.publishing

org.oasis.committeeNote.xhtml

org.oasis.spec.xhtml 

$ `xcopy ..\dita-ot_plugins\dita-stylesheets-master\org.oasis-open.dita.publishing .\plugins\org.oasis-open.dita.publishing /E /I`

. . .

$ `xcopy ..\dita-ot_plugins\dita-stylesheets-master\org.oasis.committeeNote.xhtml .\plugins\org.oasis.committeeNote.xhtml /E /I`

. . .

$ `xcopy ..\dita-ot_plugins\dita-stylesheets-master\org.oasis.spec.xhtml .\plugins\org.oasis.spec.xhtml /E /I` 

. . .

$ `dir /O-D .\plugins`

. . . 

org.oasis-open.dita.publishing

org.oasis.committeeNote.xhtml

org.oasis.spec.xhtml 

. . .

- - - - - 
Run the DITA-OT integrator manually (should not be necessary, but hey . . . )

$ `.\bin\dita install`

- - - - - 
Attempt to install the TC plugins (unsuccessful)

$ `.\bin\dita install org.oasis.spec.xhtml`

_Unable to find plugin null in any configured registry_

$ `.\bin\dita install plugins\org.oasis.spec.xhtml`

_Failed to expand D:\dita-ot-4.4\plugins\org.oasis.spec.xhtml to C:\Users\STANDO~1\AppData\Local\Temp\10678306296869501352\plugin_

$ `.\bin\dita install org.oasis.committeeNote.xhtml`

_Unable to find plugin null in any configured registry_

$ `.\bin\dita .\plugins\install org.oasis.committeeNote.xhtml`

_Failed to expand C:\dita-ot-4.4\plugins\org.oasis.committeeNote.xhtml to C:\Users\STANDO~1\AppData\Local\Temp\1429027658777012234\plugin_

$ `.\bin\dita install org.oasis-open.dita.publishing`

_Unable to find plugin null in any configured registry_

$ `.\bin\dita install plugins\org.oasis-open.dita.publishing`

_Failed to expand D:\dita-ot-4.4\plugins\org.oasis-open.dita.publishing to C:\Users\STANDO~1\AppData\Local\Temp\4546963323926781156\plugin_

### Troubleshooting notes

* I successfully installed into the DITA-OT a different plugin from the web.

  * `.\bin\dita install https://github.com/jason-fox/fox.jason.pretty-dita/archive/master.zip`

* I successfully installed into the DITA-OT a different plugin copied into the \plugins folder.

  * `.\bin\dita --install com.elovirta.ooxml`

Not sure what I am doing incorrectly.

