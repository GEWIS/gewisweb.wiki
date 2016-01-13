This document is user documentation for accessing the website API.

Administration
==============
To obtain API access, first ask the web committee for an API token.

Logging in
==========
You don't need to authenticate separately when using an API token. You only need to include a `X-Auth-Token` header in every request.

API endpoints
=============

Photos
------
TODO

Activities
----------

### `/api/activity/list`
Returns a list with activities.

### `/api/activity/view/:id`
Returns information about an activity with `id`.