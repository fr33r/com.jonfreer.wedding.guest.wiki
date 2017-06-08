Trying to find out what the resource representations look like? Here is a comprehensive document of the JSON representations of each resource exposed by this RESTful microservice, organized by resource URI and the corresponding HTTP verb for that URI.

### Content Negotiation

In order to utilize JSON when interacting with the microservice, the client must adhere to the content negotiation standards discussed in [RFC2616](https://www.ietf.org/rfc/rfc2616.txt) for HTTP 1.1. In short, the client must provide a value of `application/json` for the HTTP `Accept` header to communicate to the microservice that it wants response bodies in JSON format. Also, for requests that include a content body, the client must provide a value of `application/json` for the `Content-Type` HTTP header, which communicates that the client is sending an HTTP request body in the format of JSON.

## GET /guests/

Retrieves the collection of guests if no query string parameters are provided; otherwise it provides filtered collection of guests that match the query string parameters provided.

### Query String Parameters

Below are the possible query string parameters:

- `OPTIONAL` `givenName` - Matches all guests that have this given name.
- `OPTIONAL` `surName` -  Matches all guests that have this surname.
- `OPTIONAL` `inviteCode` - Matches all guests that have this invite code.

If multiple query string parameters are provided, a logical `AND` is performed across all parameters. For example, if the `givenName` and `surName` query string parameters are both provided, only guests that have a given name **and** surname that match the values of the query string parameters will be returned. If no query string parameters are provided, all guests are returned.

### Example Response `200 OK`:

```json
[
  {
    "id": 235,
    "givenName": "Jon",
    "surName": "Freer",
    "description": "Groom",
    "inviteCode": "PA000",
    "dietaryRestrictions": "i don't like a lot of things.",
    "reservation": {
      "id": 8,
      "isAttending": true,
      "submittedDateTime": 1464461776000
    }
  }
]
```

## GET /guests/{id}/

Retrieves a single guest with the `id` specified.

### Example Response `200 OK`:

```json
  {
    "id": 235,
    "givenName": "Jon",
    "surName": "Freer",
    "description": "Groom",
    "inviteCode": "PA000",
    "dietaryRestrictions": "i don't like a lot of things.",
    "reservation": {
      "id": 8,
      "isAttending": true,
      "submittedDateTime": 1464461776000
    }
  }
```

## PUT /guests/{id}/

Replaces the state of the guest with the `id` specified to the provided representation.

### Example Request

```json
{
  "id": 235,
  "givenName": "Jon",
  "surName": "Freer",
  "description": "Groom",
  "inviteCode": "PA000",
  "dietaryRestrictions": "i don't like a lot of things.",
  "reservation": {
    "id": 8,
    "isAttending": true,
    "submittedDateTime": 1464461776000
  }
}
```

### Example Response `200 OK`

```json
{
  "id": 235,
  "givenName": "Jon",
  "surName": "Freer",
  "description": "Groom",
  "inviteCode": "PA000",
  "dietaryRestrictions": "i don't like a lot of things.",
  "reservation": {
    "id": 8,
    "isAttending": true,
    "submittedDateTime": 1464461776000
  }
}
```

## POST /guests/

Creates a new guest resource based off of the representation provided, and appends it to the collection of guests.

### Example Request

```json
{
  "givenName": "Jonny",
  "surName": "Test",
  "description": "Guest",
  "inviteCode": "PA1234",
  "dietaryRestrictions": null,
  "reservation": null
}
```

### Example Response `201 Created`

```json
{
  "id": 470,
  "givenName": "Jonny",
  "surName": "Test",
  "description": "Guest",
  "inviteCode": "PA1234",
  "dietaryRestrictions": null,
  "reservation": null
}
```

## DELETE /guests/{id}/

Deletes the resource with the `id` provided.