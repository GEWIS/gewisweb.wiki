Goal
---
The main goal of the redesign of the activity module is to improve maintainability and reduce the amount of unnecessary duplication, in particular. This redesign should in principle not change any functionality, but make it easier to create other functionality later on, such as issues [#801](https://github.com/GEWIS/gewisweb/issues/801) (could use a better method for translations) or [#749](https://github.com/GEWIS/gewisweb/issues/749)+[#732](https://github.com/GEWIS/gewisweb/issues/732) (need to add a field to the activity model, which currently is far more complicated than it should be).



Model
---
The following diagram is a class diagram of the new models for the activity module.
**TODO: ADD DIAGRAM. Uploading an image can't be done via the web interface**

The main changes are:
 * `Activity` has been split into an `Activity`, containing the data of the actual activity and a `SubscriptionList`, containing the data of a possible subscription list. 
 * Fields that have a language associated with them, such as `name` and `nameEN`, are replaced by a single field of the class `LocalisedText`. The advantage of this change is that translations can be mostly ignored in the Service or Controller, reducing the complexity and repetition that currently results from handling translations in those places.

CRUD
----
Currently, there is some repetition in the 'description' of the activity model (e.g. how the activity creation form maps to the model), as it is currently done in both the form , the update action required for updating the activity and possibly some other places in the future. This repetition can be removed by creating an interface or something similar specifying creation, update and deletion of the activity in a method abstracting from the actual data-fields involved. The implementation of this 'interface' will specify the actual fields of the activity. I think that the usage of an appropriate Hydrator can help here, although it would probably have to be extended a bit, since the activity form doesn't directly map to the activity model.

