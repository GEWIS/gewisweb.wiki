Om te beginnen is het handig om te kijken naar de [ACL documentatie van Zend Framework](http://framework.zend.com/manual/current/en/modules/zend.permissions.acl.intro.html). Zodat je een idee hebt van hoe de ACL werkt.


Configuratie
==========
Om voor je module de ACL te configureren, maak je een key in de ServiceManager aan die dit doet. Deze noem je `<module>_acl`. Hierin doe je de volgende dingen:

- Je baseert de ACL op de globale ACL (`'acl'`), of de ACL van een andere module.
- Je voegt alle resources voor de module toe (een vuistregel hiervoor is om voor elke Service een resource toe te voegen).
- Je configureert voor alle resources, wie welke privileges heeft.
- Daarna return je de ACL.

Roles
-------

De volgende roles zijn beschikbaar:

- `admin`
- `user`
- `guest`
- `active_member`
- `sosuser`
- `apiuser`
- `tueguest`

Check voor een up-to-date lijst van rollen altijd even de code.

Standaardrechten
---------------------
Standaard hebben users met de `admin` role alle rechten. In de basis hebben users verder geen enkele rechten. Als je een admin ergens toch geen rechten toe wilt geven, moet je dit dus specifiek met `$acl->deny()` aangeven.

Alle rechten die je aan de `guest` user geeft, heeft de `user` role automatisch ook. 

Voorbeeld
------------

```php
// in the service definition
'decision_acl' => function ($sm) {
    $acl = $sm->get('acl');

    // add resources for this module
    $acl->addResource('organ');

    $acl->allow('guest', 'organ', 'list')
    $acl->allow('user', 'organ', array('view', 'viewMembers'));

    // admins are not allowed to delete organs
    $acl->deny('admin', 'organ', 'delete');

    return $acl;
},
```

(dit zit dus in de ServiceManager configuratie, welke je in je Module class kunt vinden)

Gebruik
======

In de basis, werkt het checken van rechten op de volgende manier:

```php
// obtain the ACL for this module
$acl = $sm->get('decision_acl');

// obtain the role of the current user
$userRole = $sm->get('user_role');

// check if the user is allowed to do this operation
if (!$acl->isAllowed($userRole, 'decision', 'delete')) {
	// this will reroute the user to a 403 page (you should use translation here)
	throw new \User\Permissions\NotAllowedException(
		'Not allowed to view admin interface'
	);
	// note that this is not the only way to deal with this
}
```


Waar te gebruiken
----------------------
Het beste is om deze checks in de Service te implementeren. Hier gaat namelijk alle data doorheen. En het belangrijkste van de ACL is datatoegang. Door dus al deze checks te implementeren in de Services, is het ook makkelijker te zien als deze checks ergens vergeten zijn.

### `AbstractAclService`
Om dit makkelijker te maken, kun je je service de [`Application\Service\AbstractAclService`](https://github.com/GEWIS/gewisweb/blob/master/module/Application/src/Application/Service/AbstractAclService.php) laten extenden.

Hiervoor moet je de `getAcl()` en de `getDefaultResourceId()` methoden implementeren. De `getAcl()` methode moet de ACL van jouw module uit de service manager halen. En de `getDefaultResourceId()` methode moet de resource ID van de service returnen. Voor een voorbeeld, zie [`Education\Service\Exam`](https://github.com/GEWIS/gewisweb/blob/master/module/Education/src/Education/Service/Exam.php).

De `AbstractAclService` heeft een `isAllowed()` methode, waar je in de basis alleen een privilege aan hoeft te geven. Deze roept dan zelf de ACL (die je in `getAcl()` ophaalt) aan met de juiste role en resource (degene gedefinieerd in `getDefaultResourceId()`).

#### Voorbeeld

```php
// check of de huidige gebruiker de 'view' privilege heeft op de resource
$this->isAllowed('view');

// check of de huidige gebruiker de 'edit' op de 'exam' resource
$this->isAllowed('edit', 'exam');
```


Access Denied
-------------------
Als je constateerd dat een gebruiker bepaalde data niet mag manipuleren, of dat de gebruiker bepaalde data niet mag zien, zijn er meerdere mogelijkheden.

### Gooi de juiste exception
Het meest voorkomende is dat er om data gevraagd wordt waar de gebruiker helemaal geen toegang tot heeft. In dat geval is het aan te raden om de exception `User\Permissions\NotAllowedException` te throwen. Als deze nergens opgevangen wordt, zal de website de 403 pagina tonen, met de message die aan de Exception gegeven is. Vergeet niet om deze message door `translate()` te halen!

#### Voorbeeld

```php
if (!$this->isAllowed('upload')) {
    $translator = $this->getTranslator();
    throw new \User\Permissions\NotAllowedException(
        $translator->translate('You are not allowed to upload exams')
    );
}
```

Ook is het mogelijk om deze Exception in de controller op te vangen en dan besluiten om iets anders te doen.

### Geef minder data
In sommige gevallen wil je een gebruiker niet toestaan om alle data te bekijken. Een voorbeeld hiervan is de [commissiepagina](https://gewis.nl/vereniging/commissies.php) op de huidige website. Niet-ingelogde gebruikers zien hier een lijst van alle commissies. Ingelogde gebruikers kunnen ook de leden van deze commissies zien.

Oftewel, in de Service waar je de data ophaalt, kun je besluiten om niet alle data terug te sturen.

ACL in views
-----------------------

Soms kan het handig zijn om ACL checks toe te voegen in views. Bijvoorbeeld om te besluiten of een knop moet worden weergegeven of niet. Hierbij is het natuurlijk belangrijk dat er altijd ook een check in de service zit. Laat niets afhangen van de views! ACL checks uitvoeren in de views kan met behulp van de ACL view helper.

#### Voorbeeld
```php
if($this->acl('activity_acl')->isAllowed('activity', 'create')) {
    // Show activity creation button
}
```
Uitgebreide ACL features
=============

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