Welcome to the directoryservice wiki! This document represents API specification for directoryservice
=================

Add bird
--------
### Request `POST /birds`

The body is a JSON object based on the JSON schema can be found in `post-birds-request.json`.

 - If `visible` is not set, it should default to `false`.
 - `added` should default to today's date (in UTC)

### Response

Valid status codes:

 - `201 Created` if the bird was successfully added
 - `400 Bad request` if any mandatory fields were missing or if the input JSON was invalid

The body is a JSON object based on the JSON schema can be found in `post-birds-response.json`.

List all birds
--------------

### Request `GET /birds`

Empty body.

### Response

Valid status codes:

 - `200 OK`

The body is a JSON array based on the JSON schema can be found in `get-birds-response.json`. Only visible birds should be returned.

Get bird by id
--------------

### Request `GET /birds/{id}`

Empty body.

### Response

Valid status codes:

 - `200 OK` if the bird exists
 - `404 Not found` if the bird does not exist

A `404 Not found` is expected when the bird does not exist. Birds with `visible` set to `false` should be returned with a `200 OK`.

The response body for a `200 OK` request can be found in `get-birds-id-response.json`.

Delete bird by id
-----------------

### Request `DELETE /birds/{id}`

Empty body

### Response

Valid status codes:

 - `200 OK` if the bird has been removed
 - `404 Not found` if the bird didn't exist

Empty body expected.