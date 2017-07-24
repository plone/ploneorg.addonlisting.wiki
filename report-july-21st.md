July 21st

added a base view for addonfolder with categories displaying 10 items each.  
file involved:
* browser/templates/addonfolder_base_view.pt

added a filter view for addonfolder with pagination. Pagination was done using plone.app.contentlisting. Filter capabilities from addonfolder_simplified_view.pt should be included and enhanced in this view  
file involved:
* browser/templates/addonfolder_filter_view.pt

registered the views as base_view and filter_view in browser/configure.zcml

pushed the commits to views branch of ploneorg.addonlisting

documentation referred:  
* https://docs.plone.org/external/plone.app.contentlisting/README.html
* https://docs.plone.org/external/plone.app.dexterity/docs/custom-views.html
* https://docs.plone.org/develop/plone/searching_and_indexing/query.html
