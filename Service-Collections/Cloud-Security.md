![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Cloud Security service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page%20Updated-1.5.5-19F?logo=gitbook&logoColor=white)


## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[combined_cloud_risks](#combined_cloud_risks)__</td></tr><tr><td>PEP8</td><td>[combined_cloud_risks](#combined_cloud_risks)</td></tr></table> | Get cloud risks with full details based on filters and sort criteria. |
| <table><tr><td colspan='2'>__[ListCloudGroupsExternal](#listcloudgroupsexternal)__</td></tr><tr><td>PEP 8</td><td>[list_cloud_groups](#listcloudgroupsexternal)</td></tr></table> | Query Cloud Groups and return entities with full details. |
| <table><tr><td colspan='2'>__[ListCloudGroupsByIDExternal](#listcloudgroupsbyidexternal)__</td></tr><tr><td>PEP8</td><td>[list_cloud_groups_by_id](#listcloudgroupsbyidexternal)</td></tr></table> | Retrieve Cloud Groups by their UUIDs. |
| <table><tr><td colspan='2'>__[CreateCloudGroupExternal](#createcloudgroupexternal)__</td></tr><tr><td>PEP8</td><td>[create_cloud_group](#createcloudgroupexternal)</td></tr></table> | Create a new Cloud Group with specified properties and selectors. |
| <table><tr><td colspan='2'>__[UpdateCloudGroupExternal](#updatecloudgroupexternal)__</td></tr><tr><td>PEP8</td><td>[update_cloud_group](#updatecloudgroupexternal)</td></tr></table> | Update an existing Cloud Group's properties. |
| <table><tr><td colspan='2'>__[DeleteCloudGroupsExternal](#deletecloudgroupsexternal)__</td></tr><tr><td>PEP 8</td><td>[delete_cloud_groups](#deletecloudgroupsexternal)</td></tr></table> | Delete Cloud Groups in batch by their UUIDs. |
| <table><tr><td colspan='2'>__[ListCloudGroupIDsExternal](#listcloudgroupidsexternal)__</td></tr><tr><td>PEP8</td><td>[list_cloud_group_ids](#listcloudgroupidsexternal)</td></tr></table> | Query Cloud Groups and return only their IDs. |


#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.

### combined_cloud_risks
Get cloud risks with full details based on filters and sort criteria.

#### PEP8 method name
*combined_cloud_risks*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security-risks/combined/cloud-risks/v1`|

#### Required Scope
![cloud-security-api-risks:read](https://img.shields.io/badge/Cloud_Security_API_Risks-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL string to filter results in Falcon Query Language (FQL). Supported fields: account_id, account_name, asset_gcrn, asset_id, asset_name, asset_region, asset_type, cloud_group, cloud_provider, first_seen, last_seen, resolved_at, risk_factor, rule_id, rule_name, service_category, severity, status, suppressed_by, suppressed_reason, tags |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | The field to sort on. Use \|asc or \|desc suffix to specify sort direction. Supported fields: account_id, account_name, asset_id, asset_name, asset_region, asset_type, cloud_provider, first_seen, last_seen, resolved_at, rule_name, service_category, severity, status |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | The maximum number of items to return. When not specified or 0, 500 is used. When larger than 1000, 1000 is used. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Offset returned risks |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.combined_cloud_risks(filter="string",
                                       sort="string",
                                       limit=integer,
                                       offset=integer
                                       )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.combined_cloud_risks(filter="string",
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

response = falcon.command("combined_cloud_risks",
                          filter="string",
                          sort="string",
                          limit=integer,
                          offset=integer
                          )
print(response)
```

### ListCloudGroupsExternal
Query Cloud Groups and return entities with full details.

#### PEP8 method name
*list_cloud_groups_external*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security/combined/cloud-groups/v1`|

#### Required Scope
![cloud-groups-v2:read](https://img.shields.io/badge/Cloud_Groups_V2-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | A valid FQL filter. Supports filtering groups by: Group properties: name, description, created_at, updated_at. Selector properties: cloud_provider, account_id, region, cloud_provider_tag, image_registry, image_repository, image_tag. Group tags: business_unit, business_impact, environment |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | A valid sort string. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | The starting position of the list operation. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | The maximum number of cloud groups to retrieve. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.list_cloud_groups(filter="string",
                                    sort="string",
                                    offset="string",
                                    limit="string"
                                    )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.ListCloudGroupsExternal(filter="string",
                                          sort="string",
                                          offset="string",
                                          limit="string"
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

response = falcon.command("ListCloudGroupsExternal",
                          filter="string",
                          sort="string",
                          offset="string",
                          limit="string"
                          )
print(response)
```

### ListCloudGroupsByIDExternal
Retrieve Cloud Groups by their UUIDs.

#### PEP8 method name
*list_cloud_groups_by_id_external*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security/entities/cloud-groups/v1`|

#### Required Scope
![cloud-groups-v2:read](https://img.shields.io/badge/Cloud_Groups-V2-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Cloud Groups UUIDs to retrieve |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.list_cloud_groups_by_id(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.ListCloudGroupsByIDExternal(ids=id_list)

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

response = falcon.command("ListCloudGroupsByIDExternal", ids=id_list)

print(response)
```

### CreateCloudGroupExternal
Create a new Cloud Group with specified properties and selectors.

#### PEP8 method name
*create_cloud_group_external*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security/entities/cloud-groups/v1`|

#### Required Scope
![cloud-groups-v2:write](https://img.shields.io/badge/Cloud_Groups_V2-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _dictionary_ | Full body payload in JSON format. Not required if using other keywords. |
| __business_impact__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Business impact. |
| __business_unit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Business unit. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Description. |
| __environment__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Environment. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Name. |
| __owners__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | array (_string_) | Owners. |
| __selectors__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _dictionary_ | Selectors. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.create_cloud_group(business_impact="high",
                                      business_unit="string",
                                      description="string",
                                      environment="dev",
                                      name="string",
                                      owners=["string"],
                                      selectors={
                                          "cloud_resources": [
                                              {
                                                  "account_ids": ["string"],
                                                  "cloud_provider": "aws",
                                                  "filters": {
                                                      "region": ["string"],
                                                      "tags": ["string"]
                                                  }
                                              }
                                          ],
                                          "images": [
                                              {
                                                  "filters": {
                                                      "repository": ["string"],
                                                      "tag": ["string"]
                                                  },
                                                  "registry": "string"
                                              }
                                          ]
                                      }
                                      )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.CreateCloudGroupExternal(business_impact="high",
                                            business_unit="string",
                                            description="string",
                                            environment="dev",
                                            name="string",
                                            owners=["string"],
                                            selectors={
                                                "cloud_resources": [
                                                    {
                                                        "account_ids": ["string"],
                                                        "cloud_provider": "aws",
                                                        "filters": {
                                                            "region": ["string"],
                                                            "tags": ["string"]
                                                        }
                                                    }
                                                ],
                                                "images": [
                                                    {
                                                        "filters": {
                                                            "repository": ["string"],
                                                            "tag": ["string"]
                                                        },
                                                        "registry": "string"
                                                    }
                                                ]
                                            }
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
    "business_impact": "high",
    "business_unit": "string",
    "description": "string",
    "environment": "dev",
    "name": "string",
    "owners": [
        "string"
    ],
    "selectors": {
        "cloud_resources": [
        {
            "account_ids": [
            "string"
            ],
            "cloud_provider": "aws",
            "filters": {
                "region": [
                    "string"
                ],
                "tags": [
                    "string"
                ]
            }
        }
        ],
        "images": [
        {
            "filters": {
                "repository": [
                    "string"
                ],
                "tag": [
                    "string"
                ]
            },
            "registry": "string"
        }
        ]
    }
}

response = falcon.command("CreateCloudGroupExternal", body=body_payload)

print(response)
```

### UpdateCloudGroupExternal
Update an existing Cloud Group's properties.

#### PEP8 method name
*update_cloud_group_external*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/cloud-security/entities/cloud-groups/v1`|

#### Required Scope
![cloud-groups-v2:write](https://img.shields.io/badge/Cloud_Groups_V2-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG+i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __group__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _dictionary_ | Complete group payload to update. |
| __business_impact__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Business impact. |
| __business_unit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Business unit. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Description. |
| __environment__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Environment. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _string_ | Name. |
| __owners__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | array (_string_) | Owners. |
| __selectors__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="40"> | query | _dictionary_ | Selectors. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

group_payload = {
    "business_impact": "high",
    "business_unit": "string",
    "description": "string",
    "environment": "dev",
    "name": "string",
    "owners": [
        "string"
    ],
    "selectors": {
        "cloud_resources": [
        {
            "account_ids": [
            "string"
            ],
            "cloud_provider": "aws",
            "filters": {
                "region": [
                    "string"
                ],
                "tags": [
                    "string"
                ]
            }
        }
        ],
        "images": [
        {
            "filters": {
                "repository": [
                    "string"
                ],
                "tag": [
                    "string"
                ]
            },
            "registry": "string"
        }
        ]
    }
}

response = falcon.update_cloud_group(group=group_payload)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

group_payload = {
    "business_impact": "high",
    "business_unit": "string",
    "description": "string",
    "environment": "dev",
    "name": "string",
    "owners": [
        "string"
    ],
    "selectors": {
        "cloud_resources": [
        {
            "account_ids": [
            "string"
            ],
            "cloud_provider": "aws",
            "filters": {
                "region": [
                    "string"
                ],
                "tags": [
                    "string"
                ]
            }
        }
        ],
        "images": [
        {
            "filters": {
                "repository": [
                    "string"
                ],
                "tag": [
                    "string"
                ]
            },
            "registry": "string"
        }
        ]
    }
}

response = falcon.UpdateCloudGroupExternal(group=group_payload)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

group_payload = {
    "business_impact": "high",
    "business_unit": "string",
    "description": "string",
    "environment": "dev",
    "name": "string",
    "owners": [
        "string"
    ],
    "selectors": {
        "cloud_resources": [
        {
            "account_ids": [
            "string"
            ],
            "cloud_provider": "aws",
            "filters": {
                "region": [
                    "string"
                ],
                "tags": [
                    "string"
                ]
            }
        }
        ],
        "images": [
        {
            "filters": {
                "repository": [
                    "string"
                ],
                "tag": [
                    "string"
                ]
            },
            "registry": "string"
        }
        ]
    }
}

response = falcon.command("UpdateCloudGroupExternal", group=group_payload)

print(response)
```

### DeleteCloudGroupsExternal
Delete Cloud Groups in batch by their UUIDs.

#### PEP8 method name
*delete_cloud_groups_external*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/cloud-security/entities/cloud-groups/v1`|

#### Required Scope
![cloud-groups-v2:write](https://img.shields.io/badge/Cloud_Groups_V2-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Cloud Groups UUIDs to delete |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_cloud_groups(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteCloudGroupsExternal(ids=id_list)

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

response = falcon.command("DeleteCloudGroupsExternal", ids=id_list)

print(response)
```

### ListCloudGroupIDsExternal
Query Cloud Groups and return only their IDs.

#### PEP8 method name
*list_cloud_group_ids_external*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security/queries/cloud-groups/v1`|

#### Required Scope
![cloud-groups-v2:read](https://img.shields.io/badge/Cloud_Groups_V2-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | A valid FQL filter. Supports filtering groups by: Group properties: name, description, created_at, updated_at. Selector properties: cloud_provider, account_id, region, cloud_provider_tag, image_registry, image_repository, image_tag. Group tags: business_unit, business_impact, environment |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | A valid sort string. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | The starting position of the list operation. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | The maximum number of cloud groups to retrieve. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required if using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.list_group_ids(filter="string",
                                 sort="string",
                                 offset="string",
                                 limit="string"
                                 )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudSecurity

# Do not hardcode API credentials!
falcon = CloudSecurity(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.ListCloudGroupIDsExternal(filter="string",
                                            sort="string",
                                            offset="string",
                                            limit="string"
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

response = falcon.command("ListCloudGroupIDsExternal",
                          filter="string",
                          sort="string",
                          offset="string",
                          limit="string"
                          )
print(response)
```
