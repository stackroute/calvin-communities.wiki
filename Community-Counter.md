 API for getting community status(count) of a specified community and updating the count of each community

### APIs
| API                                                | Request  | Desc                                                         |
|:---------------------------------------------------|----------|:-------------------------------------------------------------|
| /counter/:domain                                   | GET      |Get all Details of a particular Community                     |
| /counter/increment/member/:domain                  | PATCH    |Update members incrementedby one of a particular Community    |
| /counter/increment/tool/:domain                    | PATCH    |Update tools incrementedby one of a particular Community      |
| /counter/increment/requests/:domain                | PATCH    |Update requests incrementedby one of a particular Community   |
| /counter/increment/invitation/:domain              | PATCH    |Update invitation incrementedby one of a particular Community |
| /counter/decrement/member/:domain                  | PATCH    |Update members decrementedby one of a particular Community    |
| /counter/decrement/tool/:domain                    | PATCH    |Update tools decrementedby one of a particular Community      |
| /counter/decrement/requests/:domain                | PATCH    |Update requests decrementedby one of a particular Community   |
| /counter/decrement/invitation/:domain              | PATCH    |Update invitation decrementedby one of a particular Community |


## 1. Get Details of a particular Community

### URI:
    HTTP GET /counter/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 200
    content: [
    {
        "domain": "abc",
        "invitations_count": null,
        "members_count": "2",
        "requests_count": "1",
        "tools_count": "1"
    }
]

### Error Response:
    code: 500
    content : { error: 'error in operation,please try later ...!' }

## 2. Update  member incrementedby one of a particular Community

### URI:
    HTTP PATCH /counter/increment/member/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'member added'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
     OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }


## 3. Update  tool incrementedby one of a particular Community

### URI:
    HTTP PATCH /counter/increment/tool/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'tool added'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
     OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }


## 4. Update  requests incrementedby one of a particular Community

### URI:
    HTTP PATCH /counter/increment/requests/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'requests added'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
     OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }


## 5. Update  invitation incrementedby one of a particular Community

### URI:
    HTTP PATCH /counter/increment/invitation/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'invite added'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
    OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }


## 6. Update  member decrementedby one  of a particular Community

### URI:
    HTTP PATCH /counter/decrement/member/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'member deleted'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
    OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }

## 7. Update  tool  decrementedby one of a particular Community

### URI:
    HTTP PATCH /counter/decrement/tool/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'tool deleted'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
     OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }


## 8. Update  requests  decrementedby  one of a particular Community

### URI:
    HTTP PATCH /counter/decrement/requests/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'requests deleted'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
     OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }


## 9. Update  invitation  decrementedby  one of a particular Community

### URI:
    HTTP PATCH /counter/decrement/invitation/:domain

### URI Params:
    Required: domain[text]

### Data Params:
    Required: None

### Success Response:
    code: 201
    content:{message:'invite deleted'}
   

### Error Response:
    code : 500 Internal Server error
    content : { error: 'error in operation,please try later ...!' }
    OR
    code : 500 Internal Server error
    content :{ error: 'unexpected error occured, please try again ...!' }

