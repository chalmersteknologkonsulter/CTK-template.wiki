Possible API calls.

#### Public

e.g

* [/posts](#countries)


#### Authorized [WIP]

e.g

* [/users](#regionsA)

_All dates are in [ISO8601](http://en.wikipedia.org/wiki/ISO_8601) time format._


___


## Public

> GET

e.g

### GET Response

Returns all posts.

> [{"id":4,"code":"af","name":"Selfie"},...]


___


> POST

e.g

Required Headers

	Content-Type: application/json

BODY

	[{"name" : "Jane Doe"}, ...]
	
	OR
	
	[{"id" : 1}, ...]
	
	OR
	
	[{"id" : 1, "name": "Jane Doe"}, ...]
	
### Response

BODY

> [{"id": 1, "name": "Jane Joe", "age": 34, "married": true, "employed": true, "gender": "f"}, ...]


> POST, DELETE

e.g

Required Headers

	Content-Type: application/json

POST BODY

	[{"name": "James Doe", "country": {"id": 752} }, ...]
	
DELETE BODY

	[{"id": 2}, ...]
	
### POST Response

Returns a set of confirmation responses for which object were created.

BODY

> [{"name": "Mölndal", "country": {"id": 752, "code": null, "name": null}}, ...]


### DELETE Response

e.g

Returns a set of objects that were requested to be deleted and if deletion was successful

BODY

> [{"id": 20, "deleted": true}, ...]


___

