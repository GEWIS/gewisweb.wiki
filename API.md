This document is user documentation for accessing the website API.

Administration
==============
To obtain API access, first ask the web committee for an API token.

Logging in
==========
You don't need to authenticate separately when using an API token. You only need to include a `X-Auth-Token` header in every request.

Every API endpoint returns JSON.

API endpoints
=============

Photos
------
TODO

Activities
----------

### `/api/activity/list`
Returns a list with activities. Example:

```json
[{
    "id": 3,
    "name": "AC Geld Verbranden",
    "nameEn": "AC Burning Money",
    "beginTime": {
        "date": "2015-05-05 05:05:05.000000",
        "timezone_type": 3,
        "timezone": "Europe\/Berlin"
    },
    "endTime": {
        "date": "2015-05-06 05:05:05.000000",
        "timezone_type": 3,
        "timezone": "Europe\/Berlin"
    },
    "location": "GEWIS",
    "LocationEn": "GEWIS",
    "costs": "Gratisch",
    "costsEn": "Free",
    "description": "We gaan de GEWIS kas plunderen en al het geld verbranden!",
    "descriptionEn": "We\u0027re going to break open the GEWIS vault and burn all the money!",
    "attendees": [],
    "fields": 0
}, {
    "id": 4,
    "name": "BAC en AC integratie",
    "nameEn": "BAC and AC merger",
    "beginTime": {
        "date": "2015-05-05 05:05:05.000000",
        "timezone_type": 3,
        "timezone": "Europe\/Berlin"
    },
    "endTime": {
        "date": "2015-05-06 05:05:05.000000",
        "timezone_type": 3,
        "timezone": "Europe\/Berlin"
    },
    "location": "GEWIS",
    "LocationEn": "GEWIS",
    "costs": "\u221e",
    "costsEn": "\u221e",
    "description": "Voor deze fantastische prijs komt er de nieuwe innovatie bij GEWIS! De BAC de AC zullen zich samenvoegen tot een commissie!\r\n\r\nDit zorgt natuurlijk voor veel meer eenheid bij GEWIS en zal 100% meer (*) conflicten tussen commissies oplossen!\r\n\r\n(*) natuurlijk zal dit binnen commissies alleen maar meer conflict geven",
    "descriptionEn": "See the dutch version! We don\u0027t do english with this!",
    "attendees": [],
    "fields": 0
}]
```

### `/api/activity/view/:id`
Returns information about an activity with `id`.