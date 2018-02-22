Purpose
---
This document intends to describe the steps required for a redesign of the activity module and some related components. The purpose of the redesign is to drastically increase the maintainability of the activity module, to simplify the addition of new features and to remove most of the technical debt that has crept into the module over time.

Concepts
---
Currently, the high-level concept of an _activity_ is combination of an event with time, place and other properties **and** a subscription list. While the combination of these concepts makes sense as they're most often used in conjunction, the consequence is that an activity is a very complicated code artifact, which increases the complexity of this project. 

An additional issue is that at times we're only interested in the 'event' portion. The problem is that there are other concepts, such as news and announcements that are fairly similar to the 'event' portion, but where activities must be treated specially. In theory, this should be unnecessary, so this increases the complexity needlessly as well.

Therefore, I propose to split the concept of activity, to be able to reason more clearly about them. Note that the module name can remain unchanged, as we can consider this module precisely the point where to two new concepts meet. The concept of activity will remain to have merit, but only as the combination of its disjoint components.
>Proposal A1: The concept of _activity_ will be split into the concepts of _event_ and _subscription-list_

Models
---
The split made at the conceptual level should influence the construction of our models. Currently, the Activity model in `module/Activity/src/Activity/Model/Activity.php` and its related functions (split over several service files) have a large complexity. The model on its own already has 26 data-fields, some referring to other models. 

Apart from splitting this into event and subscription list, it might be a good idea to distribute the data-fields that will most likely be given to subscription-list conceptually grouped over multiple models, to reduce the size of the individual models. This should be done carefully, as their is a direct link between the models and the Doctrine DBAL, but I think we can do more to make the models simpler than currently has been done. 
>Proposal A2: The models _event_ and _subscription-list_ will be created. Ideally, the event model will be reused/integrated with the similar NewsItem model (`module/Frontpage/src/Frontpage/Model/NewsItem.php`)

>Proposal A3: The models for _event_ and _subscription-list_ will be split into multiple models of related concepts until the final models have a manageable size.

Another issue that can be solved at the model level is translation. Currently, to increase abstraction and decrease code duplication at the View/Controller layer, the service layer constructs 'translated' activity models, that have their fields populated with the requested language, if available (if not, the entry of the default language can be provided) ('default' is perhaps a bad name, as this is not a fixed language, in fact. I will use this term regardless, as 'other' language sounds awful). The implementation of this was rather hackish and has eventually contributed to the complexity involved in adding fields to the activity
and managing the dependencies resulting from them to the point that this has become nearly unmaintainable. In fact, this issue is the main incentive for this redesign.
>Proposal A4: The abstraction of a _translated view_ of an activity (or event/subscription list) will be provided by the model. In particular, there will be a function that provides such a view given a language. Optionally, there will be a method to indicate that the requested language is unavailable for a field and has been given the default language instead.

However, the translation is not the only dependency of the activity model that complicates our business. An activity must support to be
1. Created.
2. Stored. (This is mostly done by the DBAL in definition of the model)
3. Approved by an admin. 
4. Displayed. (This part requires translation)
5. Subscribed to.
For points 1-4, all fields of the activity model are dependencies and currently each of those components must be updated when adding a new field to an activity. (this has happened multiple times and it _should_ be a simple operation). 

So, to reduce complexity, we must construct these components as generically and oblivious to the fields in activity as possible. I see plenty possibilities to do so in points 1,3,4 (2 _is_ the activity, in a sense. An object cannot be oblivious to itself) In the view, there are portions that quite specifically request a certain field. However, a view for displaying _all_ fields of the activity, or a certain group of fields can be constructed to be fairly oblivious to the activity.
>Proposal A5: Creation, admin interaction and display of activities will be redesigned to be as oblivious as possible to the fields in the activity. 

Service
---
The redesign of the models will have consequences for the services. These should be updated to use the features provided by the redesigned models to become more simple. I cannot and should not anticipate the particular consequences, but it is good to be aware that this should be done once the behavior of the models is clear.
>Proposal A6: The service layer will be updated to make the best, logical use of the newly constructed models. Extra notice should be given to the integration of NewsItems and events.

Controller
---
Most parts of the controllers won't have to be changed, as the service layer will take most of the 'impact' from the change models. Nevertheless, some changes will be necessary.
>Proposal A7: The relevant controllers and forms(!) will be updated to make the best use of the updated service and model layer

View
---
The view will likely require more changes, as well as more abstraction to become more oblivious to the activity fields.
>Proposal A8: The relevant views will be updated to conform with the previous proposals in this document.

Management
---
This redesign process will likely be resource intensive and take a lot of time. Therefore, there should be a (single) person responsible for this process and the vision for the redesign. Of course, all comments and suggestions will listened to and are open for discussion, but eventually, someone must 'cut the knot'.
>Proposal A9: I, Martijn Struijs, can be responsible for the vision of this redesign process. 

Furthermore, we should postpone significant new features to this module until we're finished with this redesign as those efforts are likely counter-productive. It might be a good idea to plan this process in the summer, when requests for new features or bugfixes are likely to be the least urgent.
>Proposal A10: No new features will be added to the activity module during the redesign, unless they are urgent and important. The implementation of those features shall be considered 'hacky' and re-implementing them will be added to the tasks required to complete the redesign

Notes
---
When I write 'will' in a Proposal, this can be interpreted as a 'must-have'. The proposals themselves can become figureheads for issues, but there will likely have to come more detailed issues to complete all proposals (perhaps they should be milestones?)