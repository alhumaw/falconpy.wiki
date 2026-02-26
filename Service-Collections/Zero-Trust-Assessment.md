![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Zero Trust Assessment service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[getAssessmentV1](#getassessmentv1)__</td></tr><tr><td>PEP 8</td><td>[get_assessment](#getassessmentv1)</td></tr></table> | Get Zero Trust Assessment data for one or more hosts by providing agent IDs (AID) and a customer ID (CID). |
| <table><tr><td colspan='2'>__[getAuditV1](#getauditv1)__</td></tr><tr><td>PEP 8</td><td>[get_audit](#getauditv1)</td></tr></table> | Get the Zero Trust Assessment audit report for one customer ID (CID). |
| <table><tr><td colspan='2'>__[getAssessmentsByScoreV1](#getassessmentsbyscorev1)__</td></tr><tr><td>PEP 8</td><td>[get_assessments_by_score](#getassessmentsbyscorev1)</td></tr></table> | Get Zero Trust Assessment data for one or more hosts by providing a customer ID (CID) and a range of scores. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### getAssessmentV1
Get Zero Trust Assessment data for one or more hosts by providing agent IDs (AID) and a customer ID (CID).

#### PEP8 method name
*get_assessment*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/zero-trust-assessment/entities/assessments/v1` |

#### Required Scope 
![zero-trust-assessment:read](https://img.shields.io/badge/Zero_Trust_Assessment-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more agent IDs, which you can find in the data.zta file, or the Falcon console. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ZeroTrustAssessment

# Do not hardcode API credentials!
falcon = ZeroTrustAssessment(client_id=CLIENT_ID,
                             client_secret=CLIENT_SECRET
                             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_assessment(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import ZeroTrustAssessment

# Do not hardcode API credentials!
falcon = ZeroTrustAssessment(client_id=CLIENT_ID,
                             client_secret=CLIENT_SECRET
                             )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getAssessmentV1(ids=id_list)
print(response)

```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("getAssessmentV1", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

<a name="getComplianceV1"><!-- Legacy OpID Redirect -->
<a name="getcompliancev1"><!-- Legacy OpID Redirect -->

### getAuditV1
Get the Zero Trust Assessment audit report for one customer ID (CID).

#### PEP8 method name
*get_audit*

#### Deprecated ID
This operation ID has recently been changed. 

> FalconPy supports deprecated IDs and method names via aliases. Developers should consider moving code to leverage the updated ID and method name for this operation whenever possible.

- Legacy Operation ID: `getComplianceV1`
- Legacy PEP8 method name: `get_compliance`

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/zero-trust-assessment/entities/audit/v1` |

#### Required Scope 
![zero-trust-assessment:read](https://img.shields.io/badge/Zero_Trust_Assessment-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword arguments
No keywords or arguments accepted.

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ZeroTrustAssessment

# Do not hardcode API credentials!
falcon = ZeroTrustAssessment(client_id=CLIENT_ID,
                             client_secret=CLIENT_SECRET
                             )

response = falcon.get_audit()
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import ZeroTrustAssessment

# Do not hardcode API credentials!
falcon = ZeroTrustAssessment(client_id=CLIENT_ID,
                             client_secret=CLIENT_SECRET
                             )

response = falcon.getAuditV1()
print(response)

```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("getAuditV1")
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### getAssessmentsByScoreV1
Get Zero Trust Assessment data for one or more hosts by providing a customer ID (CID) and a range of scores.

#### PEP8 method name
*get_assessments_by_score*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/zero-trust-assessment/queries/assessments/v1` |

#### Required Scope 
![zero-trust-assessment:read](https://img.shields.io/badge/Zero_Trust_Assessment-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | [FQL](Falcon-Query-Language) formatted string containing the filter to use to limit results. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The number of scores to return in this response. (Min: 1, Max: 1,000, Default: 100). Use in conjuction with the `after` parameter to limit results. |
| __after__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, do not provided an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | [FQL](Falcon-Query-Language) formatted string containing the sort specification. A single sort field is allowed `score`, which can be sorted ascending or descending. (Defaults to `desc`, Example: `score\|asc` or `score\|desc`). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ZeroTrustAssessment

# Do not hardcode API credentials!
falcon = ZeroTrustAssessment(client_id=CLIENT_ID,
                             client_secret=CLIENT_SECRET
                             )

response = falcon.get_assessments_by_score(filter="string",
                                           limit=integer,
                                           after="string",
                                           sort="string"
                                           )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ZeroTrustAssessment

# Do not hardcode API credentials!
falcon = ZeroTrustAssessment(client_id=CLIENT_ID,
                             client_secret=CLIENT_SECRET
                             )


response = falcon.getAssessmentsByScoreV1(filter="string",
                                          limit=integer,
                                          after="string",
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

response = falcon.command("getAssessmentsByScoreV1",
                          filter="string",
                          limit=integer,
                          after="string",
                          sort="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)