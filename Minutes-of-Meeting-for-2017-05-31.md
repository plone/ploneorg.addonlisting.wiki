_Meeting started at: 17:15 UTC_

Attendees:

* Alexander
* Kim 
* Pavi

---

# Status

Started with questions about current Implementation and where to find documentation about the PyPI:

* https://pypi.python.org/pypi it self has some Links about its API in the Infrastructure Part
* http://wiki.python.org/moin/PyPiJson
* https://wiki.python.org/moin/CheeseShopDev
* https://wiki.python.org/moin/CheeseShopTutorial

* https://packaging.python.org/distributing/#setup-py

Field should if not found in the documentation take from some typical Plone Packages:
https://pypi.python.org/pypi/Plone/json

# Question about Layout of and Impelmantation of ploneorg.addonlisting 

## Documentation

Documentation should go into the docs folder as Sphinx rst files.

## Permissions 

Question was how to destinguish between users and Persons of a possible currator team
We supposed to add specific permissions and maybe a workflow.

Links to documentation for that

* https://training.plone.org/5/mastering_plone/reusable.html 
* https://training.plone.org/5/mastering_plone/export_code.html#protect-fields-with-permissions
* https://docs.plone.org/develop/plone/security/standard_permissions.html#standard-permissions-and-roles


## Testing

* https://training.plone.org/5/mastering_plone/testing.html

## Git Workflow

Pavi should do feature branches on the https://github.com/plone/ploneorg.addonlisting repository and create early pull requests, mark them by label_in_progress for Work in Progress and label_ready for requesting us to merge the pull requests.

# Timeline

The Codeing Period has officially started, so it is time to get into producing pull requests

https://storage.googleapis.com/summerofcode-prod.appspot.com/gsoc/core_project/doc/5573047068131328_1491123931_ImprovingPlone.org.pdf?Expires=1496336880&GoogleAccessId=summerofcode-prod%40appspot.gserviceaccount.com&Signature=WkN9PFUbsahXJkADhvTX80P0eyGjNG2hAU6%2BM9pdbXlovm9dHX4iSTLJ86UdbeVef6ilajxtU1iPLPtnTe4L6N5HLO6g%2BrivYAkrF35xVaGs60JdcdQVyXiLOkkqeh7JutbSYayLdW1%2BmhyUen47TzuzBsDz0Do7oyM2rDnob58TZVI44ffkRxsubnttWTGYA2Q8GtrIiqXDkExPZu6XCJKapCcxlMGLzJIROS7MGcBjY9OAzGiVkqZHgJ18ojElgkeY3iy3XqjZcp7eCDs04V3OUbpzxz%2BTndKPNwSjcvB2uYYk7VU11L3A7TuI6jmQPPmiPTm6pFUtrEVYRTvrDg%3D%3D

# Tips from Kim and Alex

Stay simple and read a lot documentation and existing code form other plone packages on github.

---

_Meeting closed at: 17:35 UTC_