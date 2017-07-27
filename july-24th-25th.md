
july 24-25th

added filter button with dropdown and search bar to filter_view  
files involded: 
* browser/static/addonlist.css
* browser/templates/addonfolder_filter_view.pt

added tabbed categories with paginated list of add-ons to filter_view  
files involved:
* browser/templates/addonfolder_filter_view.pt
* browser/static/addonlist.js
* browser/static/addonlist.css

pushed commits to 'views' branch of ploneorg.addonlisting and opened a PR at https://github.com/plone/ploneorg.addonlisting/pull/22


to be completed:
* search functionality in filter_view
* 'view all' button of base_view leading to filter_view
* modal view of add-on

current status:  
filter_view
[[images/filter_view.png]]
[[images/filter_view1.png]]

base_view(displaying 10 elements each)
[[images/base_view.png]]