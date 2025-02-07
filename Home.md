# Care Hub API documentation

Welcome to the API for [Care Hub](https://github.com/ericafenyo/care-hub), a web application designed to improve patient care coordination.

### API URL

The default base URL for the API is:
```txt 
http://localhost:8080
```

### Authentication

The API uses JWT (JSON Web Token) for authentication. To access the protected endpoints, you need to include the JWT in
the `Authorization` header of your requests.

### Verbs

**`GET`** - Retrieve data from the server.  
**`POST`** - Send data to the server.  
**`PUT`** - Update data on the server.  
**`PATCH`** - Update data on the server.  
**`DELETE`** - Remove data from the server.

### Status Codes

The API uses standard HTTP status codes to indicate the success or failure of a request.

**`200` OK** - The request was successful.  
**`201` Created** - The resource was created successfully.  
**`204` No Content** - The request was successful, but there is no content to return.  
**`400` Bad Request** - The request body is invalid.  
**`401` Unauthorized** - The request requires a valid authentication.  
**`403` Forbidden** - The request is not allowed.  
**`404` Not Found** - The requested resource was not found.  
**`409` Conflict** - The request could not be completed due to a conflict with the current state of the resource.  
**`500` Internal Server Error** - An error occurred while processing the request.

> Disclaimer: The examples for the endpoints use fake data generated for the personas for the application.



