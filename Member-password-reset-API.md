## member/password/reset API is called both as get and post request.

#### As GET

|Info|Description|
|----|-----------|
|url|/mapi/(version)/member/password/reset/|
|method|GET|

##### Request Parameters
* ```email``` - String


***

#### As POST

|Info|Description|
|----|-----------|
|url|/mapi/(version)/member/password/reset/|
|method|POST|
|authentication required|Yes|

##### Request Parameters
* ```otp``` - String
* ```email``` - String
* ```new_password``` - String

##### Response
{"status": 0, "message": "Password successfully changed", "response": {}}