# CloudImage Actions
***

## GET /cloudImage

**Request Parameters** None

**Request** This operation does not require a request body.

**Response** A list of all cloudImage entities stored in the database.

    [
      {"cloud":1,"image":2,"uuid":"regionOne/abc"},
      {"cloud":1,"image":3,"uuid":"regionOne/xyz"}
    ]

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized)

## GET /cloudImage/{cloudImage_id}

**Request Parameters**

Parameter        | Description
-------------    | -------------
cloudImage_id    | The id of the cloudImage.

**Request** This operation does not require a request body.

**Response** Shows the selected cloudImage entity.

    {"cloud":1,"image":2,"uuid":"regionOne/abc"}

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 404 (not found)

## PUT /cloudImage

**Request Parameters** none

**Request** The cloudImage attributes cloud, image and uuid.

    {"cloud":1,"image":2,"uuid":"regionOne/abc"}

**Response** No data.

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 400 (bad request)

## POST /cloudImage/{cloudImage_id}

**Request Parameters** 

Parameter        | Description
-------------    | -------------
cloudImage_id    | The id of the cloudImage to update.

**Request** The cloudImage attributes cloud, image and uuid.

    {"cloud":1,"image":2,"uuid":"regionOne/abc"}

**Response** No data.

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 404 (not found), 400 (bad request)

## DELETE /cloudImage/{cloudImage_id}

**Request Parameters** 

Parameter       | Description
-------------   | -------------
cloudImage_id   | The id of the cloudImage to delete.

**Request** None.

**Response** No data.

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 404 (not found)