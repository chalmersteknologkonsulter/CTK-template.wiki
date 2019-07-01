Possible API calls.
### Authorized
WIP

### Public
* [/zones](#zones)
* [/zones/all](#zonesAll)

_All dates are in [ISO8601](http://en.wikipedia.org/wiki/ISO_8601) time format._

___


<a name="zones"></a>

## [v0/zones](http://api.mis.ctk.se/v0/zones)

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

## [v0/zones/all](http://api.mis.ctk.se/v0/zones/all)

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