![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the OAuth2 service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.5-19F?logo=gitbook&logoColor=white)

Unlike regular Service Classes, the _OAuth2_ Service Class inherits from the [`FalconInterface`](Extensibility#falconinterface) object, meaning the _OAuth2_ Service Class also represents the _authorization object_ used by regular Service Classes for all authentication processing and state management.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[oauth2RevokeToken](#oauth2revoketoken)__</td></tr><tr><td>PEP 8</td><td>[revoke](#oauth2revoketoken)</td></tr></table> | Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan. |
| <table><tr><td colspan='2'>__[oauth2AccessToken](#oauth2accesstoken)__</td></tr><tr><td>PEP 8</td><td>[token](#oauth2accesstoken)</td></tr></table> | Generate an OAuth2 access token |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### oauth2RevokeToken
Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan.

#### PEP8 method name
*revoke*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/oauth2/revoke` |

#### Content-Type
- Consumes: _application/x-www-form-urlencoded_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __data__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="90"> | formData | _string_ | Full data payload in JSON format containing the OAuth2 access token you want to revoke. |
| __client_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="90"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | formData | _string_ | API client ID for the access token you want to revoke. <BR/><BR/>**Not Required** |
| __token__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="90"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | formData | _string_ | The OAuth2 access token you want to revoke. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import OAuth2

# Do not hardcode API credentials!
falcon = OAuth2(client_id=CLIENT_ID,
                client_secret=CLIENT_SECRET
                )

response = falcon.revoke(token="string", client_id="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import OAuth2

# Do not hardcode API credentials!
falcon = OAuth2(client_id=CLIENT_ID,
                client_secret=CLIENT_SECRET
                )

response = falcon.oauth2RevokeToken(token="string", client_id="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

PAYLOAD = {
    "client_id": "string",
    "token": "string"
}

response = falcon.command("oauth2RevokeToken", data=PAYLOAD)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### oauth2AccessToken
Generate an OAuth2 access token

#### PEP8 method name
*token*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/oauth2/token` |

#### Content-Type
- Consumes: _application/x-www-form-urlencoded_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __data__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="90"> | formData | _string_ | Full data payload in JSON format containing your API credentials. CID scoping can also be provided here. |

#### Usage

##### Service class example (PEP8 syntax)
> This example will generate a token using the credentials
provided when creating an instance of the Service Class.

```python
from falconpy import OAuth2

# Do not hardcode API credentials!
falcon = OAuth2(client_id=CLIENT_ID,
                client_secret=CLIENT_SECRET
                )

response = falcon.token()
print(response)

```

##### Service class example (Operation ID syntax)
> This example will generate a token using the credentials
provided when creating an instance of the Service Class.

```python
from falconpy import OAuth2

# Do not hardcode API credentials!
falcon = OAuth2(client_id=CLIENT_ID,
                client_secret=CLIENT_SECRET
                )

response = falcon.oauth2AccessToken()
print(response)

```

##### Uber class example
> This example demonstrates generating a token that is potentially
different than the token generated when you create an instance
of the Uber class.

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

PAYLOAD = {
    "client_id": "string",
    "client_secret": "string",
    "member_cid": "string"
}

response = falcon.command("oauth2AccessToken", data=PAYLOAD)
print(response)

```

> Back to [Table of Contents](#table-of-contents)