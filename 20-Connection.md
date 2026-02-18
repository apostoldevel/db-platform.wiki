<!-- Wiki page: Section 20 | Source: Подключение.md -->

# Connection

When the system is [installed](https://github.com/apostoldevel/apostol-crm#building-and-installation) locally, API access is provided by the built-in [application server](https://github.com/apostoldevel/module-AppServer) at: [localhost:8080](http://localhost:8080).

## API

#### Test Connection

```http request
GET /api/v1/ping
```

Verify that the REST API is reachable and responding.

**Request parameters:**
NONE

**Example response:**
```json
{}
```

#### Check Server Time

```http request
GET /api/v1/time
```

Verify the REST API connection and retrieve the current server time.

**Request parameters:**
NONE

**Example response:**
```json
{
  "serverTime": 1583495795455
}
```

## See Also

* [API Introduction](10-API-Introduction) -- base URL, return codes, endpoint conventions
* [Registration](21-Registration) -- creating a new user account
* [Authorization (OAuth 2.0)](22-Authorization-OAuth2) -- obtaining an access token
