# Examples

The examples on this page document a small pet store API: pets are listed and shown without a login, and stored with a Sanctum token. They use spec attributes, `use OpenApi\Spec as OA;`, in `hybrid` mode, the default since L5-Swagger 12.0. Installing L5-Swagger and a first `php artisan l5-swagger:generate` are on [Getting Started](https://github.com/DarkaOnLine/L5-Swagger/wiki/Getting-Started).

Classic attributes (`OpenApi\Attributes`) and docblock annotations keep working in `hybrid`, beside spec attributes in the same project. swagger-php's [migrating to spec attributes](https://zircote.github.io/swagger-php/guide/migrating-to-spec.html) guide covers moving them over.

Each file sits under `app`, the directory L5-Swagger scans by default (`paths.annotations`).

## The document

One class holds what belongs to the document as a whole: the `Info`, the servers and the security schemes. It needs no code of its own.

```php
<?php

namespace App\OpenApi;

use OpenApi\Spec as OA;

#[OA\Info(title: 'Pet Store API', version: '1.0.0')]
#[OA\Server(url: L5_SWAGGER_CONST_HOST)]
#[OA\Security\Scheme\Http(component: 'sanctum', scheme: 'bearer')]
class OpenApi
{
}
```

`L5_SWAGGER_CONST_HOST` is a PHP constant that L5-Swagger defines from the `constants` config before the scan, so the server URL can come from `.env`. Any other constant can be added there the same way, see [Configuration](https://github.com/DarkaOnLine/L5-Swagger/wiki/Configuration).

## A prefix for the API routes

Routes in `routes/api.php` get the `/api` prefix. A `PathItem` on a base controller adds it to every operation below it, so the paths in the attributes match the paths in the route files:

```php
<?php

namespace App\Http\Controllers;

use OpenApi\Spec as OA;

#[OA\PathItem(prefix: '/api')]
abstract class ApiController extends Controller
{
}
```

A `PathItem` on the controller itself adds its own prefix, after the parent's, and the tags for all of its operations. The `PetController` below declares `/pets`, so its operations end up under `/api/pets`.

`PathItem` can also carry responses and parameters shared by all operations below it, see [PathItem](https://zircote.github.io/swagger-php/guide/spec-attributes.html#pathitem).

## API resources

A `JsonResource` builds its array in `toArray()`, which swagger-php does not read. The schema goes on the resource class, with the properties listed:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;
use OpenApi\Spec as OA;

#[OA\Schema(
    component: 'Pet',
    required: ['id', 'name'],
    properties: [
        new OA\Property(property: 'id', schema: new OA\Schema(type: 'integer')),
        new OA\Property(property: 'name', schema: new OA\Schema(type: 'string')),
        new OA\Property(property: 'tag', schema: new OA\Schema(type: 'string', nullable: true)),
    ],
)]
class PetResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return ['id' => $this->id, 'name' => $this->name, 'tag' => $this->tag];
    }
}
```

`component: 'Pet'` names the schema in the document. Without it, the class name is used, here `PetResource`.

## Form requests

The same goes for a `FormRequest` and its validation rules. The schema on the request class describes the request body:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use OpenApi\Spec as OA;

#[OA\Schema(
    required: ['name'],
    properties: [
        new OA\Property(property: 'name', schema: new OA\Schema(type: 'string', maxLength: 255)),
        new OA\Property(property: 'tag', schema: new OA\Schema(type: 'string', nullable: true)),
    ],
)]
class StorePetRequest extends FormRequest
{
    public function rules(): array
    {
        return ['name' => 'required|string|max:255', 'tag' => 'nullable|string'];
    }
}
```

## Validation errors

Laravel answers a failed validation with `422` and a `message` and an `errors` map. A plain class describes that once. Here the types come from the PHP declarations and the docblock:

```php
<?php

namespace App\OpenApi;

use OpenApi\Spec as OA;

#[OA\Schema]
class ValidationError
{
    #[OA\Property]
    public string $message;

    /** @var array<string, list<string>> */
    #[OA\Property]
    public array $errors;
}
```

## The controller

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\StorePetRequest;
use App\Http\Resources\PetResource;
use App\Models\Pet;
use App\OpenApi\ValidationError;
use OpenApi\Spec as OA;

#[OA\PathItem(prefix: '/pets', tags: ['pets'])]
class PetController extends ApiController
{
    #[OA\Operation\Get(path: '', operationId: 'listPets')]
    #[OA\Parameter\Query(name: 'page', schema: new OA\Schema(type: 'integer', minimum: 1))]
    #[OA\Response(response: 200, description: 'A page of pets', content: new OA\Schema(
        properties: [
            new OA\Property(property: 'data', schema: new OA\Schema\Items(ref: PetResource::class)),
            new OA\Property(property: 'links', schema: new OA\Schema(type: 'object')),
            new OA\Property(property: 'meta', schema: new OA\Schema(type: 'object')),
        ],
    ))]
    public function index()
    {
        return PetResource::collection(Pet::paginate());
    }

    #[OA\Operation\Post(path: '', operationId: 'storePet', security: [
        new OA\Security\Requirement(scheme: 'sanctum'),
    ])]
    #[OA\RequestBody(required: true, content: new OA\Schema\Ref(StorePetRequest::class))]
    #[OA\Response(response: 201, description: 'The new pet', content: new OA\Schema\Ref(PetResource::class))]
    #[OA\Response(response: 422, description: 'The request is invalid', content: new OA\Schema\Ref(ValidationError::class))]
    public function store(StorePetRequest $request)
    {
        return new PetResource(Pet::create($request->validated()));
    }

    #[OA\Operation\Get(path: '/{pet}', operationId: 'showPet')]
    #[OA\Response(response: 200, description: 'The pet', content: new OA\Schema\Ref(PetResource::class))]
    #[OA\Response(response: 404, description: 'No such pet')]
    public function show(
        #[OA\Parameter\Path(name: 'pet', schema: new OA\Schema(type: 'integer'))]
        Pet $pet,
    ) {
        return new PetResource($pet);
    }
}
```

- `index()` returns a paginated resource collection. Laravel wraps the items in `data`, beside `links` and `meta`, and the response schema says so.
- `store()` takes the form request as the request body, and answers `201` with the pet or `422` with the validation error. Its `security` names the Sanctum scheme, so Swagger UI asks for a token.
- `show()` uses route model binding. The path parameter is declared on the argument, with its type, since the argument's type is the model.

`content:` takes a bare schema here. The media type is filled in as `application/json`, see [A schema as content](https://zircote.github.io/swagger-php/guide/spec-attributes.html#a-schema-as-content).

## More

swagger-php's guide covers everything else, with examples for each:

- [Spec attributes](https://zircote.github.io/swagger-php/guide/spec-attributes.html): schemas, operations, parameters, security and the shortcuts.
- [Augmentation](https://zircote.github.io/swagger-php/guide/augmentation.html): what is inferred from types and docblocks.
- [Examples](https://zircote.github.io/swagger-php/guide/examples.html): complete APIs, among them the petstore.
