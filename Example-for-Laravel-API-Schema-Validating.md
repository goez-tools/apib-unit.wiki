Add `justinrainbow/json-schema` to project:

```bash
$ composer require justinrainbow/json-schema --dev
```

Then add `tests/JsonSchemaTest.php`:

```php
<?php

namespace Tests;

use Goez\ApibUnit\Apib;
use Goez\ApibUnit\Endpoint;
use Illuminate\Foundation\Testing\DatabaseMigrations;
use JsonSchema\Validator;
use Tests\TestCase;

class JsonSchemaTest extends TestCase
{
    use DatabaseMigrations;

    protected function setUp(): void
    {
        parent::setUp();
        $this->artisan('db:seed');
    }

    /**
     * @test
     * @dataProvider endpointInfoProvider
     * @param Endpoint $endpoint
     */
    public function it_should_get_valid_response(Endpoint $endpoint): void
    {
        // Validate first example of endpoint
        $example = $endpoint->getExamples()[0];
        $exampleRequest = $example->getRequests()[0];
        $exampleResponse = $example->getResponses()[0];

        $body = json_decode($exampleRequest->getBody(), true) ?? [];
        $response = $this->call($endpoint->getMethod(), $endpoint->getUri(), $body, $exampleRequest->getHeaders());
        $response->assertStatus($exampleResponse->getStatusCode());

        $validator = new Validator;
        $content = json_decode($response->getContent());
        $schema = $exampleResponse->getSchema();

        $validator->coerce($content, $schema);
        $this->assertTrue($validator->isValid());
    }

    /**
     * @return array
     * @throws \Exception
     */
    public function endpointInfoProvider(): array
    {
        $apib = new Apib('/path/to/api-doc.apib');
        $endpoints = $apib->getEndpoints();
        return collect($endpoints)
            ->mapWithKeys(function (Endpoint $endpoint) {
                return [$endpoint->getName() => [$endpoint]];
            })
            ->toArray();
    }
}
```