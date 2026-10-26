Projects that work with L5-Swagger.

## openapi-introspector

[openapi-introspector](https://github.com/DerManoMann/openapi-introspector) builds the documentation from the application's routes. Every route in the `api` middleware group appears in the document with its path parameters, before a single attribute is written. Attributes add to a route's operation where the description matters, for example responses and request bodies.

It also adds what a route's middleware and parameters imply: a 401 and security requirements behind `auth`, a 404 for a parameter bound to a model, and the input and 422 of a form request.

It uses the `builder_factory` scan option, added in L5-Swagger 11.2.1:

```bash
composer require radebatz/openapi-introspector
```

In `config/l5-swagger.php`, under `defaults`:

```php
'scanOptions' => [
    'builder_factory' => \Radebatz\OpenApi\Introspector\Integrations\L5Swagger\BuilderFactory::class,
],
```

How to choose the routes, map guards to security schemes and customise the factory is in the introspector's [L5-Swagger guide](https://github.com/DerManoMann/openapi-introspector/blob/main/docs/l5-swagger.md).
