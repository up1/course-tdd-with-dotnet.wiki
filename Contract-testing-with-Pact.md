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

### Step 6 :: Publish contract file to Pact Broker


### Step 7 :: Use contract file in provider side

Add [PactNet](https://github.com/pact-foundation/pact-net) library to test project
```
$dotnet add package PactNet
```

