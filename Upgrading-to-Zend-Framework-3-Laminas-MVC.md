Before upgrading to a newer PHP version we must first upgrade our Zend Framework version. This will also allow an easier transition path for eventually using Laminas MVC (or rewriting in another framework such as Laravel).

We cannot directly upgrade to ZF 3 or Laminas MVC. Using the Laminas MVC upgrade utility most of the project can be converted to use everything in the Laminas namespace, however, fundamental changes from ZF 3 cannot be automatically applied to our ZF 2 codebase.

Below follows a list of important things we must change.

## Factories
Our usage of [`getServiceLocator()`](https://github.com/GEWIS/gewisweb/search?p=5&q=getServiceLocator) is considered _bad_ behaviour. To resolve this we must create an `Factory` for each `Controller`, in which we can inject the necessary components. Instead of creating a `Factory` for each `Controller` we can probably use one `Factory` per module to prevent unnecessary overhead (**not** an `AbstractFactory`).

## Abstract / Legacy Service
It is unclear to me if we really need this specific service, but `Application\Service\Legacy` uses `AbstractService` which implements `Zend\ServiceManager\ServiceManagerAwareInterface`. Similar to what is written above, this needs to change to `Factory` injection.

(more to be added)