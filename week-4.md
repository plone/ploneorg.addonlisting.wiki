15th june to 23st june

Added custom indexes of fields for implementing sort queries and added conditions for fetching curated add-ons and avoiding blacklisted add-ons.  
Files involved: browser/views.py, profile/default/catalog.xml

Changed cssregistry and jsregistry to registry.xml for plone5.  
Files involved: added profile/default/registry.xml and deleted cssregistry.xml and jsregistry.xml

implemented a horizontal scrollable list of addons. Registered a new view 'folder_view' in configure.zcml. Added corresponding css classes for wrapper, scroll-container, list-contatiner and list elements in addonlist.css. Changed the default view for AddOnFolder to folder_view.  
Files involved: browser/templates/folder_view, browser/configure.zcml, browser/static/addonlist.css

implemented a modal that opens when 'details' button is clicked. Added corresponding CSS classes in addonlist.css. Changed form input settings for pypi data to make debugging easier.  
Files involved: browser/templates/folder_view.pt, browser/static/addonlist.css, browser/static/addonlist.js, models/addonfolder.xml

Added html, css and jquery for multiselect dropdown for filtering.  
Files involved: browser/templates/folder_view.pt, browser/static/addonlist.css, browser/static/filter.js

current state:[[images/listing.png]]

added more indexes for filtering and made them KeywordIndex to allow querying multiple values from the list.
File: profiles/default/catalog.xml

Modified search queries to include new indexes and changed widgets, CSS for filtering.
File: browser/views.py, browser/static/addonlist.css, model/filter_form.xml

Listing with filter:[[images/filter.png]]

Documentation read :
* https://docs.plone.org/adapt-and-extend/theming/resourceregistry.html
* https://docs.plone.org/external/plone.app.dexterity/docs/advanced/static-resources.html
* https://docs.plone.org/adapt-and-extend/theming/resourceregistry.html
* https://training.plone.org/5/javascript/exercises/1.html