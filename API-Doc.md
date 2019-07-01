Possible API calls.

#### Public
* [/countries](#countries)
* [/countries/regions](#countriesRegions)
* [/ping](#ping)
* [/regions](#regions)
* [/users](#users)
* [/zones](#zones)
* [/zones/all](#zonesAll)

#### Authorized [WIP]
* [/regions](#regionsA)

_All dates are in [ISO8601](http://en.wikipedia.org/wiki/ISO_8601) time format._


___


## Public


<a name="countries"></a>

## [v0/countries](http://api.mis.ctk.se:8080/v0/countries)

### Request

> GET

### GET Response

Returns all countries.

> [{"id":4,"code":"af","name":"Afghanistan"},...]


___


<a name="countriesRegions"></a>

## [v0/countries/regions](http://api.mis.ctk.se:8080/v0/countries/regions)

### Request

> GET

### GET Response

Returns countries that have associated regions.

> [{"id":752,"code":"se","name":"Sweden","regions":[{"id":3,"name":"Mälmö"},{"id":2,"name":"Göteborg"},{"id":1,"name":"Stockholm"}]},...]



<a name="countriesRegions"></a>

## [v0/countries/regions](http://api.mis.ctk.se:8080/v0/countries/regions)

### Request

> GET

### GET Response

Returns countries that have associated regions.

> [{"id":752,"code":"se","name":"Sweden","regions":[{"id":3,"name":"Mälmö"},{"id":2,"name":"Göteborg"},{"id":1,"name":"Stockholm"}]},...]


___

<a name="ping"></a>

## [v0/ping](http://api.mis.ctk.se:8080/v0/ping)

### Request

> GET

### GET Response

Returns a server's test response.

> {"id":1,"content":"Pong!"}


___


<a name="regions"></a>

## [v0/regions](http://api.mis.ctk.se:8080/v0/regions)

### Request

> GET

### GET Response

Returns all regions.

> [{"id":1,"name":"Stockholm","country":{"id":752,"code":"se","name":"Sweden"}},...]


___


<a name="users"></a>

## [v0/users](http://api.mis.ctk.se:8080/v0/users)

Find users according to supplied parameters.

> POST

Required Headers

	Content-Type: application/json

BODY

	[{"name" : "MIS VM PLAYER"}, ...]
	
	OR
	
	[{"id" : 1}, ...]
	
	OR
	
	[{"id" : 1, "name": "MIS VM PLAYER"}, ...]
	
### Response

BODY

> [{"id": 1, "name": "MIS VM PLAYER", "zonesTaken": 0, "uniqueZonesTaken": 0, "points": 0, "totalPoints": 0, "place": 0, "rank": 0, "blocktime": 0}, ...]


___


<a name="zones"></a>

## [v0/zones](http://api.mis.ctk.se:8080/v0/zones)

Query the API for any zone in the service.

### Request

> POST

Required Headers

	Content-Type: application/json

BODY

	[{"name" : "Stenpiren"}, ...]
	
	OR
	
	[{"id" : 2}, ...]
	
	OR
	
	[{"id" : 2}, {"name":"Stenpiren"} ...]
	
### Response

BODY

> [{"latitude":57.705851,"longitude":11.957292,"id":2,"region":{"id":2,"name":"Göteborg","country":{"id":752,"code":"se","name":"Sweden"}},"totalTakeovers":0,"takeoverPoints":0,"name":"Stenpiren","pointsPerHour":0,"dateCreated":"2019-06-26T22:39:17.546+0000","polygon":[{"latitude":57.705,"longitude":12.0},{"latitude":57.705851,"longitude":11.0}]}, ...]


___


<a name="zonesAll"></a>

## [v0/zones/all](http://api.mis.ctk.se:8080/v0/zones/all)

Returns all the zones in the service.

### Request

> GET

### Response

BODY

> [{"latitude":57.705851,"longitude":11.957292,"id":2,"region":{"id":2,"name":"Göteborg","country":{"id":752,"code":"se","name":"Sweden"}},"totalTakeovers":0,"takeoverPoints":0,"name":"Stenpiren","pointsPerHour":0,"dateCreated":"2019-06-26T22:39:17.546+0000","polygon":[{"latitude":57.705,"longitude":12.0},{"latitude":57.705851,"longitude":11.0}]}, ...]


___


## Optional, but recommended header value for all API calls

	Accept-Encoding: gzip

___


## Authorized


<a name="regionsA"></a>

## [v0/regions](http://api.mis.ctk.se:8080/v0/regions)

Create a new region.

### Request

> POST, DELETE

Required Headers

	Content-Type: application/json

POST BODY

	[{"name": "Mölndal", "country": {"id": 752} }, ...]
	
DELETE BODY

	[{"id": 2}, ...]
	
### POST Response

Returns a set of confirmation responses for which regions were created.

BODY

> [{"name": "Mölndal", "country": {"id": 752, "code": null, "name": null}}, ...]


### DELETE Response

Returns a set of objects that were requested to be deleted and if deletion was successful

BODY

> [{"id": 20, "deleted": true}, ...]


___

