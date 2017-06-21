## APIs
 1. Get the list of templates
 2. Get the specified templates based on purpose 
 3. Get the specified templates based on template name

## 1. Get the list of templates

### URI

      /communtitytemplates

### Method

      GET

### URL param

    None

### Data param

     None

### Success Response:

     code : 200
     content :  [
    {
        "name": "surgeon",
        "purpose": "medical",
        "description": "This template will provides you the required tools and roles to create a medical community",
        "tags": [
            "medcare",
            "doctor"
        ],
        "tools": [
            {
                "toolId": "forum",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit",
                    "share"
                ],
                "activityEvents": [
                    "newannouncement",
                    "like",
                    "remove"
                ]
            },
            {
                "toolId": "WeMedUp",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage"
                ],
                "activityEvents": [
                    "newannouncement",
                    "remove"
                ]
            },
            {
                "toolId": "sermo",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit"
                ],
                "activityEvents": [
                    "like",
                    "remove"
                ]
            }
        ],
        "rolesActions": [
            {
                "role": "admin",
                "toolsActions": [
                    {
                        "toolId": "sermo",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "WeMedUp",
                        "actions": {
                            "bookmark": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "forum",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    }
                ]
            }
        ]
    },{
        "name": "developer",
        "purpose": "technical",
        "description": "This template will provides you the required tools and roles to create a technical 
         community",
        "tags": [
            "IDE",
            "platform"
        ],
        "tools": [
            {
                "toolId": "Stackoverflow",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit",
                    "share"
                ],
                "activityEvents": [
                    "newannouncement",
                    "remove"
                ]
            },
            {
                "toolId": "Quora",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "comment",
                    "share",
                    "invitation"
                ],
                "activityEvents": [
                    "like",
                    "remove"
                ]
            },
            {
                "toolId": "Github",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit",
                    "upload"
                ],
                "activityEvents": [
                    "newannouncement",
                    "like"
                ]
            }
        ],
        "roleActions": [
            {
                "role": "moderator",
                "toolsActions": [
                    {
                        "toolId": "forum",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "scholastic.com",
                        "actions": {
                            "bookmark": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "theteacherscorner.net",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    }
                ]
            }
        ]
    }]  
  
### Error Response:

     code:500
     content:{error: "Unauthorised internal error occurred"}

## 2. Get the specified templates based on purpose

### URI

      /communtitytemplates?purpose=purpose

### Method

      GET

### URL param

    None

### Data param

     purpose = [string]

### Success Response:

     code : 200
     content :  [
    {
        "name": "surgeon",
        "purpose": "medical",
        "description": "This template will provides you the required tools and roles to create a medical community",
        "tags": [
            "medcare",
            "doctor"
        ],
        "tools": [
            {
                "toolId": "forum",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit",
                    "share"
                ],
                "activityEvents": [
                    "newannouncement",
                    "like",
                    "remove"
                ]
            },
            {
                "toolId": "WeMedUp",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage"
                ],
                "activityEvents": [
                    "newannouncement",
                    "remove"
                ]
            },
            {
                "toolId": "sermo",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit"
                ],
                "activityEvents": [
                    "like",
                    "remove"
                ]
            }
        ],
        "rolesActions": [
            {
                "role": "admin",
                "toolsActions": [
                    {
                        "toolId": "sermo",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "WeMedUp",
                        "actions": {
                            "bookmark": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "forum",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    }
                ]
            }
        ]
    },
  
### Error Response:

     code:500
     content:{error: "Unauthorised internal error occurred"}

## 3. Get the specified templates based on template name

### URI

     /communtitytemplates/:templatename

### Method

     GET

### URL param

     templatename = [string]

### Success Response

     code:200
     content :  [
    {
        "name": "surgeon",
        "purpose": "medical",
        "description": "This template will provides you the required tools and roles to create a medical community",
        "tags": [
            "medcare",
            "doctor"
        ],
        "tools": [
            {
                "toolId": "forum",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit",
                    "share"
                ],
                "activityEvents": [
                    "newannouncement",
                    "like",
                    "remove"
                ]
            },
            {
                "toolId": "WeMedUp",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage"
                ],
                "activityEvents": [
                    "newannouncement",
                    "remove"
                ]
            },
            {
                "toolId": "sermo",
                "actions": [
                    "postmesage",
                    "read",
                    "Likemessage",
                    "edit"
                ],
                "activityEvents": [
                    "like",
                    "remove"
                ]
            }
        ],
        "rolesActions": [
            {
                "role": "admin",
                "toolsActions": [
                    {
                        "toolId": "sermo",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "WeMedUp",
                        "actions": {
                            "bookmark": "self",
                            "post": "post_self"
                        }
                    },
                    {
                        "toolId": "forum",
                        "actions": {
                            "edit": "self",
                            "post": "post_self"
                        }
                    }
                ]
            }
        ]
    },
### Error Response:

     code:500
     content:{error: "Unauthorised internal error occurred"}

