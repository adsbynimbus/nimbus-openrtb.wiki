# Nimbus Reporting API Documentation (beta)

The Nimbus Reporting API provides real-time data and analytics for your application's Nimbus integration. it powers the Nimbus Dashboard as well as supporting custom integrations that end-users can leverage for their own data integrations. 

### API Access & Hostanme
All requests should be made to the following hostname:

```
https://dashboard.adsbynimbus.com
```

Users are asked to request two items from their account manager in order to access the API:

* `publisher_key`: The canonical key used to refer to a given publisher's app integration
* `api_key`: A JSON Web Token (JWT) representing a Nimbus Dashboard user's access the API.

### Authorization
The API implements Bearer Token Authentication . An `Authorization header with a bearer token is required when making any API requests:

```
Authorization: Bearer {api_key}
```

## Endpoints
### Reporting

```
GET /v1/reporting/{publisher_key}
```
|Parameter|Allowed Values|Description|
|--|--|--|
|start_date |YYYY-MM-DD | Date from which to get reporting data|
|end_date |YYYY-MM-DD | Date to which to get reporting data|






