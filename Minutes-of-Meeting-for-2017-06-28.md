_Meeting started at: 17:15 UTC_

Attendees:

* Alexander
* Kim
* Pavi

---

Feedback Meeting mid on Coding Week 5 (2017-06-27 - 2017-07-03)

# Status Report:

Pavi reported that she has been sick this week with fever, so no daily update for that time.

Pavi thinks she is ready with the basic browser views including filter possibilities. ![Filter Browser View](https://files.gitter.im/plone/ploneorg.addonlisting/4GAN/filter.png) Open for now is the finalized styling to also move the filter components to the right.

Pavi has already started with the CLI parts. There are questions about the current state of the existing implementation and what is needed. Alex mention that cli.py is a wrapper around existing methods in utils.py that will update the addon listing are also used by the corresponding browser views. The necessary entry points in setup.py and definition of cli arguments are completely missing at the moment. plone.versioncheck could be a good starting point to look at to see how cli scripts could be written.

# Organisational Part 1:

## Evaluation Phase 1:

Alexander requested to review the rating question together as it is important to have a good self awareness. We discussed the rating that will be done. Alexander will today fill and submit the form.

## Discussion on Schedule and Goals

We reviewed schedule, seeing that we are a bit behind the schedule, as tests and documentation still seems to be missing, and there was no time for review the current commits (just happen less than 1 hour before meeting). We as mentors don't see any larger problems that Pavi will not be able to complete the project, as she is learning very quickly and doing good work, so no need to adjust the goals at the moment.

## Discussion on Expectations and Procedures

Short explanations on written and unwritten rules in projects and internship / university / educational situations like this program.

It is a must for Pavi to commit at least once per day, and inform early if there are problems or blockers, like being sick. 
The mentors needs to be informed of progress.

# Questions and Answers

Few points about discussion if there is a need for two separate vocabularies for two almost identical fields (pypi_current_state and current_state, the manual override value for curated add-ons). Alexander implemented it some time ago based on others' advice but from our point of view today the two fields should be changed to use the same vocabulary.  

# Organisational Part 2:

* The upcoming Midsummer Sprint Finland is an excellent opportunity to discuss with a larger group some of the project's questions. We will schedule the next meeting so that this group could give Pavi direct feedback, therefore it is necessary to move the time earlier. We will discuss the actual timeslot next week via Gitter.

---

_Meeting closed at: 18:00 UTC_