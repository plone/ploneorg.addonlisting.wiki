May 22-26

I continued reading the docs and the existing codebase. 

AddOn and AddOnFolder are the two main content types defined, whose fields are as follows:

#### AddOn:
* title
* description
* text
* curated
* blacklisted
* curated_status
* addon_type
* pypi_data
* current_version
* pypi_status
* supported_framework_versions
* supported_python_versions
* keywords
* author_name
* author_email
* maintainer_name
* maintainer_email
* docs_link
* bugtracker_link
* versions (supported plone versions)

#### AddOnFolder
* query_classifier(to query pypi classifiers)
* framework_name
* framework_version_mapping
* python_version_mapping
* add_categories (add-on categories to assign to an addon)

I prepared some mockups to discuss about the design of addonlisting and they were posted in the forum. Also, I divided the project outline into smaller issues and subtasks in this repository. There was a weekly meeting on wednesday, the minutes for which can be found in this wiki.
