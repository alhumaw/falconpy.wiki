![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Cloud GCP Registration service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.5-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_get_entities](#cloud_registration_gcp_get_entities)__</td></tr><tr><td>PEP 8</td><td>[get_entities](#cloud_registration_gcp_get_entities)</td></tr></table> | Retrieve all GCP entities (organizations, folders, projects) grouped by type with support for FQL filtering, sorting, and pagination. |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_trigger_health_check](#cloud_registration_gcp_trigger_health_check)__</td></tr><tr><td>PEP 8</td><td>[trigger_health_check](#cloud_registration_gcp_trigger_health_check)</td></tr></table> | Trigger health check scan for GCP registrations |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_get_registration](#cloud_registration_gcp_get_registration)__</td></tr><tr><td>PEP 8</td><td>[get_registration](#cloud_registration_gcp_get_registration)</td></tr></table> | Retrieve a Google Cloud Registration. |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_put_registration](#cloud_registration_gcp_put_registration)__</td></tr><tr><td>PEP 8</td><td>[update_registration](#cloud_registration_gcp_put_registration)</td></tr></table> | Creates/Updates a Google Cloud Registration. |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_create_registration](#cloud_registration_gcp_create_registration)__</td></tr><tr><td>PEP 8</td><td>[create_registration](#cloud_registration_gcp_create_registration)</td></tr></table> | Create a Google Cloud Registration. |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_update_registration](#cloud_registration_gcp_update_registration)__</td></tr><tr><td>PEP 8</td><td>[cloud_registration_gcp_update_registration](#cloud_registration_gcp_update_registration)</td></tr></table> | Update a Google Cloud Registration. |
| <table><tr><td colspan='2'>__[cloud_registration_gcp_delete_registration](#cloud_registration_gcp_delete_registration)__</td></tr><tr><td>PEP 8</td><td>[delete_registration](#cloud_registration_gcp_delete_registration)</td></tr></table> | Deletes a Google Cloud Registration and returns the deleted registration in the response body. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### cloud_registration_gcp_get_entities
Retrieve all GCP entities (organizations, folders, projects) grouped by type with support for FQL filtering, sorting, and pagination.

#### PEP8 method name
*get_entities*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security-registration-google-cloud/entities/accounts/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:read](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | array (_string_) | Google Cloud Registration IDs to filter by. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL (Falcon Query Language) string for filtering results. Allowed filters: entity_type, entity_id, entity_name, registration_id, registration_name, registration_scope, parent_id, ioa_status, iom_status, created, updated |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Field and direction for sorting results (e.g., `created\|desc`). Sorting applies across all entity types before grouping. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Maximum number of records to return. _Default: 100, Max: 500_. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Starting index of result. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_entities(ids=id_list,
                               filter="string",
                               sort="string",
                               limit=integer,
                               offset=integer
                               )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.cloud_registration_gcp_get_entities(ids=id_list,
                                                      filter="string",
                                                      sort="string",
                                                      limit=integer,
                                                      offset=integer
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

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("cloud_registration_gcp_get_entities",
                          ids=id_list,
                          filter="string",
                          sort="string",
                          limit=integer,
                          offset=integer
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_gcp_trigger_health_check
Trigger health check scan for GCP registrations

#### PEP8 method name
*trigger_health_check*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security-registration-google-cloud/entities/registration-scans/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:write](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-WRITE-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | array (_string_) | GCP Registration IDs |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.trigger_health_check(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.cloud_registration_gcp_trigger_health_check(ids=id_list)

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

response = falcon.command("cloud_registration_gcp_trigger_health_check", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_gcp_get_registration
Retrieve a Google Cloud Registration.

#### PEP8 method name
*get_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security-registration-google-cloud/entities/registrations/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:read](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Google Cloud Registration ID |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.get_registration(ids="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.cloud_registration_gcp_get_registration(ids="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("cloud_registration_gcp_get_registration", ids="string")

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_gcp_put_registration
Creates/Updates a Google Cloud Registration.

#### PEP8 method name
*update_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PUT](https://img.shields.io/badge/-PUT-orange) | `/cloud-security-registration-google-cloud/entities/registrations/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:write](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-WRITE-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. Not required if using other keywords. |
| __deployment_method__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The method of deployment. |
| __entity_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_string_) | The ID of the entity. |
| __excluded_project_patterns__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_string_) | Project patterns that should be excluded. |
| __falcon_client_key_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | API client key ID. |
| __falcon_client_key_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | API client key type. |
| __infra_manager_region__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Infrastructure manager region. |
| __infra_project_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Infrastructure project ID. |
| __labels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Prop labels. |
| __products__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_dictionary_) | Products. |
| __registration_name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration name. |
| __registration_scope__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration scope. |
| __resource_name_prefix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource name prefix. |
| __resource_name_suffix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource name suffix. |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Tags. |
| __wif_project_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | WIF project ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.update_registration(deployment_method="string",
                                      entity_id=["string"],
                                      excluded_project_patterns=["string"],
                                      falcon_client_key_id="string",
                                      falcon_client_key_type="string",
                                      infra_manager_region="string",
                                      infra_project_id="string",
                                      labels={
                                          "additionalProp1": "string",
                                          "additionalProp2": "string",
                                          "additionalProp3": "string"
                                      },
                                      products=[{
                                          "features": ["string"],
                                          "product": "string"
                                      }],
                                      registration_name="string",
                                      registration_scope="string",
                                      resource_name_prefix="string",
                                      resource_name_suffix="string",
                                      tags={
                                          "additionalProp1": "string",
                                          "additionalProp2": "string",
                                          "additionalProp3": "string"
                                      },
                                      wif_project_id="string"
                                      )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.cloud_registration_gcp_put_registration(deployment_method="string",
                                                          entity_id=["string"],
                                                          excluded_project_patterns=["string"],
                                                          falcon_client_key_id="string",
                                                          falcon_client_key_type="string",
                                                          infra_manager_region="string",
                                                          infra_project_id="string",
                                                          labels={
                                                              "additionalProp1": "string",
                                                              "additionalProp2": "string",
                                                              "additionalProp3": "string"
                                                          },
                                                          products=[{
                                                              "features": ["string"],
                                                              "product": "string"
                                                          }],
                                                          registration_name="string",
                                                          registration_scope="string",
                                                          resource_name_prefix="string",
                                                          resource_name_suffix="string",
                                                          tags={
                                                              "additionalProp1": "string",
                                                              "additionalProp2": "string",
                                                              "additionalProp3": "string"
                                                          },
                                                          wif_project_id="string"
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

body_payload = {
    "resources": [
        {
            "deployment_method": "string",
            "entity_id": [
                "string"
            ],
            "excluded_project_patterns": [
                "string"
            ],
            "falcon_client_key_id": "string",
            "falcon_client_key_type": "string",
            "infra_manager_region": "string",
            "infra_project_id": "string",
            "labels": {
                "additionalProp1": "string",
                "additionalProp2": "string",
                "additionalProp3": "string"
            },
            "products": [
                {
                "features": [
                    "string"
                ],
                "product": "string"
                }
            ],
            "registration_name": "string",
            "registration_scope": "string",
            "resource_name_prefix": "string",
            "resource_name_suffix": "string",
            "tags": {
                "additionalProp1": "string",
                "additionalProp2": "string",
                "additionalProp3": "string"
            },
            "wif_project_id": "string"
        }
    ]
}

response = falcon.command("cloud_registration_gcp_put_registration", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_gcp_create_registration
Create a Google Cloud Registration.

#### PEP8 method name
*create_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security-registration-google-cloud/entities/registrations/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:write](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-WRITE-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. |
| __deployment_method__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The method of deployment. |
| __entity_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_string_) | The ID of the entity. |
| __excluded_project_patterns__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_string_) | Project patterns that should be excluded. |
| __falcon_client_key_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | API client key ID. |
| __falcon_client_key_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | API client key type. |
| __infra_manager_region__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Infrastructure manager region. |
| __infra_project_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Infrastructure project ID. |
| __labels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Prop labels. |
| __products__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_dictionary_) | Products. |
| __registration_name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration name. |
| __registration_scope__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration scope. |
| __resource_name_prefix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource name prefix. |
| __resource_name_suffix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource name suffix. |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Tags. |
| __wif_project_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | WIF project ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.create_registration(deployment_method="string",
                                      entity_id=["string"],
                                      excluded_project_patterns=["string"],
                                      falcon_client_key_id="string",
                                      falcon_client_key_type="string",
                                      infra_manager_region="string",
                                      infra_project_id="string",
                                      labels={
                                          "additionalProp1": "string",
                                          "additionalProp2": "string",
                                          "additionalProp3": "string"
                                      },
                                      products=[{
                                          "features": ["string"],
                                          "product": "string"
                                      }],
                                      registration_name="string",
                                      registration_scope="string",
                                      resource_name_prefix="string",
                                      resource_name_suffix="string",
                                      tags={
                                          "additionalProp1": "string",
                                          "additionalProp2": "string",
                                          "additionalProp3": "string"
                                      },
                                      wif_project_id="string"
                                      )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.cloud_registration_gcp_create_registration(deployment_method="string",
                                                             entity_id=["string"],
                                                             excluded_project_patterns=["string"],
                                                             falcon_client_key_id="string",
                                                             falcon_client_key_type="string",
                                                             infra_manager_region="string",
                                                             infra_project_id="string",
                                                             labels={
                                                                 "additionalProp1": "string",
                                                                 "additionalProp2": "string",
                                                                 "additionalProp3": "string"
                                                             },
                                                             products=[{
                                                                 "features": ["string"],
                                                                 "product": "string"
                                                             }],
                                                             registration_name="string",
                                                             registration_scope="string",
                                                             resource_name_prefix="string",
                                                             resource_name_suffix="string",
                                                             tags={
                                                                 "additionalProp1": "string",
                                                                 "additionalProp2": "string",
                                                                 "additionalProp3": "string"
                                                             },
                                                             wif_project_id="string"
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

body_payload = {
    "resources": [
        {
            "deployment_method": "string",
            "entity_id": [
                "string"
            ],
            "excluded_project_patterns": [
                "string"
            ],
            "falcon_client_key_id": "string",
            "falcon_client_key_type": "string",
            "infra_manager_region": "string",
            "infra_project_id": "string",
            "labels": {
                "additionalProp1": "string",
                "additionalProp2": "string",
                "additionalProp3": "string"
            },
            "products": [
                {
                "features": [
                    "string"
                ],
                "product": "string"
                }
            ],
            "registration_name": "string",
            "registration_scope": "string",
            "resource_name_prefix": "string",
            "resource_name_suffix": "string",
            "tags": {
                "additionalProp1": "string",
                "additionalProp2": "string",
                "additionalProp3": "string"
            },
            "wif_project_id": "string"
        }
    ]
}

response = falcon.command("cloud_registration_gcp_create_registration", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_gcp_update_registration
Update a Google Cloud Registration.

#### PEP8 method name
*cloud_registration_gcp_update_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/cloud-security-registration-google-cloud/entities/registrations/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:write](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-WRITE-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Google Cloud Registration ID. |
| __deployment_method__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The method of deployment. |
| __entity_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_string_) | The ID of the entity. |
| __excluded_project_patterns__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_string_) | Project patterns that should be excluded. |
| __falcon_client_key_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | API client key ID. |
| __falcon_client_key_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | API client key type. |
| __infra_manager_region__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Infrastructure manager region. |
| __infra_project_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Infrastructure project ID. |
| __labels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Prop labels. |
| __products__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | array (_dictionary_) | Products. |
| __registration_name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration name. |
| __registration_scope__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration scope. |
| __resource_name_prefix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource name prefix. |
| __resource_name_suffix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource name suffix. |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Tags. |
| __wif_project_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | WIF project ID. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.cloud_registration_gcp_update_registration(ids="string",
                                                             deployment_method="string",
                                                             entity_id=["string"],
                                                             excluded_project_patterns=["string"],
                                                             falcon_client_key_id="string",
                                                             falcon_client_key_type="string",
                                                             infra_manager_region="string",
                                                             infra_project_id="string",
                                                             labels={
                                                                 "additionalProp1": "string",
                                                                 "additionalProp2": "string",
                                                                 "additionalProp3": "string"
                                                             },
                                                             products=[{
                                                                 "features": ["string"],
                                                                 "product": "string"
                                                             }],
                                                             registration_name="string",
                                                             registration_scope="string",
                                                             resource_name_prefix="string",
                                                             resource_name_suffix="string",
                                                             tags={
                                                                 "additionalProp1": "string",
                                                                 "additionalProp2": "string",
                                                                 "additionalProp3": "string"
                                                             },
                                                             wif_project_id="string"
                                                             )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.cloud_registration_gcp_update_registration(ids="string",
                                                             deployment_method="string",
                                                             entity_id=["string"],
                                                             excluded_project_patterns=["string"],
                                                             falcon_client_key_id="string",
                                                             falcon_client_key_type="string",
                                                             infra_manager_region="string",
                                                             infra_project_id="string",
                                                             labels={
                                                                 "additionalProp1": "string",
                                                                 "additionalProp2": "string",
                                                                 "additionalProp3": "string"
                                                             },
                                                             products=[{
                                                                 "features": ["string"],
                                                                 "product": "string"
                                                             }],
                                                             registration_name="string",
                                                             registration_scope="string",
                                                             resource_name_prefix="string",
                                                             resource_name_suffix="string",
                                                             tags={
                                                                 "additionalProp1": "string",
                                                                 "additionalProp2": "string",
                                                                 "additionalProp3": "string"
                                                             },
                                                             wif_project_id="string"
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

body_payload = {
    "resources": [
        {
            "deployment_method": "string",
            "entity_id": [
                "string"
            ],
            "excluded_project_patterns": [
                "string"
            ],
            "falcon_client_key_id": "string",
            "falcon_client_key_type": "string",
            "infra_manager_region": "string",
            "infra_project_id": "string",
            "labels": {
                "additionalProp1": "string",
                "additionalProp2": "string",
                "additionalProp3": "string"
            },
            "products": [
                {
                "features": [
                    "string"
                ],
                "product": "string"
                }
            ],
            "registration_name": "string",
            "registration_scope": "string",
            "resource_name_prefix": "string",
            "resource_name_suffix": "string",
            "tags": {
                "additionalProp1": "string",
                "additionalProp2": "string",
                "additionalProp3": "string"
            },
            "wif_project_id": "string"
        }
    ]
}

response = falcon.command("cloud_registration_gcp_update_registration",
                          body=body_payload,
                          ids="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_gcp_delete_registration
Deletes a Google Cloud Registration and returns the deleted registration in the response body.

#### PEP8 method name
*delete_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/cloud-security-registration-google-cloud/entities/registrations/v1`|

#### Required Scope
![cloud-security-google-cloud-registration:write](https://img.shields.io/badge/Cloud_Security_Google_Cloud_Registration-WRITE-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Google Cloud Registration ID |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.delete_registration(ids="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudGoogleCloudRegistration

# Do not hardcode API credentials!
falcon = CloudGoogleCloudRegistration(client_id=CLIENT_ID,
                              client_secret=CLIENT_SECRET
                              )

response = falcon.cloud_registration_gcp_delete_registration(ids="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("cloud_registration_gcp_delete_registration", ids="string")

print(response)
```

> Back to [Table of Contents](#table-of-contents)
