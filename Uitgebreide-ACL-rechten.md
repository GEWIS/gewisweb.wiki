Sinds PR #292 zijn er uitgebreidere rechten mogelijk met de ACL. Met behulp van de database krijgen bestuurders automatisch administrator rechten. En kun je via ACL regels checken of een gebruiker lid is van een orgaan.

Organen check
=============

Hiervoor moet je je model een klein beetje uitbreiden. De model waar deze rechten op van toepassing zijn, moet de `User\Permissions\Resource\OrganResourceInterface` implementeren. Deze extend van de `ResourceInterface` van de ACL zelf. Je moet dus de `getResourceId()` en `getResourceOrgan()` methoden implementeren.

Als voorbeeld heb je een activiteit model. Hierbij zou `getResourceId()` gewoon `activity` returnen. En `getResourceOrgan()` returned een `Decision\Model\Organ`. Namelijk, het orgaan wat rechten heeft over dat model.