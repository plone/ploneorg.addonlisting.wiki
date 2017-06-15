_Meeting started at: 17:25 UTC_

Attendees:

* Alexander
* Kim
* Pavi

---

Feedback Meeting mid on Coding Week 2

# Status

Pavi making progress with BrowserViews but struggling with CSS and JS inclusion techniques in Plone.

Kim recommends that is important to keep momentum by implementing now using simple methods and revising later using "correct" methods.

Alexander will give some examples how to include CSS and JS easily for development, by pushing to the current branch.

Pavi shared a screenshot about her current status of work:



Alexander showed how the current BrowserViews for updating work:

Steps to reproduce:

* create a Plone portal so that http://localhost:8080/Plone is available
* Install ploneorg.addonlisting
* create a AddOnFolder, setting these important fields:
  
  * title: Add-Ons --> will generate the url http://localhost:8080/Plone/add-ons
  * Framework Name
  * PyPI classifiers to query on: "Framework :: Plone" or "Framework :: Plone :: 5.0" (without ")
  * Add-on categories (you need at least one line): Theme

* call http://localhost:8080/Plone/add-ons/update_listing to search for all tagged addons on pypi and create corresponding AddOns in the folder; those are created without content (there are currently almost 3000).

* call http://localhost:8080/Plone/add-ons/\<addon name\>/update to fill addon with actual data from pypi.

There are some manual steps currently required:

* AddOn and AddOnFolder are currently not showing in the navigation; enable them via control panel

* Also you have to enable in the markup control panel the text/restructedtext to show the pypi data transformed.

# Organisational 

Alexander traveling next Wednesday so meeting moved to Thursday.

Next Meeting Thursday  22.06.2017 17:00 UTC

---

_Meeting closed at: 18:00 UTC_