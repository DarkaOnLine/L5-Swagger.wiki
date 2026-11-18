Projects that work with L5-Swagger.

## openapi-introspector

[openapi-introspector](https://github.com/DerManoMann/openapi-introspector) builds the documentation from the application's routes. Every route in the `api` middleware group appears in the document with its path parameters, before a single attribute is written. Attributes add to a route's operation where the description matters, for example responses and request bodies.

It also adds what a route's middleware and parameters imply: a 401 and security requirements behind `auth`, a 404 for a parameter bound to a model, and the input and 422 of a form request.

```bash
composer require radebatz/openapi-introspector
```

Its `RoutesPlugin` is a swagger-php plugin, so with L5-Swagger 11.4.0, swagger-php 7.3 and openapi-introspector 1.5 or later it goes in the [`plugins`](https://github.com/DarkaOnLine/L5-Swagger/wiki/Configuration#plugins) scan option. In `config/l5-swagger.php`, under `defaults`:

```php
'scanOptions' => [
    'mode' => 'hybrid',
    'plugins' => [
        \Radebatz\OpenApi\Introspector\RoutesPlugin::class => [
            \Radebatz\OpenApi\Introspector\Routing\Laravel\LaravelAdapter::class => [],
        ],
    ],
],
```

A project using [spatie/laravel-data](https://github.com/spatie/laravel-data) adds `\Radebatz\OpenApi\Introspector\LaravelDataPlugin::class` to the same list, and its data objects become the schemas, request bodies and responses of the operations that use them. Before 1.5, the route plugin was called `IntrospectorPlugin`, and that name still works.

With older versions, it uses the `builder_factory` scan option, added in L5-Swagger 11.2.1:

```php
'scanOptions' => [
    'builder_factory' => \Radebatz\OpenApi\Introspector\Integrations\L5Swagger\BuilderFactory::class,
],
```

How to choose the routes, map guards to security schemes and customise the factory is in the introspector's [L5-Swagger guide](https://github.com/DerManoMann/openapi-introspector/blob/main/docs/l5-swagger.md).

## openapi-router

[openapi-router](https://github.com/DerManoMann/openapi-router) registers the Laravel routes from the attributes that document them, so the routes and the documentation cannot drift apart. It is the other direction from openapi-introspector: the attributes come first, and the routes follow from them.

It reads swagger-php's spec attributes (`OpenApi\Spec`) only, so L5-Swagger needs the `mode` scan option set to `hybrid` or `spec`, see [Modes](https://github.com/DarkaOnLine/L5-Swagger/wiki/Configuration#modes).

```bash
composer require radebatz/openapi-router
```

How to register the routes and cache them is in the router's [README](https://github.com/DerManoMann/openapi-router#readme).

## openapi-verifier

[openapi-verifier](https://github.com/DerManoMann/openapi-verifier) checks the responses in a project's tests against the documentation. A response that does not match its documented schema fails the test. It works with any documentation L5-Swagger generates, with or without the projects above.

```bash
composer require --dev radebatz/openapi-verifier
```

In a test case, with L5-Swagger's default paths:

```php
use Radebatz\OpenApi\Verifier\Adapters\Laravel\OpenApiResponseVerifier;

class UsersTest extends TestCase
{
    use OpenApiResponseVerifier;

    protected function setUp(): void
    {
        parent::setUp();

        $this->registerOpenApiVerifier(null, storage_path('api-docs/api-docs.json'));
    }
}
```

The documentation has to be generated before the tests run. The other adapters and how responses are matched are in the verifier's [README](https://github.com/DerManoMann/openapi-verifier#readme).
