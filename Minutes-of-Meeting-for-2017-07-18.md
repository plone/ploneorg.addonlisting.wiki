_Meeting started at: 17:00 UTC_

Attendees:

* Alexander (having some computer troubles, dropped several times out of the meeting)
* Pavi

---

Feedback Meeting mid on Coding Week 8 (2017-07-18 - 2017-07-24)

# Status Report:

* Pavi reported about Schema corrections and implementation on https://github.com/plone/ploneorg.releasesecurityinfo/pull/3
* She did have some problems to understand the existing code of plone.app.vulnerabilities, structure and implementation, as well as where some of the information are stored.
* Alexander did show current plone.org and storage of data in the configuration registry, which should be replaced by informations gattered from release and release series contenttypes.
* Question on special properties like cvss_score (https://github.com/plone/plone.app.vulnerabilities/blob/master/src/plone/app/vulnerabilities/content/vulnerability.py#L148-L176) - This is taken from a specification, Alexander will revisit that with other Plone Security Team members if that needs any update. For the moment it will be just copied to the new implementation.

* Pavi reported that she now has a file watcher for isort and flake8 errors so that the problems / debugging of errors ther did not take long anymore and will be directly found.

* Review of Timeline: We are behinde schedule, Week 8 was intend as backup week and is now needed to get the promissed work of Week 6 / 7 done, as the browser views and tests needed to be implemented. Alexander also reminds that Pavi should also enhance the browser views for addonlisting.


# Organisational

Next Meeting Wednesday 26.07.2017 17:00 UTC

---

_Meeting closed at: 17:45 UTC_