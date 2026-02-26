![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Container Image Compliance service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg) 
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.4.9-19F?logo=gitbook&logoColor=white)

> This service collection has been renamed and is still available using the deprecated name. Legacy service collection name: **Compliance Assessments**

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[extAggregateClusterAssessments](#extaggregateclusterassessments)__</td></tr><tr><td>PEP 8</td><td>[aggregate_cluster_assessments](#extaggregateclusterassessments)</td></tr></table> | Get the assessments for each cluster. |
| <table><tr><td colspan='2'>__[extAggregateImageAssessments](#extaggregateimageassessments)__</td></tr><tr><td>PEP 8</td><td>[aggregate_image_assessments](#extaggregateimageassessments)</td></tr></table> | Get the assessments for each image. |
| <table><tr><td colspan='2'>__[extAggregateRulesAssessments](#extaggregaterulesassessments)__</td></tr><tr><td>PEP 8</td><td>[aggregate_rules_assessments](#extaggregaterulesassessments)</td></tr></table> | Get the assessments for each rule. |
| <table><tr><td colspan='2'>__[extAggregateFailedContainersByRulesPath](#extaggregatefailedcontainersbyrulespath)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_containers_by_rules](#extaggregatefailedcontainersbyrulespath)</td></tr></table> | Get the containers grouped into rules on which they failed. |
| <table><tr><td colspan='2'>__[extAggregateFailedContainersCountBySeverity](#extaggregatefailedcontainerscountbyseverity)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_containers_count_by_severity](#extaggregatefailedcontainerscountbyseverity)</td></tr></table> | Get the failed containers count grouped into severity levels. |
| <table><tr><td colspan='2'>__[extAggregateFailedImagesByRulesPath](#extaggregatefailedimagesbyrulespath)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_images_by_rules](#extaggregatefailedimagesbyrulespath)</td></tr></table> | Get the images grouped into rules on which they failed. |
| <table><tr><td colspan='2'>__[extAggregateFailedImagesCountBySeverity](#extaggregatefailedimagescountbyseverity)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_images_count_by_severity](#extaggregatefailedimagescountbyseverity)</td></tr></table> | Get the failed images count grouped into severity levels. |
| <table><tr><td colspan='2'>__[extAggregateFailedRulesByClusters](#extaggregatefailedrulesbyclusters)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_rules_by_clusters](#extaggregatefailedrulesbyclusters)</td></tr></table> | Get the failed rules for each cluster grouped into severity levels. |
| <table><tr><td colspan='2'>__[extAggregateFailedRulesByImages](#extaggregatefailedrulesbyimages)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_rules_by_image](#extaggregatefailedrulesbyimages)</td></tr></table> | Get images with failed rules, rule count grouped by severity for each image. |
| <table><tr><td colspan='2'>__[extAggregateFailedRulesCountBySeverity](#extaggregatefailedrulescountbyseverity)__</td></tr><tr><td>PEP 8</td><td>[aggregate_failed_rules_count_by_severity](#extaggregatefailedrulescountbyseverity)</td></tr></table> | Get the failed rules count grouped into severity levels. |
| <table><tr><td colspan='2'>__[extAggregateRulesByStatus](#extaggregaterulesbystatus)__</td></tr><tr><td>PEP 8</td><td>[aggregate_rules_by_status](#extaggregaterulesbystatus)</td></tr></table> | Get the rules grouped by their statuses. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### extAggregateClusterAssessments
Get the assessments for each cluster.

#### PEP8 method name
*aggregate_cluster_assessments*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/compliance-by-clusters/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| cloud_info.namespace | Kubernetes namespace |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_cluster_assessments(filter="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateClusterAssessments(filter="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateClusterAssessments", filter="string")

print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateImageAssessments
Get the assessments for each image.

#### PEP8 method name
*aggregate_image_assessments*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/compliance-by-images/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __after__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | `after` value from the last response. Leave empty or do not specify for the first request. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | number of images to return in the response after `after` key. Default when not specified: `10000` |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| cloud_info.namespace | Kubernetes namespace |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_image_assessments(after="string", filter="string", limit="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateImageAssessments(after="string", filter="string", limit="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateImageAssessments",
                          after="string",
                          filter="string",
                          limit="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateRulesAssessments
Get the assessments for each rule.

#### PEP8 method name
*aggregate_rules_assessments*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/compliance-by-rules/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_rules_assessments(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateRulesAssessments(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateRulesAssessments", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedContainersByRulesPath
Get the containers grouped into rules on which they failed.

#### PEP8 method name
*aggregate_failed_containers_by_rules*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-containers-by-rules/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| cloud_info.namespace | Kubernetes namespace |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_containers_by_rules(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedContainersByRulesPath(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )


response = falcon.command("extAggregateFailedContainersByRulesPath", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedContainersCountBySeverity
Get the failed containers count grouped into severity levels.

#### PEP8 method name
*aggregate_failed_containers_count_by_severity*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-containers-count-by-severity/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| cloud_info.namespace | Kubernetes namespace |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_containers_count_by_severity(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedContainersCountBySeverity(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateFailedContainersCountBySeverity", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedImagesByRulesPath
Get the images grouped into rules on which they failed.

#### PEP8 method name
*aggregate_failed_images_by_rules*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-images-by-rules/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| cloud_info.namespace | Kubernetes namespace |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_images_by_rules(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedImagesByRulesPath(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateFailedImagesByRulesPath", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedImagesCountBySeverity
Get the failed images count grouped into severity levels.

#### PEP8 method name
*aggregate_failed_images_count_by_severity*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-images-count-by-severity/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| cloud_info.namespace | Kubernetes namespace |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_images_count_by_severity(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedImagesCountBySeverity(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateFailedImagesCountBySeverity", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedRulesByClusters
Get the failed rules for each cluster grouped into severity levels.

#### PEP8 method name
*aggregate_failed_rules_by_clusters*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-rules-by-clusters/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_rules_by_clusters(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedRulesByClusters(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )


response = falcon.command("extAggregateFailedRulesByClusters", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedRulesByImages
Get images with failed rules, rule count grouped by severity for each image.

#### PEP8 method name
*aggregate_failed_rules_by_image*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-rules-by-images/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_rules_by_image(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedRulesByImages(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateFailedRulesByImages", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateFailedRulesCountBySeverity
Get the failed rules count grouped into severity levels.

#### PEP8 method name
*aggregate_failed_rules_count_by_severity*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/failed-rules-count-by-severity/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL). |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest) |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_failed_rules_count_by_severity(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateFailedRulesCountBySeverity(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateFailedRulesCountBySeverity", filter="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)


### extAggregateRulesByStatus
Get the rules grouped by their statuses.

#### PEP8 method name
*aggregate_rules_by_status*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/container-compliance/aggregates/rules-by-status/v2`|

#### Required Scope
![falcon-container-image:read](https://img.shields.io/badge/Falcon_Container_Image-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter results using a query in Falcon Query Language (FQL).|
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

##### Supported Filters

| Filter | Description |
| :-- | :-- |
| asset_type | asset type (`container`, `image`) |
| cid | Customer ID |
| cloud_info.cloud_account_id | Cloud account ID |
| cloud_info.cloud_provider | Cloud provider |
| cloud_info.cloud_region | Cloud region |
| cloud_info.cluster_name | Kubernetes cluster name |
| compliance_finding.framework | Compliance finding framework (available values: `CIS`) |
| compliance_finding.id | Compliance finding ID |
| compliance_finding.name | Compliance finding Name |
| compliance_finding.severity | Compliance finding |
| container_id | Container ID |
| container_name | Container name |
| image_digest | Image digest (sha256 digest)   |
| image_id | Image ID |
| image_registry | Image registry |
| image_repository | Image repository |
| image_tag | Image tag |
| severity | Finding severity (available values: `4` - _critical_, `3` - _high_, `2` - _medium_, `1` - _low_) |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.aggregate_rules_by_status(filter="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import ContainerImageCompliance

# Do not hardcode API credentials!
falcon = ContainerImageCompliance(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.extAggregateRulesByStatus(filter="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("extAggregateRulesByStatus", filter="string")
print(response)
```


> Back to [Table of Contents](#table-of-contents)

