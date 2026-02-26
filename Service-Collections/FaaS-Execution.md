![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Execution service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.5-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[ReadRequestBody](#readrequestbody)__</td></tr><tr><td>PEP 8</td><td>[read_request_body](#readrequestbody)</td></tr></table> | Retrieve a large request body, such as a file, that has spilled into object storage. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### ReadRequestBody
Retrieve a large request body, such as a file, that has spilled into object storage.

#### PEP8 method name
*read_request_body*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/faas-gateway/entities/execution-request-body/v2`|

#### Required Scope 
![functions:read](https://img.shields.io/badge/Functions-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _text/csv_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Execution ID. |
| __fn__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Function reference. Format: `$fn_id:$fn_version` |
| __filename__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filename to be retrieved. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sha256__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | SHA256 checksum for file to be retrieved. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FaaSExecution

# Do not hardcode API credentials!
falcon = FaaSExecution(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.read_request_body(id="string",
                                    fn="string",
                                    filename="string",
                                    sha256="string"
                                    )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FaaSExecution

# Do not hardcode API credentials!
falcon = FaaSExecution(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.ReadRequestBody(id="string",
                                  fn="string",
                                  filename="string",
                                  sha256="string"
                                  )
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("ReadRequestBody",
                          id="string",
                          fn="string",
                          filename="string",
                          sha256="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)