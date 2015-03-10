## Initialization

**new FuelAuth( options )**
* *options*
	* required: yes
	* Type: `Object`
		* clientId - required
		* clientSecret - required
		* authUrl - not required
			* default: https://auth.exacttargetapis.com/v1/requestToken
		* scope - not required
			* can be used to set a client context when a refreshToken is not available

## Setting up the client

```js
var FuelAuth = require( 'fuel-auth' );

// Required Settings
var myClientId     = 'yourClientId';
var myClientSecret = 'yourClientSecret';

// Minimal Initialization
var FuelAuthClient = new FuelAuth({
	clientId: myClientId // required
	, clientSecret: myClientSecret // required
});

// Initialization with extra options
var authUrl      = "https://auth.exacttargetapis.com/v1/requestToken"; //this is the default
var accessToken  = "";
var refreshToken = "";

var FuelAuthClient = new FuelAuth({
	clientId: myClientId // required
	, clientSecret: myClientSecret // required
	, authUrl: authUrl
	, accessToken: accessToken
	, refreshToken: refreshToken
});
```