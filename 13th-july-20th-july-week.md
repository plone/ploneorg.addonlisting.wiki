13th-20th july

modified schema for Hotfix,HotfixFolder,release,releaseSeries,releaseFolder,vulnerability according to discussion at https://github.com/plone/ploneorg.releasesecurityinfo/wiki/Content-Type---Schema-Discussion
files involved: 
* models/hotfix.xml
* models/hotfixfolder.xml
* models/vulnerability.xml
* models/release.xml
* models/releaseseries.xml
* model/releasefolder.xml


defined corresponding interfaces for the content types in interfaces.py

added vocabularies to vocabularies.py and registered them in configure.zcml

added basic views for the content types and registered them in browser/configure.zcml
files involved:
* browser/templates/hotfix.pt
* browser/templates/release.pt
* browser/templates/releasefolder.pt
* browser/templates/releaseseries.pt
* browser/templates/vulnerability.pt
* browser/templates/hotfixfolder.pt


documentation referred:
* https://docs.plone.org/external/plone.app.dexterity/docs/custom-views.html
* https://docs.plone.org/external/plone.app.dexterity/docs/reference/dexterity-xml.html
* https://docs.plone.org/external/plone.app.dexterity/docs/reference/fields.html


