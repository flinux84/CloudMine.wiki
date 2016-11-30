Sökväg och nuvarande version till api:t  

```[ApiVersion( "1.0" )]```  
```[Route( "api/v{version:apiVersion}/FileItems" )]```  
tex: http://www.localhost:25952/api/v1.0/FileItems/  

## POSTMAN  
[Postman Collection](https://drive.google.com/open?id=0B_jB7lP6oxJfcGs3bGs5d09zU28)  
Importera denna i Postman så bör ni får en collection med olika requests som ni kan testa mot servern.  
DELETE requesten kan behöva ändra sin sökväg ifall det id:t inte finns kvar i databasen.

## Nuvarande metoder:  
[GET](#get)  
[GET Id](#get-id)  
[POST](#post)  
[PUT](#put)  
[DELETE](#delete)  

# GET
Sökväg: `http://www.localhost:25952/api/v1.0/FileItems/`  
Returnerar: JSON-array med FileItem  
Exempel på return:   
```json  
[
  {
    "id": "0b7a9c08-dc4e-4aad-a849-6624ff367dbb",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
  },
  {
    "id": "bbaee322-8d55-49e6-9bc4-f0768ba21ea2",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
  },
  {
    "id": "cacfccef-2e03-4a96-9da0-5b3c8c06e500",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
  }
]
```

# GET Id
Sökväg: `http://www.localhost:25952/api/v1.0/FileItems/5/`  
Returnerar: Ett JSON-object av typen FileItem  
Exempel på return:
```json
{
    "id": "cacfccef-2e03-4a96-9da0-5b3c8c06e500",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
}
```

# POST
Sökväg: `http://www.localhost:25952/api/v1.0/FileItems/`  
Returnerar: Ett JSON-objekt av typen FileItem som skapades  
När man skickar objektet så ska det inte finnas en rad med "id", annars ser objektet ut precis som det nedanför  
Exempel på return:
```json
{
    "id": "cacfccef-2e03-4a96-9da0-5b3c8c06e500",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
}
```

# PUT
Sökväg: `http://www.localhost:25952/api/v1.0/FileItems/4/`  
Returnerar: 204 No Content för tillfället. Får man 204 så har ändringarna gått igenom ändå.  
Exempel på objekt att skicka:  
```json
{
    "id": "cacfccef-2e03-4a96-9da0-5b3c8c06e500",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
}
```

# DELETE
Sökväg: `http://www.localhost:25952/api/v1.0/FileItems/4/`  
Returnerar: Ett JSON-Objekt av typen FileItem som raderades.  
Exempel på return:
```json
{
    "id": "cacfccef-2e03-4a96-9da0-5b3c8c06e500",
    "userId": "10",
    "fileName": null,
    "description": "test3",
    "uploaded": "0001-01-01T00:00:00",
    "private": false,
    "dataType": "jpg",
    "fileSize": 4,
    "dataChunk": null
}
```