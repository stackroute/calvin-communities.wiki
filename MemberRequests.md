# Memberrequests

### APIs
| API                                                | Request  | Desc                                                         |
|:---------------------------------------------------|----------|:-------------------------------------------------------------|
| /api/v1/memberrequests                             | GET      |Get all invite or request lists of particular domain          |
| /api/v1/memberrequests/membership                  | POST     |Add the data when requests or invite occured                  |
| /api/v1/memberrequests/domain/person               | PATCH    |Update the status and member when the type is request         |
| /api/v1/memberrequests/domain/person               | PATCH    |Update the status when the type is invite                     |
| /api/v1/memberrequests/domain/person               | DELETE   | Delete the person if he rejected the request or invite       |


## 1.Get all invite or request lists of particular domain

## URI
    /api/v1/memberrequests

## Method
    GET

## URI Params
  #### Required:
         domain[text]

## Data Params
    None

## Success Response:
  #### Code    : 200
  #### Content : 
        {
        "domain"    : "ge",
        "person"    : "harry@gmail.com",
        "createdon" : "2017-06-21T05:03:52.449Z",
        "member"    : "sandy",
        "status"    : "accepted",
        "type"      : "invite",
        "updatedon" : "2017-06-21T05:10:53.556Z"
       }  

## Error Response
    Code    : 404 NOT FOUND
    Content : {error : Error in operation}
      OR
    Code    : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' } 
         
## 2.Add the data when requests or invite occured

## URI
    /api/v1/memberrequests/membership

## Method
    POST

## URI Params
    /membership

## Data Params
  #### Content : 
        {
            "domain": "magggi",
            "person": ["harrypotter@gmail.com","hulk@gmail.com"],
            "member": "sandy",
            "status": "invitesent",
            "type"  : "invite"
         }       

## Success Response:
    Code    : 200
    Content : { message : Inserted } 
 
## Error Response
    Code    : 204 NOT FOUND
    Content : {error : Error in operation}
      OR
    Code    : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' } 

## 3.Update the status and member when the type is request

## URI
    /api/v1/memberrequests/

## Method
    PATCH

## URI Params
  #### Required:
          domain[text]/person[text]

## Data Params
  #### Content : 
        {
         "status": "approved",
         "member": "sandy",
        } 

## Success Response:
    Code    : 200
    Content : {message : "Updated" }  

## Error Response
    Code    : 304 NOT Modified
    Content : {error : Error in operation}
      OR
    Code    : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' }

## 4. Update the status when the type is invite

## URI
    /api/v1/memberrequests/

## Method
    PATCH

## URI Params
  #### Required:
      domain[text]/person[text]

## Data Params
  #### Content : 
         {
          "status": "accepted",
         } 

## Success Response:
    Code : 200
    Content : {message : "Updated" }  

## Error Response
    Code : 304 NOT Modified
    Content : {error : Error in operation}
      OR
    Code : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' }

## 5. Delete the person if he rejected the request or invite

## URI
    /api/v1/memberrequests/

## Method
    DELETE

## URI Params
  ## Required:
      domain[text]/person[text]

## Success Response:
    Code : 200
    Content : {message : "Deleted" }  

## Error Response
    Code : 404 NOT Found
    Content : {error : Error in operation}
      OR
    Code : 505 Internal Server error
    Content : {error: 'Unexpected error occurred, please try again...!' 




         





  



    
