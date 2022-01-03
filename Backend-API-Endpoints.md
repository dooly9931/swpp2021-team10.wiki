# Connectoon Backend API

## Endpoint

### user

- POST /users/login/
    - Request
        
        ```
        {
        	"email" : String,
        	"password" : String
        }
        
        ```
        
    - Response
        - 200 OK
            
            ```
            { // Simple User
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String
            		},
            	]
            }
            
            ```
            
- POST /users/
    - Request
        
        ```
        {
        	"username" : String,
        	"email" : String,
        	"password" : String (8자 이상),
        	"profile_picture" : String?,
        	"tags" : List<Int>? (tag_id)
        }
        
        ```
        
    - Response
        - 201 Created
            
            ```
            { // User
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?
            }
            
            ```
            
- GET /users/{user_id}/
    - Response
        - 200 OK
            
            ```
            { // User
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?
            }
            
            ```
            
- GET /users/me/
    - Response
        - 200 OK
            
            ```
            { // UserInfo
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?,
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String
            		},
            	]
            }
            
            ```
            
- GET /users/me/reviews/
    - Response
        - 200 OK
            
            ```
            reviews: [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"like" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artists" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String
            		}
            	},
            ]
            
            ```
            
- PATCH /users/me/
    - Request
        
        ```
        {
        	"username" : String?,
        	"password" : String? (8자 이상),
        	"profile_picture" : Strinpictureg?,
        	"tags" : List<Int>? (tag_id)
        }
        
        ```
        
    - Response
        - 200 OK
        
        ```
        { // User
        	"id" : Int,
        	"username" : String,
        	"email" : String,
        	"profile_picture" : String?,
        	"tags" : [
        		{ // Tag
        			"id" : Int,
        			"name" : String
        		},
        	]
        }
        
        ```
        
- POST /users/dup/email/
    - Request
        
        ```
        {
        	"email" : String
        }
        
        ```
        
    - Response
        - 204 No Content
        - 400 Bad Request
- POST /users/dup/username/
    - Request
        
        ```
        {
        	"username" : String
        }
        
        ```
        
    - Response
        - 204 No Content
        - 400 Bad Request

### work

- GET /works/{work_id}/
    - Response
        - 200 OK
            
            ```
            { // Work
            	"id" : Int,
            	"title" : String,
            	"description" : String,
            	"link" : String,
            	"thumbnail_picture" : String,
            	"platform_id" : Int,
            	"year" : Int,
            	"score_avg" : Int,
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String
            		},
            	],
            	"artists" : { // Artist
            		"id" : Int,
            		"name" : String
            	}
            }
            
            ```
            
- GET /works/{work_id}/reviews/
    - Response
        - 200 OK
            
            ```
            {
            	reviews : [
            		{ // Review
            			"id" : Int,
            			"title" : String,
            			"content" : String,
            			"score" : String,
            			"likes" : Int,
            			"work" : { // SimpleWork
            				"id" : Int,
            				"title" : String,
            				"thumbnail_picture" : String?,
            				"platform_id" : Int,
            				"year" : Int,
            				"artist" : { // Artist
            					"id" : Int,
            					"name" : String
            				}
            			},
            			"author" : { // SimpleUser
            				"id" : Int,
            				"username" : String,
            				"email" : String,
            				"profile_picture" : String
            			}
            		},
            	]
            }
            
            ```
            
- POST /works/{work_id}/reviews/
    - Request
        
        ```
        {
        	"title" : String,
        	"content" : String,
        	"score" : String
        }
        
        ```
        
    - Response
        - 201 Created
            
            ```
            { // Review
            	"id" : Int,
            	"title" : String,
            	"content" : String,
            	"score" : String,
            	"likes" : Int,
            	"work" : { // SimpleWork
            		"id" : Int,
            		"title" : String,
            		"thumbnail_picture" : String?,
            		"platform_id" : Int,
            		"year" : Int,
            		"artists" : { // Artist
            			"id" : Int,
            			"name" : String
            		}
            	},
            	"author" : { // SimpleUser
            		"id" : Int,
            		"username" : String,
            		"email" : String,
            		"profile_picture" : String
            	}
            }
            
            ```
            
- GET /works/main/
    - Response
        - 200 OK
            
            ```
            {
            	"worklists" : [
            		{ // WorkList
            			"title" : String,
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_picture" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"completion" : Bool,
            					"score_avg" : Float,
            					"artists" : { // Artist
            						"id" : Int,
            						"name" : String
            					}
            				},
            			]
            		},
            	]
            }
            
            ```
            
- GET /works/recommend/
    - Response
        - 200 OK
            
            ```
            {
            	"worklists" : [
            		{ // WorkList
            			"title" : String,
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_picture" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"completion" : Bool,
            					"score_avg" : Float,
            					"artists" : { // Artist
            						"id" : Int,
            						"name" : String
            					}
            				},
            			]
            		},
            	]
            }
            
            ```
            
- GET /works/search/
    - Params
        
        ```
        {
        	"q" : String,
        	"tags" : String
        }
        
        ```
        
    - Response
        - 200 OK
            
            ```
            {
            	"worklists" : [
            		{ // WorkList
            			"title" : String,
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_picture" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"completion" : Bool,
            					"score_avg" : Float,
            					"artists" : { // Artist
            						"id" : Int,
            						"name" : String
            					}
            				},
            			]
            		},
            	]
            }
            
            ```
            
