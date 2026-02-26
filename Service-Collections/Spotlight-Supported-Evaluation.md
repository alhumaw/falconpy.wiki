![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Spotlight Supported Evaluation service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.5-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[combinedSupportedEvaluationExt](#combinedsupportedevaluationext)__</td></tr><tr><td>PEP 8</td><td>[get_supported_evaluations](#combinedsupportedevaluationext)</td></tr></table> | Perform a combined query and get for RiskSupportedEvaluation entities. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### combinedSupportedEvaluationExt
Perform a combined query and get for RiskSupportedEvaluation entities.

#### PEP8 method name
*get_supported_evaluations*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/spotlight/combined/supported-evaluation-external/v1` |

#### Required Scope
![risk-platform-risk:read](https://img.shields.io/badge/Risk_Platform_Risk-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __after__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter items using a query in Falcon Query Language (FQL). Wildcards `*` and empty filter values are unsupported. Available filter fields that support exact match: `id`, `risk_id`, `risk_provider`, `finding_provider`, `platform`. Available filter fields that support range comparisons (>, <, >=, <=): `created_timestamp`, `updated_timestamp`. _Required_. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | The number of items to return in this response (default: 100, max: 400). Use with the `after` parameter to manage pagination of results. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Starting index of overall result set from which to return ids. |
| __risk_provider__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string or list of strings_ | Zero or more risk providers. Zero means all. Supported values: `S` (for Falcon sensor). |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort vulnerabilities by their properties. Available sort options: `created_timestamp\|asc/desc`, `updated_timestamp\|asc/desc`. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import SpotlightSupportedEvaluation

# Do not hardcode API credentials!
falcon = SpotlightSupportedEvaluation(client_id=CLIENT_ID,
                                      client_secret=CLIENT_SECRET
                                      )

response = falcon.get_supported_evaluations(after="string",
                                            filter="string",
                                            limit=integer,
                                            offset="string",
                                            risk_provider="string",
                                            sort="string"
                                            )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import SpotlightSupportedEvaluation

# Do not hardcode API credentials!
falcon = SpotlightSupportedEvaluation(client_id=CLIENT_ID,
                                      client_secret=CLIENT_SECRET
                                      )

response = falcon.combinedSupportedEvaluationExt(after="string",
                                                  filter="string",
                                                  limit=integer,
                                                  offset="string",
                                                  risk_provider="string",
                                                  sort="string"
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

response = falcon.command("combinedSupportedEvaluationExt",
                          after="string",
                          filter="string",
                          limit=integer,
                          offset="string",
                          risk_provider="string",
                          sort="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)
