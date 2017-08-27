First of all, I would like to thank my mentors Alexander Loechel and T. Kim Nguyen, Cris Ewing and the plone community for guiding me through the project, helping me rectify my mistakes and most importantly maintaining a friendly and positive atmosphere within the community. I'd also like to thank Albert Casado and Eric Steele for their valuable feedback on the addonlisting browserviews and releasesecurity schema respectively.

I worked on two add-ons mainly in this summer:
* ploneorg.addonlisting - https://github.com/plone/ploneorg.addonlisting/
* ploneorg.releasesecurityinfo - https://github.com/plone/ploneorg.releasesecurityinfo/

## ploneorg.addonlisting  

ploneorg.addonlisting creates an add-on listing for Plone.org that is more helpful to Plone users, in finding relevant add-ons. It has 2 browser views:  

* base_view : displays the first 10 addons under the categories of most downloaded, newly added and curated addons. It has 'view all' buttons which leads to a more detailed filter_view
[[images/base_view.png]]

* filter_view: displays list of addons with filtering capabilities based on curated status, add-on status, supported python versions, add-on category. The list is also paginated along with tabbed categories(most downloaded, curated, newly added)
[[images/filter_view.png]]
[[images/filter_view1.png]]

ploneorg.addonlisting uses cron job(CLI scripts) to retrieve the add-on listing data from PyPI and store the data locally in Plone. The data is used to update the listings at plone.org. This solves the problem of manually maintaining the add-on list.  

usage:  
```
bin/instance -O <portal_id> update_addon_listing <Path to AddOnFolder relative to Zope root> 
bin/instance -O <portal_id> update_addons <Path to AddOnFolder relative to Zope root>  
bin/instance -O <portal_id> update_addon <Path to AddOn relative to Zope root>  
```

More documentation on usage: https://github.com/plone/ploneorg.addonlisting/blob/master/docs/usage.rst  
More documentation on schema: https://github.com/plone/ploneorg.addonlisting/blob/master/docs/implementation.rst

Related PRs:
* https://github.com/plone/ploneorg.addonlisting/pull/10
* https://github.com/plone/ploneorg.addonlisting/pull/11
* https://github.com/plone/ploneorg.addonlisting/pull/13
* https://github.com/plone/ploneorg.addonlisting/pull/16
* https://github.com/plone/ploneorg.addonlisting/pull/19
* https://github.com/plone/ploneorg.addonlisting/pull/21
* https://github.com/plone/ploneorg.addonlisting/pull/22

## ploneorg.releasesecurityinfo   
  
The schema for Hotfix,HotfixFolder,release,releaseSeries,releaseFolder,vulnerability were modified according to discussion at https://github.com/plone/ploneorg.releasesecurityinfo/wiki/Content-Type---Schema-Discussion.
The corresponding interfaces, basic browser views, utils and vocabularies were defined. 

The Release team/manager can update the releasefolder with launchpad data by running /update from releasefolder view.It can also be done via command line script as following
```
bin/instance -O <portal_id> update_releasefolder <Path to releasefolder relative to Zope root>
```
The update would add releaseseries inside releasefolder and releases within corresponding releaseseries.

The release team/manager can add a hotfixfolder to releasefolder. 
Multiple hotfixes can be added to a hotfixfolder and
multiple vulnerabilities can be added to their corresponding hotfix.

When /hotfix_json is run on a hotfixfolder, a list of releases along with their corresponding hotfixes are displayed in json view.

Related PRs:
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/1
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/3
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/5
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/7
* https://github.com/plone/ploneorg.releasesecurityinfo/pull/9


### Organisational details
Links to minutes of meetings of weekly meetings and progress reports at: https://github.com/plone/ploneorg.addonlisting/wiki