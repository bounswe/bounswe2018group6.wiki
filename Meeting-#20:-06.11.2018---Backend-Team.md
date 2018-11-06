# Details
* **Date:** Tuesday Nov 6, 2018
* **Time:** 16:00 - 17:02
* **Location:** Boğaziçi University North Campus, Computer Engineering Building, Student Lounge

## Attendees
* [Abdurrahman Dilmaç](https://github.com/bounswe/bounswe2018group6/wiki/Abdurrahman-Dilmaç)
* [Fatih Maytalman](https://github.com/bounswe/bounswe2018group6/wiki/Fatih-Maytalman)
* [Mert Aközcan](https://github.com/bounswe/bounswe2018group6/wiki/Mert-Aközcan)

# Agenda
* Location
* Annotations
* API documentation
* Email
* Tag
* Search
* Database access for frontend and android teams


# Discussion
* [#96: Meeting Time (Backend)](https://github.com/bounswe/bounswe2018group6/issues/96) Meeting time for backend team will be Tuesdays at 16:00.
* [#77: Do research on Google Maps / Places API](https://github.com/bounswe/bounswe2018group6/issues/77) Google Place was suggested. Design and decision is left to Frontend and Android Teams.
* [#89:](https://github.com/bounswe/bounswe2018group6/issues/89) [Anıl Seyrek](https://github.com/bounswe/bounswe2018group6/wiki/Anıl-Seyrek) was expected to make a presentation on annotations, yet didn't show up.
* [#90:](https://github.com/bounswe/bounswe2018group6/issues/90) There has not been no common agreement on API documentation, since almost all libraries requires developers to write request and response data themselves. Our backend team decided using Postman documentation.
* [#92:](https://github.com/bounswe/bounswe2018group6/issues/92) Email service will be implemented using a differend Django app and a very basic template.
* [#102: Apply GenericRelations to Tag model](https://github.com/bounswe/bounswe2018group6/issues/102) `GenericRelations` will be applied to Tags for `Event` and `User`. No additional API endpoint will be implemented, `PUT` and `PATCH` are enough.
* [#91:](https://github.com/bounswe/bounswe2018group6/issues/91) We will be using Django REST Framework's search feature.
* [#119: Clarification and Discussion For Search Functionality](https://github.com/bounswe/bounswe2018group6/issues/119) [Fatih Maytalman](https://github.com/bounswe/bounswe2018group6/wiki/Fatih-Maytalman) will be make clarifications and some research on what fields to search on and make some a presentation.
* [#104: Improve API data validation in serializers](https://github.com/bounswe/bounswe2018group6/issues/104) `KeyError`s are fixed, yet there are some little problems that'll be covered completely in the issue [#118: API Error Response, Serializer and Validator Improvement](https://github.com/bounswe/bounswe2018group6/issues/118).
* [#120: Django Admin implementation](https://github.com/bounswe/bounswe2018group6/issues/120) Project models will be registered to Django Admin system to enable frontend and android teams reach the database in a pretty way. [Abdurrahman Dilmaç](https://github.com/bounswe/bounswe2018group6/wiki/Abdurrahman-Dilmaç) wil be doing this.

# Tasks
One can refer [issues](https://github.com/bounswe/bounswe2018group6/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3ABack-End) for tasks.