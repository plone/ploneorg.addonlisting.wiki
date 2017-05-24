_Meeting started at: 16:50 UTC_

---

This is the first official feedback round in the Google Summer of Code Project to Improve plone.org. We had a very short introduction round. We agreed on referring to ourselves using first name or shortened first name:

* Pavi for Pavithira KC (GSoC Student)
* Alex for Alexander Loechel (GSoC Primary Mentor)
* Kim for T. Kim Nguyen (GSoC Mentor)

We welcomed Pavi to the Plone community and the GSoC project.

# Starting Discussion, Feedback and Question & Answer rounds

## Available Tools and Working Process:

We will use Github tools as much as possible:

* A Github project https://github.com/plone/ploneorg.addonlisting/projects/1 as a status (Kanban) board
* Issues as discussion and progress tracking tool
* This wiki as a report and documentation platform 

## Documentation

All meetings should be documented by minutes (like this one) to keep the community informed.
We will use this wiki to do so.

## First Design Discussion about the Addon-Listing

Pavi posted a first mockup design of her idea how to present the addons in the community forum https://community.plone.org/t/plone-addon-listing-design-discussion/4262

Kim and Alexander commented there. @hverlade and @zopyx contributed to the discussion, showing the perceived importance of this project. 

The mockups are very good and look very promising for the project.

For now the only open question is whether we should display "Recommended Addons". We recommend including that functionality, even if the name may change in the project. We have three proposed groups: 

* Recommended Addons
* Newest Addons
* Most Downloaded Addons

All three groups should show only if they contain at least one addon.

We also agreed that we would not show the Recommended Addons until there had been at least one successful meeting of a recommendation team.

## Looking at the Issue Tickets:

### Schema for AddOnFolder and AddOn (https://github.com/plone/ploneorg.addonlisting/issues/6)
We looked at the existing schema:

* https://github.com/plone/ploneorg.addonlisting/blob/master/src/ploneorg/addonlisting/models/addonfolder.xml
* https://github.com/plone/ploneorg.addonlisting/blob/master/src/ploneorg/addonlisting/models/addon.xml

Alex explained the existing schema and ties to PyPI and PyPI classifiers (https://pypi.python.org/pypi?%3Aaction=list_classifiers)

### Potential new PyPI 

Kim raised the question about the effort to put PyPI onto a new infrastructure (https://pypi.python.org/ --> https://pypi.org/). As far as we know, the data structure of Python packages (eggs) stays the same and the new warehouse has kept the old JSON API (https://pypi.python.org/pypi/Plone/json), so that should not present any problem (only the URL might have to be adjusted).

XML-RPC API: https://github.com/pypa/warehouse/blob/master/docs/api-reference/xml-rpc.rst

# Schedule of regular feedback rounds

We agreed to meet on Wednesdays at 17:00 UTC (12:00 CDT, 19:00 CEST, 22:30 IST) via Google Hangouts:
https://hangouts.google.com/hangouts/_/plone.org/gsoc-projectimprovementofploneorg

---

_Meeting finished at 17:45 UTC_
