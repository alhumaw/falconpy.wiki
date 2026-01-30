![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using Service Classes

![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json) 
![Page Updated](https://img.shields.io/badge/Page_Updated-1.4.6-19F?logo=gitbook&logoColor=white)

A _Service Class_ provides a one-to-one interface to a single CrowdStrike API [service collection](Terminology#service-collection) with methods defined for every operation that exists within that [service collection](Terminology#service-collection).

+ [Import and Authentication](#import-and-authentication)
+ [Performing a request](#performing-a-request)
+ [Service Class architecture](#service-class-architecture)

## Import and Authentication
To make use of a [Service Class](Terminology#service-class) to communicate with a specific CrowdStrike API [service collection](Terminology#service-collection), you will need to construct an [instance](Terminology#instance) of it. This involves importing the class, and then providing API credentials and any additional [configuration options](Environment-Configuration) required for your environment.

> For more detail regarding additional configuration options not related to authentication, please review the [Environment Configuration](Environment-Configuration) page.

Service Classes support multiple authentication mechanisms allowing developers to select the solution that best meets their needs.

+ [Direct Authentication](#direct-authentication)
+ [Credential Authentication](#credential-authentication)
+ [Object Authentication](#object-authentication)
+ [Environment Authentication](#environment-authentication)
+ [Context Authentication](#context-authentication)
+ [Legacy Authentication](#legacy-authentication)

#### Passing credentials
> :warning: **WARNING** :warning:
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials.
> Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_NOT_** recommend hard coding API credentials or customer identifiers within source code.

### Direct Authentication
Direct Authentication allows you to pass your credentials directly to the class as keywords when you create it.

```python
from falconpy import Hosts

hosts = Hosts(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)
```

For more detail, please review the full [Direct Authentication](Authenticating-to-the-API#direct-authentication) documentation.

### Credential Authentication
Credential Authentication allows you to pass your credentials as a dictionary directly to the Service Class when you create it.

```python
from falconpy import Hosts

hosts = Hosts(creds={"client_id": CLIENT_ID, "client_secret": CLIENT_SECRET})
```

For more detail, please review the full [Credential Authentication](Authenticating-to-the-API#credential-authentication) documentation.

### Object Authentication
Object Authentication allows you to create an instance of any Service Class (or the [Uber Class](Basic-Uber-Class-usage)), authenticate, and then use this class as the `auth_object` for additional Service Classes. Either [Direct Authentication](#direct-authentication), [Credential Authentication](#credential-authentication) or [Environment Authentication](#environment-authentication) may be used to create the instance of the authenticating class.

#### Object Authentication using keywords

```python
from falconpy import Hosts, OAuth2

auth = OAuth2(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)

hosts = Hosts(auth_object=auth)
```

For more detail, please review the full [Object Authentication](Authenticating-to-the-API#object-authentication) documentation.

#### Object Authentication using a credential dictionary

```python
from falconpy import Detects, Hosts

hosts = Hosts(creds={"client_id": CLIENT_ID, "client_secret": CLIENT_SECRET})
# We do not need to use an instance of the OAuth2 Service Class for Object Authentication.
# Any Service Class can share it's auth_object with another.
detects = Detects(auth_object=hosts)
```

### Environment Authentication
Environment Authentication enables the storage of credentials within the running environment. When present, these credentials
are leveraged to authentication to the CrowdStrike API if no other credentials are provided. These variables are named `FALCON_CLIENT_ID` and `FALCON_CLIENT_SECRET`.

```python
from falconpy import Detects

detects = Detects()

print(detects.query_detects())
```

### Context Authentication
Context Authentication enables the retrieval of the bearer token from the current running context. When present, this token is leveraged for all requests to the API. This authentication mechanism is primarily used in Fusion workflow actions. FalconPy service classes that have authenticated using Context Authentication do not have access to API credentials and cannot automatically renew the bearer token.

> You must be running FalconPy v1.4.3 or greater in order to take advantage of Context Authentication.

```python
from falconpy import Alerts
from crowdstrike.foundry.function import Function, Response

func = Function.instance()

@func.handler(method='POST', path='/data')
def on_query(request, config: Union[Dict[str, any], None]) -> Response:
	with Alerts() as alerts:
		result = alerts.query_alerts_v2()
		return Response(body=result["body"], code=result["status_code"])
```

### Legacy Authentication
In order to make use of legacy authentication, you will first need to create an instance of the [`OAuth2`](OAuth2) [derivative class](Extensibility) in order to generate a token. You may use [Direct Authentication](#direct-authentication), [Credential Authentication](#credential-authentication) or [Environment Authentication](#environment-authentication) when you create an instance of this class.

```python
from falconpy import OAuth2
from falconpy import Hosts

authorization = OAuth2(creds={"client_id": CLIENT_ID, "client_secret": CLIENT_SECRET})

try:
    token = authorization.token()["body"]["access_token"]
    falcon = Hosts(access_token=token)
except:
    token = False
    # Failure handling here
```

For more detail, please review the full [Legacy Authentication](Authenticating-to-the-API#legacy-authentication) documentation.

[Back to Top](#using-service-classes)

---

## Performing a request
Once you have provided your API credentials (and any necessary [customization options](Environment-Configuration)) you are ready to interact with the API service collection. Each Service Class has a method defined for every [Operation](All-Operations) within the [API service collection](Operations-by-Collection). You may leverage either [PEP8](Terminology#PEP8) or [Operation ID](Operations-Overview#Operation-Ids) syntax to perform the operations. Depending on the requirements of the selected operation, different [payloads](Payload-Handling) will also need to be specified at the time of the request. More detail regarding the requirements of specific API operations and their payloads are provided in the wiki page for the related API service collection.

> This examples leverages the [Hosts](Hosts) Service Class to interact with the CrowdStrike API to retrieve the IDs for 5 endpoints.

```python
from falconpy import Hosts

hosts = Hosts(client_id=CLIENT_ID, client_secret=CLIENT_SECRET)

# You can use PEP8 or Operation ID syntax for this call
response = falcon.query_devices_by_filter_scroll(limit=5)
# Show our results
print(response)
```

### API responses
By default, API response results will be in the form of a JSON formatted dictionary or a binary object.
Using FalconPy [v1.3.0](https://github.com/CrowdStrike/falconpy/releases/tag/v1.3.0) or greater, developers are also able to construct Service Classes that return results as [pythonic objects](Response-Handling#pythonic-responses). 

> Review the Content-Type section within the operation details of the related service collection wiki page to identify operations that produce results that are binary and will require being saved to a file.

```json
{
	"status_code": 200,
	"headers": {
		"Server": "nginx",
		"Date": "Sat, 22 Jul 2023 06:11:11 GMT",
		"Content-Type": "application/json",
		"Content-Length": "512",
		"Connection": "keep-alive",
		"Content-Encoding": "gzip",
		"Strict-Transport-Security": "max-age=15724800; includeSubDomains, max-age=31536000; includeSubDomains",
		"X-Cs-Region": "us-1",
		"X-Cs-Traceid": "a1bcd234-efa5-6b78-9012-3c4d56ef7a8b",
		"X-Ratelimit-Limit": "6000",
		"X-Ratelimit-Remaining": "5999"
	},
	"body": {
		"meta": {
			"query_time": 0.006985558,
			"pagination": {
				"total": 21310,
				"offset": "FQluY2x1ZGVfY29udGV4dF91dWlkDnF1ZXJ5VGhlbkZldGNoAhZHTF80UlNJYlRtbV9VVVB2TDNzeXFRAAAAABOoKoMWM1FBbS1nVEVRc0c0YjBsYWdVNnAzUYXASEb8bXRvSVFSS0VsQ3BLd3lZbmRRAAAAABTHsT4WWW0zSVFoM01UM2lmYWlRUFJwdzFwQQ==",
				"expires_at": 1690006391067438708
			},
			"powered_by": "device-api",
			"trace_id": "a1bcd234-efa5-6b78-9012-3c4d56ef7a8b"
		},
		"resources": ["123abcde45f67890a1234b5c6de789f0", "a1b2cde3fa4567bcd8e9f0a1b2c34d5d", "a1b23c45d67e8901fa2a34b56cd78ef9", "1a2b3cd4ef5a67b8c9012dfe34567890", "1a2bcde34f5a6b789012cd3ef456a7b8"],
		"errors": []
	}
}
```

[Back to Top](#using-service-classes)

---

## Service Class architecture
Upon creation, Service Classes authenticate the attached [`auth_object`](Extensibility#falconinterface) using the specified authentication mechanism. The following default functionality is available in all regular Service Classes.

> [OAuth2](OAuth2) is a derivative of the [`FalconInterface`](Extensibility#falconinterface) class, hence it is considered an `auth_object` and does not function like regular Service Classes.

### Attributes
The following attributes are available in all regular Service Classes regardless of [service collection](Terminology#service-collection).

| Name | Purpose | Data type |
| :-- | :-- | :-: |
| `auth_object` | The attached [`FalconInterface`](Extensibility#falconinterface) object used for authentication and maintaining state. | <img src="https://img.shields.io/badge/-FalconInterface-darkred" width="170px" alt="FalconInterface"> |
| `validate_payloads` | Flag indicating if payload contents sent to the API should be validated before being sent. This functionality is only implemented in a limited number of Service Classes at this time. | ![Boolean](https://img.shields.io/badge/-boolean-blue) |


### Methods
The following methods are available in all Service Classes regardless of [service collection](Terminology#service-collection).
Service Classes will also have methods available specific to the [service collection](Operations-by-Collection) they represent.
Documentation regarding specific API operations can be found in the related service collection documentation page.

| Name | Purpose | Returns |
| :-- | :-- | :-- |
| `authenticated`<BR/><BR/>![DEPRECATED](https://img.shields.io/badge/-DEPRECATED-red)  | Method handler that returns the current authentication state. | ![Boolean](https://img.shields.io/badge/-boolean-blue) |
| `login` | This method allows login using existing parent credentials to a child tenant by providing the member_cid argument only. | ![Dictionary](https://img.shields.io/badge/-dictionary-grey) |
| `logout` | This method allows logout using existing parent credentials to a child tenant by providing the member_cid argument only. | ![Dictionary](https://img.shields.io/badge/-dictionary-grey) |
| `child_login` | Performs a request for a bearer token and updates the authentication objects current state. | ![Dictionary](https://img.shields.io/badge/-dictionary-grey) |
| `child_logout` | Revokes the current API bearer token and updates the objects current state. | ![Dictionary](https://img.shields.io/badge/-dictionary-grey) |
| `token_expired`<BR/><BR/>![DEPRECATED](https://img.shields.io/badge/-DEPRECATED-red) | Method handler that returns the current token expiration status. | ![Boolean](https://img.shields.io/badge/-boolean-blue) |

### Properties
The following properties are available in all regular Service Classes regardless of [service collection](Terminology#service-collection).

| Name | Purpose | Mutable? |
| :-- | :-- | :-: |
| `base_url` | The [base URL](Environment-Configuration#base-url) address for the target CrowdStrike API. This can be the shortname, or the full address. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `ssl_verify` | The SSL verification setting (boolean or certificate location). | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `log` | The logger object for this object. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![No](https://img.shields.io/badge/-No-red) |
| `headers` | The headers that are sent for all API requests performed. This includes authentication headers that are requested from the attached [`auth_object`](Extensibility#falconinterface) and any custom headers provided when the object is created via the `ext_headers` keyword argument provide upon construction. | ![No](https://img.shields.io/badge/-No-red) |
| `timeout` | Amount of time before considering a connection as __timed out__. When specififying a float for this value, the timeout is used for the entire request. When specified as a tuple this is used for `read` and `connect`. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `token` | The current token value as a string | ![No](https://img.shields.io/badge/-No-red) |
| `token_status` | The returned status code when the token was generated for this Service Class. For successful authentication scenarios, this value will be `201`. | ![No](https://img.shields.io/badge/-No-red) |
| `token_fail_reason` | API authentication failure reason. This property is only populated upon token generation failure. | ![No](https://img.shields.io/badge/-No-red) |
| `token_stale` | Boolean flag indicating if the current token has expired | ![No](https://img.shields.io/badge/-No-red) |
| `token_valid` | Boolean flag indicating if the current token is valid. | ![No](https://img.shields.io/badge/-No-red) |
| `refreshable` | Boolean flag indicating if the current bearer token can be automatically refreshed. | ![No](https://img.shields.io/badge/-No-red) |
| `debug` | Boolean flag indicating if the current object has debug mode enabled. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute.| ![No](https://img.shields.io/badge/-No-red) |
| `proxy` | Proxy dictionary that is leveraged to perform API requests from this object. This property can be set to a unique value per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically set, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `renew_window` | The amount of time in seconds before the token expires and the token is automatically refreshed. This property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. Changing this value will impact all classes that leverage this same authentication object. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `token_renew_window`<BR /><BR />![DEPRECATED](https://img.shields.io/badge/_DEPRECATED-red) | This property recreates the functionality of a legacy Service Class attribute and is deprecated. Developers should make use of the `renew_window` property to make changes to the token renewal window. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `user_agent` | The `User-Agent` string that is sent as part of the headers for all API requests performed. This property can be set to a unique value per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically set, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `debug_record_count` | The maximum number of records per API call performed to be logged in debug logs. This property can be set to a unique value per Service Class regardless of the setting speficied in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specificially set, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `sanitize_log` | Boolean flag indicating if `client_id`, `client_secret`, `member_cid` and bearer token values should be sanitized from debug logs. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![Yes](https://img.shields.io/badge/-Yes-green) |
| `pythonic` | Boolean flag indicating if results returned from the API should be provided as a JSON dictionary or a pythonic object. This property can be enabled or disabled per Service Class regardless of the setting specified in the attached [`auth_object`](Extensibility#falconinterface).<BR/><BR/>When not specifically enabled or disabled, this property is returned from the [`auth_object`](Extensibility#falconinterface) attribute. | ![No](https://img.shields.io/badge/-No-red) |

[Back to Top](#using-service-classes)

---