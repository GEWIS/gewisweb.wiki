To make sure the code stays clean and not everyone does things their own way, we have decided to setup style guidelines regarding conventions and standards when contributing to our codebase.

## PHP Standards Recommendations (PSR)
[PSR](https://www.php-fig.org/)s are the de facto standard when it comes to programming in PHP. We follow [PSR-1](https://www.php-fig.org/psr/psr-1/) and [PSR-12](https://www.php-fig.org/psr/psr-12/) with some additional MUSTs.

### Compound Namespaces (group_import)
Compound namespaces MUST have a trailing comma:
```php
<?php

use Doctrine\ORM\Mapping\{
    Column,
    Entity,
    GeneratedValue,
    Id,
    JoinColumn,
    ManyToOne,
};
```

And the following would **not** be allowed:

```php
<?php

use Doctrine\ORM\Mapping\{
    Column,
    Entity,
    GeneratedValue,
    Id,
    JoinColumn,
    ManyToOne};
```

### Argument/Parameter Lists (trailing_comma_in_multiline)
When argument/parameter lists are split across multiple lines they MUST have a trailing comma. This applies to function/method calls and declarations:

```php
<?php

namespace Vendor\Package;

class ClassName
{
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = [],
    ): void {
        $arg1->anotherLongMethodName(
            $arg3,
            'value',
        );
    }
}
```

And the following would **not** be allowed:

```php
<?php

namespace Vendor\Package;

class ClassName
{
    public function aVeryLongMethodName(
        ClassTypeHint $arg1,
        &$arg2,
        array $arg3 = []
    ): void {
        $arg1->anotherLongMethodName(
            $arg3,
            'value'
        );
    }
}
```

When using the `#[SensitiveParameter]` attribute, it MUST be on a separate line:

```php
<?php

namespace Vendor\Package;

class ClassName
{
    public function sensitiveMethod(
        #[SensitiveParameter]
        string $someParameter,
        #[SensitiveParameter]
        object $object,
    ): void {
```

```php
<?php

namespace Vendor\Package;

class ClassName
{
    public function sensitiveMethod(
        #[SensitiveParameter]
        string $parameter,
    ): bool {
```

### Named Arguments
When using named arguments for a function call, arrays MUST **not** be expanded. This preserves readability:

```php
$this->acl->allow(
    roles: 'guest',
    resources: 'company',
    privileges: ['viewBanner', 'viewFeatured'],
);
```

```php
#[OneToOne(
    targetEntity: CompanyLocalisedText::class,
    cascade: ['persist', 'remove'],
    orphanRemoval: true,
)]
#[JoinColumn(
    name: 'description_id',
    referencedColumnName: 'id',
    nullable: false,
)]
protected CompanyLocalisedText $description;
```

### Control Structures
Conditions in control structures MUST be written in Yoda style:

```php
if (null === $value) {
```

And the following would not be allowed:

```php
if ($value === null) {
```

### Operators
Identical comparison MUST be used, unless type juggling is necessary:
```php
if (null === $value) {
```

And the following would not be allowed:

```php
if (null == $value) {
```