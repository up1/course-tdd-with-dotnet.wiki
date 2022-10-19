## API testing with Postman
* https://www.postman.com/
* [JSON Schema](https://json-schema.org/understanding-json-schema/)
* [Newman](https://www.npmjs.com/package/newman) :: postman cli to run a collections

```
$npm install -g newman
$newman run file.json
```

## Mock API Server
* [Stubby for node](https://github.com/mrak/stubby4node)

```
$npm install -g stubby
$stubby -d api.yml
```
Access to apis
* Success = http://0.0.0.0:8882/users/1
* Fail 500 = http://0.0.0.0:8882/users/2
* Slow API = http://0.0.0.0:8882/users/3

### Others tools
* http://www.mbtest.org/
* https://wiremock.org/
* https://www.npmjs.com/package/json-server
* https://learning.postman.com/docs/designing-and-developing-your-api/mocking-data/setting-up-mock/
* https://github.com/azagniotov/stubby4j
