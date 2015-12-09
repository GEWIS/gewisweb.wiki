Sinds PR #292 zijn er uitgebreidere rechten mogelijk met de ACL. Met behulp van de database krijgen bestuurders automatisch administrator rechten. En kun je via ACL regels checken of een gebruiker lid is van een orgaan.

Organen check
=============

Hiervoor moet je je model een klein beetje uitbreiden. De model waar deze rechten op van toepassing zijn, moet de `User\Permissions\Resource\OrganResourceInterface` implementeren. Deze extend van de `ResourceInterface` van de ACL zelf. Je moet dus de `getResourceId()` en `getResourceOrgan()` methoden implementeren.

Als voorbeeld heb je een activiteit model. Hierbij zou `getResourceId()` gewoon `activity` returnen. En `getResourceOrgan()` returned een `Decision\Model\Organ`. Namelijk, het orgaan wat rechten heeft over dat model.

Nu kun je de volgende rule toevoegen:

```php
use User\Permissions\Assertion\IsOrganMember;

/* ... */

$acl->allow('user', 'activity', 'edit', new IsOrganMember());
```

En kun je als volgt checken of een user de rechten heeft om deze activiteit te editen:

```php
// $user komt uit de ServiceManager service 'user_role'
// $activity implementeert dus User\Permissions\Resource\OrganResourceInterface
$acl->isAllowed($user, $activity, 'edit');
```

Dit zal allowed zijn, als `$user` in het orgaan zit dat `$activity->getResourceOrgan()` returned.