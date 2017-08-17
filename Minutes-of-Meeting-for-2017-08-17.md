_Meeting started at: 19:10 UTC_

Attendees:

* Alexander
* Kim
* Pavi

---

Feedback Meeting mid on Coding Week 12 (2017-08-15 - 2017-08-22)

# Status Report:

* JSON View and documentation for releasesecurityinfo package
* added affected _versions field to hotfix and vulnerability, which uses vocabulary from version_vocabulary 
* replaced the use of registry in version_vocabulary with a list of release title and releaseseries title
* added is_security_supported and is_active_maintained boolean fields to releaseseries schema and template.
* In get_versions function of hotfixListing(views.py), replaced versions registry with list of release title, releaseseries title and retrieved releaseseries with security and maintenance fields as true.

# Questions and Answers

* In all places, where release.title is referred to, it raises the following error
  
    TypeError: ('__init__() takes exactly 2 arguments (1 given)', <class 'wadllib.iso_strptime.TimeZone'>, ())

--> Alexander sees pickle errors on that, that could happen on schema changes, best way is to start over with a new portal.

* release content type has releasedate field and releaseseries content type has boolean fields for security and maintenance. The json fields include both releasedate and security, maintenance fields. The information of which content types should be displayed in json view?

--> JSON View lists only Releases, but those information are obtained from the series.

* should there be any linking between hotfix and vulnerability? because in p.a.vulnerabilities, getAffectedVersions method of hotfix was using version info from vulnerability affected_versions field.

--> the getAffectedVersions of Hotfix is collecting the data from the vulnerabilities. 

* A Hotfix Folder should be added only to a ReleaseFolder

# Organisational

* The final report page to be filled in by Pavi will be at https://github.com/plone/ploneorg.addonlisting/wiki/Final-Submission-Report 
* Looking at the timeline next week is final week with submission and student evaluations.
  Therefore we do two meetings Wednesday 23 and Sunday 27 to give as much feedback as possible.

Next Meetings Wednesday 23.08.2017 17:00 UTC and Sunday 27.08.2017 17:00 UTC

---

_Meeting closed at: 20:15 UTC_