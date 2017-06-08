Trying to find out what the resource representations look like? Here is a comprehensive document of the XML representations of each resource exposed by this RESTful microservice, organized by resource URI and the corresponding HTTP verb for that URI.

### Content Negotiation

In order to utilize XML when interacting with the microservice, the client must adhere to the content negotiation standards discussed in [RFC2616](https://www.ietf.org/rfc/rfc2616.txt) for HTTP 1.1. In short, the client must provide a value of `application/xml` for the HTTP `Accept` header to communicate to the microservice that it wants response bodies in JSON format. Also, for requests that include a content body, the client must provide a value of `application/XML` for the `Content-Type` HTTP header, which communicates that the client is sending an HTTP request body in the format of XML.

## GET /guests/

Retrieves the collection of guests if no query string parameters are provided; otherwise it provides filtered collection of guests that match the query string parameters provided.

### Query String Parameters

Below are the possible query string parameters:

- `OPTIONAL` `givenName` - Matches all guests that have this given name.
- `OPTIONAL` `surName` -  Matches all guests that have this surname.
- `OPTIONAL` `inviteCode` - Matches all guests that have this invite code.

If multiple query string parameters are provided, a logical `AND` is performed across all parameters. For example, if the `givenName` and `surName` query string parameters are both provided, only guests that have a given name **and** surname that match the values of the query string parameters will be returned. If no query string parameters are provided, all guests are returned.

### Example Response `200 OK`:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<guests>
	<guest>
	    <description>Groom</description>
	    <dietaryRestrictions>i don't like a lot of things.</dietaryRestrictions>
	    <givenName>Jon</givenName>
	    <id>235</id>
	    <inviteCode>PA000</inviteCode>
	    <reservation>
	        <id>8</id>
	        <isAttending>true</isAttending>
	        <submittedDateTime>2016-05-28T11:56:16-07:00</submittedDateTime>
	    </reservation>
	    <surName>Freer</surName>
	</guest>
</guests>
```

## GET /guests/{id}/

Retrieves a single guest with the `id` specified.

### Example Response `200 OK`:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<guest>
    <description>Groom</description>
    <dietaryRestrictions>i don't like a lot of things.</dietaryRestrictions>
    <givenName>Jon</givenName>
    <id>235</id>
    <inviteCode>PA000</inviteCode>
    <reservation>
        <id>8</id>
        <isAttending>true</isAttending>
        <submittedDateTime>2016-05-28T11:56:16-07:00</submittedDateTime>
    </reservation>
    <surName>Freer</surName>
</guest>
```

## PUT /guests/{id}/

Replaces the state of the guest with the `id` specified to the provided representation.

### Example Request

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<guest>
    <description>Groom</description>
    <dietaryRestrictions>i don't like a lot of things.</dietaryRestrictions>
    <givenName>Jon</givenName>
    <id>235</id>
    <inviteCode>PA000</inviteCode>
    <reservation>
        <id>8</id>
        <isAttending>true</isAttending>
        <submittedDateTime>2016-05-28T11:56:16-07:00</submittedDateTime>
    </reservation>
    <surName>Freer</surName>
</guest>
```

### Example Response `200 OK`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<guest>
    <description>Groom</description>
    <dietaryRestrictions>i don't like a lot of things.</dietaryRestrictions>
    <givenName>Jon</givenName>
    <id>235</id>
    <inviteCode>PA000</inviteCode>
    <reservation>
        <id>8</id>
        <isAttending>true</isAttending>
        <submittedDateTime>2016-05-28T11:56:16-07:00</submittedDateTime>
    </reservation>
    <surName>Freer</surName>
</guest>
```

## POST /guests/

Creates a new guest resource based off of the representation provided, and appends it to the collection of guests.

### Example Request

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<guest>
    <description>Groom</description>
    <dietaryRestrictions>i don't like a lot of things.</dietaryRestrictions>
    <givenName>Jon</givenName>
    <inviteCode>PA000</inviteCode>
    <surName>Freer</surName>
</guest>
```

### Example Response `201 Created`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<guest>
    <description>Guest</description>
    <givenName>Jonny</givenName>
    <id>470</id>
    <inviteCode>PA1234</inviteCode>
    <surName>Test</surName>
</guest>
```

## DELETE /guests/{id}/

Deletes the resource with the `id` provided.