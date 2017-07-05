# Project Idea

## Abstract:

Plone.org is the main website of the plone community where all the generic addons, plone releases and hotfixes are listed.
Currently, there is no useful add-on listing and the process of updating the listings is not optimal.
The goal of this project is to create functional prototypes of add-ons to:

1. display a useful listing for addons.
2. automate the process of updating plone.org with new add-ons, releases and hotfixes.
3. notify the user (Site admin) with information about vulnerabilities and available updates.

## Motivation:

### To Plone users:
Currently all Plone add-ons are listed at https://pypi.python.org/pypi (Python Package Index) as they are simple Python eggs.
It is a common place to look for Python libraries and Python Framework add-ons but is an uncommon place to look by CMS users/admins.
Also, the problem with the current add-on listing being confusing, is explained in this github issue.
This project will create add-on listing for Plone.org that would be more helpful to Plone users, in finding relevant add-ons.
It would allow highlighting of curated add-ons (editor's choice), simpler/cleaner descriptions of add-ons with relevant tags (categories), version compatibility and filtering based on these fields.

### To Plone Release team, Security team, add-on developers:

Currently, the addon list has to be manually updated at github repo, for it to reflect at https://plone.org/download/add-ons/popular-add-ons and there has been no commit since May 11, 2016.
Also, the Plone Security team needs to update a separate list in the Plone registry to reflect at https://plone.org/security/hotfixes and they manually mark the security and maintenance status and other details.
They are clearly not optimal ways of keeping the information up-to-date.
This project will use the primary sources launchpad and pypi to frequently read and update the listings at plone.org.
