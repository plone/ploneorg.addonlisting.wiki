_Meeting started at: 16:50 UTC_

---

This is the first official Feedback round in the Google Summer of Code Project to Improve plone.org, we did had a very short introduction round. We agreed on calling ourself with first name / nick names:

* Pavi for Pavithira KC (GSoC Student)
* Alex for Alexander Loechel (GSoC Primary Mentor)
* Kim for T. Kim Nugyen (GSoC Mentor)

We welcomed Pavi to the Plone Community and the GSoC Project.

# Starting Discussion, Feedback and Question & Answer rounds

## Available Tools and Working Process:

We will use the Github tools as much as possible:

* A Github Project https://github.com/plone/ploneorg.addonlisting/projects/1 as a Status (Kanban) Board
* Issues as discussion and progress tracking tool
* This Wiki as a Report and documentation platform 

## Documentation

All Meetings should be documented by a Minutes of Meeting (like this one) to keep the Community informed.
We will use this wiki to do so.

## First Design Discussion about the Addon-Listing

Pavi has posted a first mockup design of her idea how to present the addons in the community forum https://community.plone.org/t/plone-addon-listing-design-discussion/4262

Kim and Alexander has commented there, also @hverlade and @zopyx has contributed to the discussion showing the importance of this project. 

The mockups are very good and look very promising for the project.

For now the open questions were if we should go with "Recommended Addons", we recommend to start with that, even if the name may change in the project. We do have three proposed groups: 

* Recommended Addons
* Newest Addons
* Most Downloaded Addons

All three groups should only show if they contain at least one addon.

## Looking at the Issue Tickets:

### Schema for AddOnFolder and AddOn (https://github.com/plone/ploneorg.addonlisting/issues/6)
We did have a look at the existing schema:

* https://github.com/plone/ploneorg.addonlisting/blob/master/src/ploneorg/addonlisting/models/addonfolder.xml
* https://github.com/plone/ploneorg.addonlisting/blob/master/src/ploneorg/addonlisting/models/addon.xml

Alex explained the existing schema and ties to PyPI and PyPI classifiers (https://pypi.python.org/pypi?%3Aaction=list_classifiers)

### Potential new PyPI 

Kim raised the question about the efford to put PyPI onto a new infrastructure (https://pypi.python.org/ --> https://pypi.org/). As far as we know the data structure of Python Packages (eggs) stays the same and the new Warehouse did keep the old JSON API, so that would not be any problem, maybe the url has to be adjust.

XML-RPC API: https://github.com/pypa/warehouse/blob/master/docs/api-reference/xml-rpc.rst

# Schedule of regular Feedback rounds

We agreed to always meet Wednesdays at 17:00 UTC (12:00 CDT, 19:00 CSET, 22:30 IST) via github:
https://hangouts.google.com/hangouts/_/plone.org/gsoc-projectimprovementofploneorg

---

_Meeting finished at 17:45 UTC_