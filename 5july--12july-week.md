changed console_scripts to zopectl.commands
file involved: setup.py

added '-c' parameter for changing the usage to 
bin/instance <script name>

problem: cannot get portal error, after invoking script as bin/instance <sript name>  
solution: add the **-O <portal_id>** parameter to tell Zope to traverse to a portal

changed usage:    
bin/instance -O <portal_id> update_addon_listing <Path to AddOnFolder relative to Zope root>   
bin/instance -O <portal_id> update_addons <Path to AddOnFolder relative to Zope root>  
bin/instance -O <portal_id> update_addon <Path to AddOn relative to Zope root>

files involved: cli.py, utils.py

problem:  
ERROR ploneorg.addonlisting-cli Could not create Plone  
ERROR ploneorg.addonlisting-cli The id "Plone" is reserved.

changed schema of release, releasefolder, releaseseries according to specifications in [wiki](https://github.com/plone/ploneorg.releasesecurityinfo/wiki/Content-Type---Schema-Discussion), read about the json fields returned from launchpad api

files involved: models/release.xml, models/releasefolder.xml, models/releaseseries.xml

started with changes for browserviews of addonfolder as per specifications in [wiki](https://github.com/plone/ploneorg.addonlisting/wiki/design_concepts)

Documentation read:  
* https://blog.niteoweb.com/write-a-plone-cli-maintenance-script/
* https://docs.plone.org/develop/plone/serving/traversing.html
* https://docs.plone.org/develop/plone/misc/commandline.html
* https://launchpad.net/+apidoc/1.0.html

