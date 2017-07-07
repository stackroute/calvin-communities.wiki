* APIs For Creation of new community, Getting Details for a particular Community, Updating Details of a particular Community

### APIs
| Request  | API                                   | Desc                                     |
|:---------|---------------------------------------|-----------------------------------------:|
| POST     | /communities/:domain                  | Add Details to create a new Community    |
| GET      | /communities/:domain?counter          | Get Details of a particular Community    |
| PATCH    | /communities/:domain/status/:Status   | Update Details of a particular Community |

##  1. Add Details to create a new Community

### URI:
    HTTP POST /communities/:domain

### URI Params:
    Required: None 

### Data Params:
    Required:
    body: {
        "description": "this is the second community",
        "name": "Digital by wipro",
        "owner": "prakhar",
        "purpose": "medical",
        "tags": [
            "first",
            "second"
        ],
        "template": "surgeon",
        "visibility": "Public"
    }

### Success Response:
    code: 201
    content: 
    {
        "domain": "illuminati",
        "avatar": "/abcdefghi.jpg",
        "createdby": "prakhar",
        "createdon": "2017-06-22T03:32:11.413Z",
        "description": "this is the second community",
        "name": "Digital by wipro",
        "owner": "prakhar",
        "purpose": "medical",
        "roles": ["Admin", "moderator"],
        "tags": [
            "first",
            "second"
        ],
        "status": "Active",
        "template": "surgeon",
        "updatedby": "prakhar",
        "updatedon": "2017-06-22T03:32:11.413Z",
        "visibility": "Public"
    }
    

### Error Response:
    code: 500
    error: 
    'Error in operation, try again later'

## 2. Get Details of a particular Community

### URI:
    HTTP GET /communities/:domain?counter=<true/false>

### URI Params:
    Required: domain[text]

### Data Params:
    Required: counter=true/false

### Success Response:
    code: 200
    content: this domain is available for registration
        OR
    content: when counter = true
    {
        "domain": "illuminati",
        "avatar": "/abcdefghi.jpg",
        "createdby": "prakhar",
        "createdon": "2017-06-22T03:32:11.413Z",
        "description": "this is the second community",
        "name": "Digital by wipro",
        "owner": "prakhar",
        "purpose": "medical",
        "roles": ["Admin", "moderator"],
        "tags": [
            "first",
            "second"
        ],
        "status": "Active",
        "template": "surgeon",
        "updatedby": "prakhar",
        "updatedon": "2017-06-22T03:32:11.413Z",
        "visibility": "Public"
        "invitations": "5",
        "members": "9",
        "requests": "6",
        "tools": "2"
    }
     OR when counter = false OR doesn't exist
    {
        "domain": "illuminati",
        "avatar": "/abcdefghi.jpg",
        "createdby": "prakhar",
        "createdon": "2017-06-22T03:32:11.413Z",
        "description": "this is the second community",
        "name": "Digital by wipro",
        "owner": "prakhar",
        "purpose": "medical",
        "roles": ["Admin", "moderator"],
        "tags": [
            "first",
            "second"
        ],
        "status": "Active",
        "template": "surgeon",
        "updatedby": "prakhar",
        "updatedon": "2017-06-22T03:32:11.413Z",
        "visibility": "Public"
     }

### Error Response:
    code: 500
    error:
    'Error in operation, try again later'

## 3. Update Details of a particular Community

### URI:
    HTTP PATCH /communities/:domain/status/:Status

### URI Params:
    Required: domain[text] , Status: <enable/ disable>

### Data Params:
    Required: 
    body: 
    {
    "name": "Digital by wipro",
    "avatar": "/abcdefghi.jpg",
    "description": "this is the second community",
    "visibility": "Public",
    "tags": [ 
        "first",
        "second"
      ],
    "updatedby": "prakhar",
    "status": "Active"
    }

### Success Response:
    code: 202
    content: 
    {
        "domain": "illuminati",
        "avatar": "/abcdefghi.jpg",
        "createdby": "prakhar",
        "createdon": "2017-06-22T03:32:11.413Z",
        "description": "this is the second community",
        "name": "Digital by wipro",
        "owner": "prakhar",
        "purpose": "medical",
        "roles": ["Admin", "moderator"],
        "tags": [
            "first",
            "second"
        ],
        "status": "Active",
        "template": "surgeon",
        "updatedby": "prakhar",
        "updatedon": "2017-06-22T03:32:11.413Z",
        "visibility": "Public"
    }
    

### Error Response:
    code: 500
    error:
    'Error in operation, try again later'
