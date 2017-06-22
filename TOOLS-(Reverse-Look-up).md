# Community Tools

## APIS
| API                                              | Desc                                     |
|:--------------------------------------------|:-----------------------------------------------------------------------|
| GET /tools/**:toolid**/    |GET all communities for a given tool |
               
      

## 1.GET all communities for a given tool
## URI
    HTTP GET /api/v1/tools/:toolid

## URI Params
  ## Required:
      toolid[text]

## Data Params
      None

## Success Response:
##### Code : 200
##### Content : {
    "tools": "WeMedUp",
    "domain": 
        
            [
                "engineer.blr",
                "doctorscircle",
                "painters.group"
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

