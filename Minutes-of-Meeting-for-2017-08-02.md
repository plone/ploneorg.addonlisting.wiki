_Meeting started at: 17:00 UTC_

Attendees:

* Alexander
* Kim
* Pavi

---

Feedback Meeting mid on Coding Week 10 (2017-08-01 - 2017-08-07)

# Status Report:

* JSON-View for releasesecurityinfo 
* enhanced browser views for addonlisting


# Questions and Answers

* Errors on Travis-CI are not reflected on local tox run, why could that be happening, looking at the travis errors those are flake8 errors that could result form flake8 or flake8 addons that have get a major upgrade, or local settings in home directory could also cause that some errors are ignored. rerun tox with option -r might fix that.

* Schema and views for the hotfixes and see that the plone version information needs to be pulled from the new locations (ReleaseFolder, ReleaseSeries, Release) and form a tree or maybe a nested dict with those information passed to json.

* Look at addonlisting view, looks good, problems with the buttons, recommendation to change them to links.

# Organisational

* Last Coding Period, Talks about final submission email, Alex and Kim will try to figure out if one one link could be submitted or multiple. if only one, then we will do a summary page on the addonlisting wiki that will show all code repositories.

Next Meeting Wednesday 09.08.2017 17:00 UTC

---

_Meeting closed at: 18:00 UTC_