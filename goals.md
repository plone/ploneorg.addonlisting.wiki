# Project Goals (GSoC) for ploneorg.addonlisting development

* Implement the following content types:
  *  AddOn
     * To represent each add-on
     * Schema fields can be
       * name
       * description
       * status (normal, curated, blacklisted)
       * supported Plone versions
       * categories
     * BrowserView will have different representation for add-ons based on status
  * AddOnFolder
    * To represent the listing of add-ons.
    * It will be of type folderish.
    * BrowserView will have the capability to filter the add-ons based on its fields.
* CLI script will be written to update the list of add-ons with new data from pypi. It would be
used for a cron job on the setup.
* Documentation will be done about the add-on and about the requirements for Plone add-ons to be found on pypi and automatically updated in plone.org.
* Tests will be written to show that all content models, views and scripts are working.
