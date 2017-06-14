_Meeting started at: 17:25 UTC due to Alexanders delay_

Attendees:

* Alexander
* Kim
* Pavi

---

Feedback Meeting mid on Coding Week 2

# Status

Pavi making progress with BrowserViews but struggling with CSS and JS includes technics in Plone.

Kim recommend that is important to keep momentum and keep thing going.

Alexander will give some examples how to include css and Javascript easily for development, via Pushing to the current Branch.

Pavi shared a screenshot about here current status of work:



Alexander did show how the current BrowserViews for updating work:

Steps to reproduce:

* create a Plone Portal so that http://localhost:8080/Plone is avaliable
* Install ploneorg.addonlisting
* create a AddOnFolder (important fields: )
  
  * title: Add-Ons --> will generate the url http://localhost:8080/Plone/add-ons
  * Framework Name
  * PyPI classifiers to query on: "Framework :: Plone" or "Framework :: Plone :: 5.0" (without ")
  * Add-on Categories (you need at least one line): Theme

* call http://localhost:8080/Plone/add-ons/update_listing to search for all tagged addons on pypi and create corresponding AddOn s in the folder, attentions those are just created but without content. attentions that are currently almost 3000.

* call http://localhost:8080/Plone/add-ons/<addon name>/update to fill addon with actual data from pypi.

There are some steps not implemented at the moment that makes it easier to work with:
AddOn and AddOnFolder are currently not showing in the navigation, enable them via controlpanel
Also you have to enable in the markup control panel the text/restructedtext to show the pypi data transformed.

# Organisationals 

Alexander is on travel next Wednesday so meeting moved to Thursday.

Next Meeting Thursday  22.06.2017 17:00 UTC

---

_Meeting closed at: 18:00 UTC_