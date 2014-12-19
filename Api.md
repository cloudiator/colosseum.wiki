# Api Actions
***

## GET /api/api

**Request Parameters** None

**Request** This operation does not require a request body.

**Response** A list of all api entities stored in the database.

```
[
   {
      "links":[
         {
            "href":"http://example.com:9000/api/api/1",
            "rel":"self"
         }
      ],
      "name":"neutron"
   },
   {
      "links":[
         {
            "href":"http://example.com:9000/api/api/2",
            "rel":"self"
         }
      ],
      "name":"nova"
   }
]
```

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized)

## GET /api/api/{api_id}

**Request Parameters**

Parameter     | Description
------------- | -------------
api_id        | The id of the api.

**Request** This operation does not require a request body.

**Response** Shows the selected api entity.

```
{
   "links":[
      {
         "href":"http://example.com:9000/api/api/1",
         "rel":"self"
      }
   ],
   "name":"neutron"
}
```

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 404 (not found)

## PUT /api/api

**Request Parameters** none

**Request** The api attribute name.

    {"name":"nova"}

**Response** No data.

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 400 (bad request)

## POST /api/api/{api_id}

**Request Parameters** 

Parameter     | Description
------------- | -------------
api_id        | The id of the api to update.

**Request** The api attribute name.

    {"name":"nova"}

**Response** No data.

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 404 (not found), 400 (bad request)

## DELETE /api/api/{api_id}

**Request Parameters** 

Parameter     | Description
------------- | -------------
api_id        | The id of the api to delete.

**Request** None.

**Response** No data.

**Normal Response Code** 200

**Error Response Code** 500 (server error), 403 (forbidden), 401 (unauthorized), 404 (not found)