- GET /works/{work_id}/image/
    - Params
        
        ```
        {
        	"q" : String,
        	"tags" : String
        }
        
        ```
        
    - Response
        - 200 OK
            
            ```
            {
            	"worklists" : [
            		{ // WorkList
            			"title" : String,
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_picture" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"completion" : Bool,
            					"score_avg" : Float,
            					"artists" : { // Artist
            						"id" : Int,
            						"name" : String
            					}
            				},
            			]
            		},
            	]
            }
            
            ```
            
- GET /reviews/{review_id}/
    - Response
        - 200 OK

### review

- GET /reviews/{review_id}/
    - Response
        - 200 OK
            
            ```
            { // Review
            	"id" : Int,
            	"title" : String,
            	"content" : String,
            	"score" : String,
            	"likes" : Int,
            	"work" : { // SimpleWork
            		"id" : Int,
            		"title" : String,
            		"thumbnail_picture" : String?,
            		"platform_id" : Int,
            		"year" : Int,
            		"artists" : { // Artist
            			"id" : Int,
            			"name" : String
            		}
            	},
            	"author" : { // SimpleUser
            		"id" : Int,
            		"username" : String,
            		"email" : String,
            		"profile_picture" : String
            	}
            }
            
            ```
            
- PUT /reviews/{review_id}/
    - Request
        
        ```
        {
        	"title" : String?,
        	"content" : String?,
        	"score" : String?
        }
        
        ```
        
    - Response
        - 200 OK
            
            ```
            { // Review
            	"id" : Int,
            	"title" : String,
            	"content" : String,
            	"score" : String,
            	"likes" : Int,
            	"work" : { // SimpleWork
            		"id" : Int,
            		"title" : String,
            		"thumbnail_picture" : String?,
            		"platform_id" : Int,
            		"year" : Int,
            		"artists" : { // Artist
            			"id" : Int,
            			"name" : String
            		}
            	},
            	"author" : { // SimpleUser
            		"id" : Int,
            		"username" : String,
            		"email" : String,
            		"profile_picture" : String
            	}
            }
            
            ```
            
- DELETE /reviews/{review_id}/
    - Response
        - 204 No Content
- GET /reviews/board/
    - Response
        - 200 OK
            
            ```
            reviews : [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"likes" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artists" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String
            		},
            		"clickedLike" : Bool
            	},
            ]
            
            ```
            
- POST /reviews/{review_id}/like/
    - Response
        - 200 OK
            
            ```
            reviews : [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"likes" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artists" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String
            		},
            		"clickedLike" : Bool
            	},
            ]
            
            ```
            
- POST /reviews/{review_id}/unlike/
    - Response
        - 200 OK
            
            ```
            reviews : [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"likes" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artists" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String
            		},
            		"clickedLike" : Bool
            	},
            ]
            
            ```
            

### tag

- GET /tags/search/
    - Params
        
        ```
        "tags" : String
        
        ```
        
    - Response
        - 200 OK
            
            ```
            {
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String,
            			"related" : Int[],
            			"prior" : Bool,
            		},
            	]
            }
            
            ```
            

---

## Schemas

### SimpleUser

```
{ // SimpleUser
	"id" : Int,
	"username" : String,
	"email" : String,
	"profile_picture" : String?
}

```

### User

```
{ // User
	"id" : Int,
	"username" : String,
	"email" : String,
	"profile_picture" : String?,
	"tags" : [
		{ // Tag
			"id" : Int,
			"name" : String
		},
	]
}

```

### Artist

```
{ // Artist
	"id" : Int,
	"name" : String
}

```

### SimpleWork

```
{ // SimpleWork
	"id" : Int,
	"title" : String,
	"thumbnail_picture" : String,
	"platform_id" : Int,
	"year" : Int,
	"completion" : Bool,
	"score_avg" : Float,
	"artists" : { // Artist
		"id" : Int,
		"name" : String
	}
}

```

### Work

```
{ // Work
	"id" : Int,
	"title" : String,
	"description" : String,
	"link" : String,
	"thumbnail_picture" : String,
	"platform_id" : Int,
	"year" : Int,
	"score_sum" : Int,
	"review_num" : Int,
	"tags" : [
		{ // Tag
			"id" : Int,
			"name" : String
		},
	],
	"artists" : { // Artist
		"id" : Int,
		"name" : String
	}
}

```

### WorkList

```
{ // WorkList
	"title" : String,
	"works" : [
		{ // SimpleWork
			"id" : Int,
			"title" : String,
			"thumbnail_picture" : String?,
			"platform_id" : Int,
			"year" : Int,
			"artist" : { // Artist
				"id" : Int,
				"name" : String
			}
		},
	]
}

```

### Review

```
{ // Review
	"id" : Int,
	"title" : String,
	"content" : String,
	"score" : String,
	"likes" : Int,
	"work" : { // SimpleWork
		"id" : Int,
		"title" : String,
		"thumbnail_picture" : String?,
		"platform_id" : Int,
		"year" : Int,
		"artists" : { // Artist
			"id" : Int,
			"name" : String
		}
	},
	"author" : { // SimpleUser
		"id" : Int,
		"username" : String,
		"email" : String,
		"profile_picture" : String
	}
}

```

### Tag

```
{ // Tag
	"id" : Int,
	"name" : String,
	"relates" : Tag[],
	"prior" : Bool
}

```