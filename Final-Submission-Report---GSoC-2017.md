First of all, I would like to thank my mentors Alexander Loechel and T. Kim Nguyen, Cris Ewing and the plone community for guiding me through the project, helping me rectify my mistakes and most importantly maintaining a friendly and positive atmosphere within the community. I'd also like to thank Albert Casado and Eric Steele for their valuable feedback on the addonlisting browserviews and releasesecurity schema respectively.

I worked on two add-ons mainly in this summer:
* ploneorg.addonlisting - https://github.com/plone/ploneorg.addonlisting/
* ploneorg.releasesecurityinfo - https://github.com/plone/ploneorg.releasesecurityinfo/

## ploneorg.addonlisting 

### problem addressed:  
Currently all Plone add-ons are listed at​ ​https://pypi.python.org/pypi (Python Package Index) as they are simple Python eggs. It is a common place to look for Python libraries and Python Framework add-ons but is an uncommon place to look by CMS users/admins. Also, the problem with the current add-on listing being confusing, is explained in this [github issue](https://github.com/plone/ploneorg.core/issues/178). Currently, the addon list has to be manually updated at [github repo](https://github.com/plone/paragon.addons/blob/master/add-ons.html), for it to reflect at https://plone.org/download/add-ons/popular-add-ons and there has been no commit since May 11, 2016. And, it is not an optimal way of keeping the information up-to-date
 
### solution:  
Two main content types namely AddOn and AddOnFolder(Container Type for AddOns) were defined and the schema for them was modified. ploneorg.addonlisting creates an add-on listing for Plone.org that is more helpful to Plone users, in finding relevant add-ons. It has 2 browser views:  

* base_view : displays the first 10 addons under the categories of most downloaded, newly added and curated addons. It has 'view all' buttons which leads to a more detailed filter_view
[[images/base_view.png]]

* filter_view: displays list of addons with filtering capabilities based on curated status, add-on status, supported python versions, add-on category. The list is also paginated along with tabbed categories(most downloaded, curated, newly added)
[[images/filter_view.png]]
[[images/filter_view1.png]]

ploneorg.addonlisting uses cron job(CLI scripts) to retrieve the add-on listing data from PyPI and store the data locally in Plone. The data is used to update the listings at plone.org. This solves the problem of manually maintaining the add-on list.  

**usage:**  
For updating the listing with new addons:
```
bin/instance -O <portal_id> update_addon_listing <Path to AddOnFolder relative to Zope root> 
```

For updating all the addons in the listing:
```
bin/instance -O <portal_id> update_addons <Path to AddOnFolder relative to Zope root>  
```

For updating an individual addon:
```
bin/instance -O <portal_id> update_addon <Path to AddOn relative to Zope root>  
```

Example:  
In a plone portal with site id Plone, when an add-on folder of name 'add-ons' is added:
```
bin/instance -O Plone update_addon_listing Plone/add-ons
```
when add-on of name 'add-on1' is added to 'add-ons' folder:
```
bin/instance -O Plone update_addon Plone/add-ons/add-on1
```

More documentation on usage: https://github.com/plone/ploneorg.addonlisting/blob/master/docs/usage.rst  
More documentation on schema: https://github.com/plone/ploneorg.addonlisting/blob/master/docs/implementation.rst

All of my code was merged.  
Related PRs:
* https://github.com/plone/ploneorg.addonlisting/pull/10
* https://github.com/plone/ploneorg.addonlisting/pull/11
* https://github.com/plone/ploneorg.addonlisting/pull/13
* https://github.com/plone/ploneorg.addonlisting/pull/16
* https://github.com/plone/ploneorg.addonlisting/pull/19
* https://github.com/plone/ploneorg.addonlisting/pull/21
* https://github.com/plone/ploneorg.addonlisting/pull/22

## ploneorg.releasesecurityinfo   
  
### problem addressed:  
The Plone Security team needs to update a separate list in the Plone registry to reflect at https://plone.org/security/hotfixes and they manually mark the security and maintenance status and other details. Also, the implementation of Hotfix and vulnerability content types in plone.app.vulnerabilities, which are currently being used by plone.org are not optimally integrated into the new release process

### solution:  
The schema for Hotfix,HotfixFolder,release,releaseSeries,releaseFolder,vulnerability were modified according to discussion at https://github.com/plone/ploneorg.releasesecurityinfo/wiki/Content-Type---Schema-Discussion. The release team/manager can add a hotfixfolder to releasefolder. Releasefolder is a container for releaseseries, which in turn is a container for releases.Multiple hotfixes can be added to a hotfixfolder and multiple vulnerabilities can be added to their corresponding hotfix.

The Release team/manager can update the releasefolder with launchpad data by running /update from releasefolder view.It can also be done via command line script as following  
**usage:**
```
bin/instance -O <portal_id> update_releasefolder <Path to releasefolder relative to Zope root>
```
Example:  
In a plone portal with site id Plone, when a release folder of name 'folder1' is added:
```
bin/instance -O Plone update_releasefolder Plone/folder1
```

The update would add releaseseries inside releasefolder and releases within corresponding releaseseries.
[[images/releaseries.png]]

When /hotfix_json is run on a hotfixfolder, a list of releases along with their corresponding hotfixes are displayed in json view.
[[images/json_view.png]]
[[images/json_view_raw.png]]

Documentation on schema: https://github.com/plone/ploneorg.releasesecurityinfo/blob/master/docs/implementation.rst  
Documentation on usage: https://github.com/plone/ploneorg.releasesecurityinfo/blob/master/docs/usage.rst

All of my code was merged.  
Related PRs:
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/1
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/3
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/5
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/7
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/9
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/10

## Further work:
* Iterate upon the browser views for the content types
* Integrate the add-ons with the addon listing process for plone.org and Plone release process

## Organisational details
Links to minutes of meetings of weekly meetings and progress reports at: https://github.com/plone/ploneorg.addonlisting/wiki

## What I've learnt from GSoC

I have gained the experience of working remotely with some extremely talented and experienced  people. I learnt to work iteratively on the development of browser views based on the discussions and suggestions from the plone community about the design. Also, I learnt more about the release process in Plone because of ploneorg.releasesecurityinfo development. I learnt  to understand and reuse preexisting code for my own needs. There were some challenges including adding custom JS and CSS, accessing portal object from a command line script, understanding the existing code. But with the help of my mentors, replies in the community forum and some research about potential approaches, I was able to solve them. Fixing flake8 errors, isort errors in every commit initially seemed quite difficult. But later with git hooks and some settings in the editor, it not only got easier but also ensured consistency in the coding style. I hope that my work would be a good starting ground for many more contributions.
