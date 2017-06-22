_Meeting started at: 17:00 UTC_

Attendees:

* Alexander
* Kim
* Pavi

---

Feedback Meeting mid on Coding Week 4 (2017-06-19 - 2017-06-23)

# Status

Pavi has written her [mid week report](https://github.com/plone/ploneorg.addonlisting/wiki/week-4), nice screenshot of the current state and work report.

Pavi encountered what she initially thought was a problem with the JavaScript registry but after a screen sharing session we observed that the JS registry was correctly serving her JS, and then we found and resolved the problem, which was the result of a changed CSS ID.

There are a few Plone specific JavaScript Helpers that could help with the modal dialog:
* http://plone.github.io/mockup/dev/#pattern/modal
* or older approach https://docs.plone.org/4/en/develop/addons/javascript.html#id11

For the image here is a example:

    <figure tal:define="scales addon/@@images;
                        image python: scales.scale('image', scale='thumb');"
            tal:condition="image">
        <img tal:replace="structure python:image.tag() if image else None"/>
        <figcaption tal:content="addon/image_caption">Caption</figcaption>
     </figure>




# Organisational 

* Next week is first Evaluation Phase. So far the progress seems good, the question for evaluation are ok, I will give a pass for the first phase, but you should at least push once per day the code you are working on. As we need to see your progress.

Next Meeting Wednesday 28.06.2017 17:00 UTC

---

_Meeting closed at: 17:35 UTC_