# Community Tools

## APIS
| METHOD | API                                              | Desc                                     |
|:--------------------------------------------|:--------------------------------------------|:-----------------------------------------------------------------------|
| GET |/tools/**:toolid**/    |GET all communities for a given tool |
| GET |/tools/   |GET all communities for all tools |
               
      

## 1.GET all communities for all tool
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
        
 

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
     
## 1.GET all communities for a given tools
## URI
    HTTP GET /api/v1/tools/

## URI Params
  ## Required:
      None

## Data Params
      None

## Success Response:
##### Code : 200
##### Content :[
    {
        "toolid": "sermo",
        "avatar": null,
        "domains": [
            "balaji",
            "booboo",
            "gayu",
            "saandy",
            "sandhiya",
            "sandhya",
            "sandy",
            "swetha"
        ],
        "toolname": null
    },
    {
        "toolid": "forum",
        "avatar": null,
        "domains": [
            "balaji",
            "booboo",
            "gayu",
            "sandhya",
            "swetha"
        ],
        "toolname": null
    },
    {
        "toolid": "quora",
        "avatar": null,
        "domains": [
            "balaji",
            "booboo",
            "gayu",
            "sandhya",
            "swetha"
        ],
        "toolname": null
    }
  ]
        
 

## Error Response
        Code : 404 NOT FOUND
        Content : { error: 'Unexpected error occurred, please try again...!' }
      OR
        Code : 505 Internal Server error
        Content :{error:'Please enter a valid tool name'}
