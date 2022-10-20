## Contract testing with Pact
* [Pact](https://docs.pact.io)
* [Pact broker](https://docs.pact.io/pact_broker)
* [How Pact work ?](https://pactflow.io/how-pact-works/?slide-1#slide-1)

## Workshop with C# (net 6)
* Consumer => Service A

### Step 1 :: Create `Service A` as provider
* Web API
* Test project with xUnit

Endpoint of provider
* https://localhost:7072/api/user/1

### Step 2 :: Write test case for API testing
* Add `Microsoft.AspNetCore.Mvc.Testing` package in test project
```
$dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

### Step 3 :: run test for controller testing
```
$cd ServiceA
$dotnet test
```

### Step 4 :: Create `Consumer 1` 
* Console app
* Test project with xUnit

Run Service A
```
$cd ServiceA
$dotnet run --project src/src.csproj
```

Run consumer
```
$cd Consumer1
$dotnet run --project src/src.csproj
```
### Add [PactNet](https://github.com/pact-foundation/pact-net) library to test project
```
$dotnet add package PactNet
```

### Step 5 :: Write contract test in consumer side (Generate contract file from test)
* Create and Start Mock API server
* Write consumer tests to generate a contract file (JSON file) in folder `pacts`

```
using System;
using System.Net;
using PactNet;
using src;

namespace tests
{
    public class ConsumerCallServiceATests
    {

        private readonly IPactBuilderV3 pactBuilder;

        public ConsumerCallServiceATests()
        {
            // Use default pact directory ..\..\pacts and default log
            // directory ..\..\logs
            var pact = Pact.V3("Consumer1", "ServiceA", new PactConfig());

            // or specify custom log and pact directories
            pact = Pact.V3("Consumer1", "ServiceA", new PactConfig
            {
                PactDir = $"{Directory.GetParent(Directory.GetCurrentDirectory()).Parent.Parent.Parent.FullName}{Path.DirectorySeparatorChar}pacts"
            });

            // Initialize Rust backend
            this.pactBuilder = pact.WithHttpInteractions();
        }

        [Fact]
        public async Task GetSomething_WhenTheTesterSomethingExists_ReturnsTheSomething()
        {
            // Arrange
            this.pactBuilder
                .UponReceiving("A GET request to get user")
                    .Given("Get user by id '1'")
                    .WithRequest(HttpMethod.Get, "/api/user/1")
                .WillRespond()
                    .WithStatus(HttpStatusCode.OK)
                    .WithHeader("Content-Type", "application/json; charset=utf-8")
                    .WithJsonBody(new 
                    {
                        Id = 1,
                        Name = "Mock name",
                        Age = 99
                    });

            await this.pactBuilder.VerifyAsync(async ctx =>
            {
                // Act
                var client = new ServiceAGateway(ctx.MockServerUri.ToString());
                var response = await client.CallApi(1);

                // Assert
                response.EnsureSuccessStatusCode();
                var contentType = response.Content.Headers.ContentType!.MediaType;
                Assert.Equal("application/json", contentType);

                var json = await response.Content.ReadAsStreamAsync();
                User? user = await System.Text.Json.JsonSerializer.DeserializeAsync<User>(json, new System.Text.Json.JsonSerializerOptions { PropertyNameCaseInsensitive = true });
                Assert.Equal(1, user!.Id);
                Assert.Equal("Mock name", user.Name);
                Assert.Equal(99, user.Age);
            });
        }


    }
}
```

Run test
```
$dotnet test
```

Contract file
```
{
  "consumer": {
    "name": "Consumer1"
  },
  "interactions": [
    {
      "description": "A GET request to get user",
      "providerStates": [
        {
          "name": "Get user by id '1'"
        }
      ],
      "request": {
        "method": "GET",
        "path": "/api/user/1"
      },
      "response": {
        "body": {
          "Age": 99,
          "Id": 1,
          "Name": "Mock name"
        },
        "headers": {
          "Content-Type": "application/json; charset=utf-8"
        },
        "status": 200
      }
    }
  ],
  "metadata": {
    "pactRust": {
      "ffi": "0.3.11",
      "models": "0.4.5"
    },
    "pactSpecification": {
      "version": "3.0.0"
    }
  },
  "provider": {
    "name": "ServiceA"
  }
}
```

### Step 6 :: Publish contract file to [Pact Broker](https://docs.pact.io/pact_broker)

docker-compose.yml
```
version: "3"

services:
  postgres:
    image: postgres
    healthcheck:
      test: psql postgres --command "select 1" -U postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: postgres

  pact_broker:
    image: pactfoundation/pact-broker
    ports:
      - 8000:9292
    environment:
      PACT_BROKER_BASIC_AUTH_USERNAME: pact_workshop
      PACT_BROKER_BASIC_AUTH_PASSWORD: pact_workshop
      PACT_BROKER_DATABASE_USERNAME: postgres
      PACT_BROKER_DATABASE_PASSWORD: password
      PACT_BROKER_DATABASE_HOST: postgres
      PACT_BROKER_DATABASE_NAME: postgres

  pact_broker_publish:
    image: pactfoundation/pact-cli
    environment:
      PACT_BROKER_BASE_URL: http://pact_broker:9292
      PACT_BROKER_USERNAME: pact_workshop
      PACT_BROKER_PASSWORD: pact_workshop
    command: 'publish /pacts --consumer-app-version 1.0.0'
    volumes:
      - ./pacts:/pacts

  pact_broker_verify:
    image: pactfoundation/pact-cli
    environment:
      PACT_BROKER_BASE_URL: http://pact_broker:9292
      PACT_BROKER_USERNAME: pact_workshop
      PACT_BROKER_PASSWORD: pact_workshop
      PACT_BROKER_PUBLISH_VERIFICATION_RESULTS: true
    command: 'verify  --provider-base-url http://host.docker.internal:4000 --provider user-service --provider-app-version 1.0.0 --wait 10'
    
```
Run container of PostgreSQL
```
$docker compose up -d postgres
$docker compose ps

NAME                          COMMAND                  SERVICE              STATUS              PORTS
nodejs-postgres-1             "docker-entrypoint.s…"   postgres             running (healthy)   0.0.0.0:5432->
```
Run container of Pact broker
```
$docker compose up -d pact_broker
$docker compose ps

NAME                          COMMAND                  SERVICE              STATUS              PORTS
nodejs-pact_broker-1          "sh ./entrypoint.sh …"   pact_broker          running             0.0.0.0:8000->9292/tcp
nodejs-postgres-1             "docker-entrypoint.s…"   postgres             running (healthy)   0.0.0.0:5432->
```
Go to Pact broser server = http://localhost:8000


Publish contract from folder `/pacts` to Pact broker
* [Pact broker client](https://github.com/pact-foundation/pact_broker-client)
```
$docker compose up pact_broker_publish --remove-orphans

[+] Running 2/0
 ⠿ Container nodejs-pact_broker_client-1   Removed                                                                           0.0s
 ⠿ Container nodejs-pact_broker_publish-1  Created                                                                           0.0s
Attaching to nodejs-pact_broker_publish-1
nodejs-pact_broker_publish-1  | Updated login-service version 1.0.0
nodejs-pact_broker_publish-1  |   Next steps:
nodejs-pact_broker_publish-1  |     Configure the version branch to be the value of your repository branch.
nodejs-pact_broker_publish-1  | Pact successfully republished for login-service version 1.0.0 and provider user-service with no content changes.
nodejs-pact_broker_publish-1  |   View the published pact at http://pact_broker:9292/pacts/provider/user-service/consumer/login-service/version/1.0.0
nodejs-pact_broker_publish-1  |   Events detected: contract_published
nodejs-pact_broker_publish-1  |   Next steps:
nodejs-pact_broker_publish-1  |     * Add Pact verification tests to the user-service build. See https://docs.pact.io/go/provider_verification
nodejs-pact_broker_publish-1  |     * Configure separate user-service pact verification build and webhook to trigger it when the pact content changes. See https://docs.pact.io/go/webhooks
nodejs-pact_broker_publish-1 exited with code 0
```

Publish with CLI
```
$./pact-broker publish ../../Consumer1/pacts --consumer-app-version 1.0 --broker-base-url http://188.166.221.225:8000 --broker-username pact_workshop --broker-password pact_workshop
```



### Step 7 :: Verify provider with a contract file from Pact Broker
* [Pact broker client](https://github.com/pact-foundation/pact_broker-client)

Start service A
```
$dotnet run
```
Verify the provider APIs
```
$docker compose up pact_broker_verify --remove-orphans

[+] Running 1/0
 ⠿ Container nodejs-pact_broker_verify-1  Created                                                        0.0s
Attaching to nodejs-pact_broker_verify-1
nodejs-pact_broker_verify-1  | INFO: Polling for up to 10 seconds for provider to become available at host.docker.internal:4000...
nodejs-pact_broker_verify-1  | INFO: Provider available, proceeding with verifications
nodejs-pact_broker_verify-1  | INFO: Fetching pacts for user-service from http://pact_broker:9292 with the selection criteria:
nodejs-pact_broker_verify-1  | INFO: Reading pact at http://pact_workshop:*****@pact_broker:9292/pacts/provider/user-service/consumer/login-service/pact-version/44b4db5c5524258b7e907396b575d09ff225f780/metadata/c1tdW2xdPXRydWUmc1tdW2N2XT05
nodejs-pact_broker_verify-1  | WARN: Please note: we are tracking events anonymously to gather important usage statistics like Pact-Ruby version
nodejs-pact_broker_verify-1  |                 and operating system. To disable tracking, set the 'PACT_DO_NOT_TRACK' environment
nodejs-pact_broker_verify-1  |                 variable to 'true'.
nodejs-pact_broker_verify-1  |
nodejs-pact_broker_verify-1  | DEBUG: The pact at http://pact_broker:9292/pacts/provider/user-service/consumer/login-service/pact-version/44b4db5c5524258b7e907396b575d09ff225f780 is being verified because the pact content belongs to the consumer version matching the following criterion:
nodejs-pact_broker_verify-1  |     * latest version of login-service that has a pact with user-service (1.0.0)
nodejs-pact_broker_verify-1  |
nodejs-pact_broker_verify-1  | Verifying a pact between login-service and user-service
nodejs-pact_broker_verify-1  |   Given user exist
nodejs-pact_broker_verify-1  |     get user by id
nodejs-pact_broker_verify-1  |       with GET /users/1
nodejs-pact_broker_verify-1  |         returns a response which
nodejs-pact_broker_verify-1  | WARN: Skipping set up for provider state 'user exist' for consumer 'login-service' as there is no --provider-states-setup-url specified.
nodejs-pact_broker_verify-1  |           has status code 200
nodejs-pact_broker_verify-1  |           has a matching body
nodejs-pact_broker_verify-1  |           includes headers
nodejs-pact_broker_verify-1  |             "Content-Type" which equals "application/json; charset=utf-8"
nodejs-pact_broker_verify-1  |   Given user not found
nodejs-pact_broker_verify-1  |     get user by id = 2
nodejs-pact_broker_verify-1  |       with GET /users/2
nodejs-pact_broker_verify-1  |         returns a response which
nodejs-pact_broker_verify-1  | WARN: Skipping set up for provider state 'user not found' for consumer 'login-service' as there is no --provider-states-setup-url specified.
nodejs-pact_broker_verify-1  |           has status code 404
nodejs-pact_broker_verify-1  |
nodejs-pact_broker_verify-1  | 2 interactions, 0 failures
nodejs-pact_broker_verify-1  | INFO: Verification results published to http://pact_broker:9292/pacts/provider/user-service/consumer/login-service/pact-version/44b4db5c5524258b7e907396b575d09ff225f780/verification-results/208
```



### Step 8 :: Use contract file in provider side

Add [PactNet](https://github.com/pact-foundation/pact-net) library to test project
```
$dotnet add package PactNet
```

