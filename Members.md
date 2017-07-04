# Membership

Gives details

## API's

| API                                              | Desc                                     |
|:-------------------------------------------------|:-----------------------------------------|
| GET /membership/**:username**/communities         | Get all communities for a specified member |

## 1.Get all communities for a specified member

## URI

    HTTP GET /membership/**:username**/communities

## URI Params

   ### Required

    username[text] 

## Data Params

    

## Success Response

  ##### Code : 200

   #### Content : 
               [
                {
                  "domain" : "wipro",
                  "role"     : "Admin"
                },
                {
                  "domain" : "stack-route",
                   "role"     :"Moderator"
                 }
               ]


## Error Response

    Code      :  404 NOT FOUND
    Content   :  {'error : Error in operation'}             
      or
    Code      :  505 Internal server error
    Content   :  {'error : Unexpected error occured, please try again......!'}
