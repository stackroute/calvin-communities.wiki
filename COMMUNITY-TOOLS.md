# Community Tools

## APIS

| API                                              | Desc                                     |
|:--------------------------------------------|:-----------------------------------------------------------------------|
| /communitymembership/**:domain**/members    |GET all tools and their actions and activity events for a given domain |
| /communitymembership/**:domain**/members    | GET all actions and activity events for a given tool of a domain                 
       |
| /communitymembership/**:domain**/members    | POST tools, actions and activity events for a particular domain   
       |
| /communitymembership/**:domain**/members    | UPDATE actions and activity events for a given tool of a domain           
       |
| /communitymembership/**:domain**/members    | DELETE actions for a given tool in a domain                        
       |
| /communitymembership/**:domain**/members    | DELETE activity events for a given tool in a domain             
       |
| /communitymembership/**:domain**/members    | DELETE a tool from a domain                                     
       |


## 1.GET all tools and their actions and activity events for a given domain
## URI
    /api/v1/communitytools

## Method
    GET

## URI Params
  ## Required:
      domainname[text]

## Data Params
      None

## Success Response:
      Code : 200
      Content : {
    "domain": "writer.community",
    "tools": [
        {
            "toolid": "forum",
            "actions": [
                "Likemessage",
                "edit",
                "postmesage",
                "read",
                "share"
            ],
            "activityevents": [
                "like",
                "newannouncement",
                "remove"
            ],
            "createdon": "2017-06-20T17:54:16.812Z",
            "updatedon": "2017-06-20T17:54:34.257Z"
        },
        {
            "toolid": "quora",
            "actions": [
                "postmesage",
                "read"
            ],
            "activityevents": [
                "newannouncement",
                "remove"
            ],
            "createdon": "2017-06-20T17:54:16.812Z",
            "updatedon": "2017-06-20T17:54:16.812Z"
        }
    ]
    }

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 2.GET all actions and activity events for a given tool of a domain
## URI
    /api/v1/communitytools/:domain/:tool

## Method
    GET

## URI Params
  ## Required:
      domain[text]
      tool[text]

## Data Params
      None

## Success Response:
      Code : 200
      Content : {
    "domain": "writer.community",
    "tool": "forum",
    "data": [
        {
            "actions": [
                "Likemessage",
                "edit",
                "postmesage",
                "read",
                "share"
            ],
            "activityevents": [
                "like",
                "newannouncement",
                "remove"
            ],
            "createdon": "2017-06-20T17:54:16.812Z",
            "updatedon": "2017-06-20T17:54:34.257Z"
        }
    ]
    }

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 3. POST tools, actions and activity events for a particular domain
## URI
    /api/v1/communitytools/

## Method
    POST

## URI Params
  ## Required:
      None

## Data Params
      [
        {
    "toolId": "sermo",
    "actions": ["postmesage", "read", "Likemessage", "edit", "share"],
    "activityEvents": ["newannouncement", "like", "remove"],
    "domain" :"stackroute.ny"
     }
     ]

## Success Response:
      Code : 200
      Content : {message:'tool created'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Tool exists!!'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}


## 4. UPDATE actions and activity events for a given tool of a domain
## URI
    /api/v1/communitytools/:domain/:tool

## Method
    PATCH

## URI Params
  ## Required:
      domain[text]
      tool[text]

## Data Params
      {        
     "action":"actionname",
     "events":"eventname"
    }
## Success Response:
      Code : 200
      Content : {message:'Tool modified'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid domain and tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 5. DELETE actions for a given tool in a domain
## URI
    /api/v1/communitytools/action/:domain/:tool/:name

## Method
     DELETE

## URI Params
  ## Required:
      domain[text]
      tool[text]
      name[text]

## Data Params
     None

## Success Response:
      Code : 200
      Content : {message:'deleted'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 6. DELETE activity events for a given tool in a domain
## URI
    /api/v1/communitytools/event/:domain/:tool/:name

## Method
     DELETE

## URI Params
  ## Required:
      domain[text]
      tool[text]
      name[text]

## Data Params
     None

## Success Response:
      Code : 200
      Content : {message:'deleted'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 7. DELETE a tool from a domain
## URI
    /api/v1/communitytools/:domain/:tool

## Method
     DELETE

## URI Params
  ## Required:
      domain[text]
      tool[text]

## Data Params
     None

## Success Response:
      Code : 200
      Content : {message:'deleted'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}