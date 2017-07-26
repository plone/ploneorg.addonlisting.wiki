_Meeting started at: 08:00 UTC_

Attendees:

* Alexander
* Pavi

---

Feedback Meeting mid on Coding Week 6 (2017-07-04 - 2017-07-10)

# Status Report:

Pavi is working on the CLI Scripts. See https://github.com/plone/ploneorg.addonlisting/pull/21 for details.
At the moment the invocation of the CLI script did interact with a Zope Instance. Pavi asked about that on Community.plone. org (https://community.plone.org/t/access-portal-object-from-command-line-script/4472)

She also found a different solution via `bin/instance run ./src/ploneorg.addonlisting/src/ploneorg/addonlisting/cli.py <command line args>`, She will document that more in detail.

Alexander has presented the current state of the Project and the viewable Parts at Plone Midsummer Sprint and did get good feedback from attendees, that all like Pavi's work. Albert Casado as UX/UI Designer did give some feedback on how to improve the UI of addon listing, See Mockup

[[images/addonlisting_idea.png]]
[[images/addonlisting_idea2.png]]

We did revisit Pavi's original Mockup
[[images/draft_addonfolder_listing.png]]
[[images/draft_addon.png]]

There are some things we should mix to enhance the interface.
The normal View of an addonfolder should show separate Tabs for those "Categories" (Most Downloaded, Newest, ...), with between 4 and 20 Elements in it.
Each Tab should then link to a sub_view that only shows this Category as paginated Page.
Also it should have a Link to a filtered view, where the Filters could be applied and also a sort order could be selected.

Also the Addon Browser View should be enhanced to meet the draft.

Other Ideas could be taken from:

* https://trypyramid.com/resources-extending-pyramid.html
* https://www.odoo.com/apps/modules
* https://extensions.joomla.org/ https://extensions.joomla.org/category/social-web/


# Organisational

Next Meeting is tomorrow 2017-07-06 08:00 UTC, where Pavi should present the Idea and current planned fields / Behaviours for ploneorg.releasesecurityinfo Content Types to Eric Steele (Plone Release Manager and target user of that Addon - Edit Part).

Alexander will setup some Screenshots / Mockups that could help for Browser Views for releasesecurityinfo in Plone.org


---

_Meeting closed at: 08:15 UTC_