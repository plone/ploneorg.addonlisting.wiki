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

--> 

# Organisational


Next Meeting Wednesday 23.08.2017 17:00 UTC

---

_Meeting closed at: 17:30 UTC_