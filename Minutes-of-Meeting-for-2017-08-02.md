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

* Errors on Travis-CI are not reflected on local tox run; why could that be happening? Looking at the travis errors, those are flake8 errors that could result from flake8 or flake8 addons that got a major upgrade, or local settings in home directory could also cause some errors to be ignored. Rerunning tox with option -r seems to fix that.

* Schema and views for the hotfixes. Plone version information needs to be pulled from the new locations (ReleaseFolder, ReleaseSeries, Release) and form a tree or maybe a nested dict with those information passed to json.

* addonlisting view looks good; problems with the buttons: recommendation to change them to links.

# Organisational

* Last Coding Period, discussed the final submission email. Alex and Kim will try to figure out if one submitted link will suffice. We could do a summary page on the addonlisting wiki that will show all the code repositories. (Follow up note: this documentation https://developers.google.com/open-source/gsoc/help/work-product explains they expect some kind of blog post that lists and includes links to all code contributions, so one link is enough).

Next Meeting Wednesday 09.08.2017 17:00 UTC

---

_Meeting closed at: 18:00 UTC_