Use assertions
=====

Rules
-------
```php
$acl->allow('user', 'activity', 'view');
$acl->allow('user', 'activity', 'edit', new UserInActivityOrganAssertion());
```

Check
-------
```php
$acl->isAllowed($user, $activity, $edit);
```

Organ as role 1
======

Rules
------
```php
$acl->allow('wc', 'activity_32', 'edit');
$acl->allow('ac', 'activity_64', 'edit');
$acl->allow('getaart', 'activity_37', 'edit');
// etc. etc. etc. for all activities
```

Check
-------
```php
$acl->isAllowed($user, $activity, $edit);
```

Organ as role 2
======

Rules
------
None.

Check
-------
```php
$acl->allow($activity->getOrgan(), $activity, 'edit');
$acl->isAllowed($user, $activity, 'edit');
```