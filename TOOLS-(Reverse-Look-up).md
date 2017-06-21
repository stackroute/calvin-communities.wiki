# Community Tools

## APIS
1. GET all tools for a given domain
2. POST domain and its tools 
3. UPDATE tools in a community 
4. DELETE a tool from a domain  

## 1.GET all tools for a given domain
## URI
    /api/v1/tools/:domainname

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
    "domain": "writer.ny",
    "tools": [
        {
            "tools": [
                "WeMedUp",
                "forum",
                "quora"
            ]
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

## 2.POST domain and its tools
## URI
    /api/v1/tools/

## Method
    POST

## URI Params
  ## Required:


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
      Content : {message:'tools added'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}

## 3. UPDATE tools in a community 
## URI
    /api/v1/tools/:domain

## Method
    POST

## URI Params
  ## Required:
      domain[text]

## Data Params
      tool: "forum"

## Success Response:
      Code : 200
      Content : {message:'tool updated'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Tool exists!!'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}


## 4. DELETE a tool from a domain
## URI
    /api/v1/communitytools/:domain/:tool

## Method
    DELETE

## URI Params
  ## Required:
      domain[text]
      tool[text]

## Data Params
     
## Success Response:
      Code : 200
      Content : {message:'Tool deleted'}

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid domain and tool name'}
      OR
        Code : 505 Internal Server error
        Content :{error: 'Internal Error occured'}
