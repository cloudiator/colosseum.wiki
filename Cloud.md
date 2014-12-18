# Cloud Actions
***

## GET /cloud

**Request Parameters** None

**Request** This operation does not require a request body.

**Response** A list of all cloud entities stored in the database.

    [
      {"name":"Amazon"},
      {"name":"Flexiant"}
    ]

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized)

## GET /cloud/{cloud_id}

## PUT /cloud

## POST /cloud/{cloud_id}

## DELETE /cloud/{cloud_id}