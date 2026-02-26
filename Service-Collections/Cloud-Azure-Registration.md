![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Cloud Azure Registration service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.5-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[cloud_registration_azure_create_registration](#cloud_registration_azure_create_registration)__</td></tr><tr><td>PEP 8</td><td>[create_registration](#cloud_registration_azure_create_registration)</td></tr></table> | Create an Azure registration for a tenant. |
| <table><tr><td colspan='2'>__[cloud_registration_azure_delete_legacy_subscription](#cloud_registration_azure_delete_legacy_subscription)__</td></tr><tr><td>PEP 8</td><td>[delete_legacy_subscription](#cloud_registration_azure_delete_legacy_subscription)</td></tr></table> | Delete existing legacy Azure subscriptions. |
| <table><tr><td colspan='2'>__[cloud_registration_azure_delete_registration](#cloud_registration_azure_delete_registration)__</td></tr><tr><td>PEP 8</td><td>[delete_registration](#cloud_registration_azure_delete_registration)</td></tr></table> | Deletes existing Azure registrations. |
| <table><tr><td colspan='2'>__[cloud_registration_azure_download_script](#cloud_registration_azure_download_script)__</td></tr><tr><td>PEP 8</td><td>[download_script](#cloud_registration_azure_download_script)</td></tr></table> | Retrieve script to create resources |
| <table><tr><td colspan='2'>__[cloud_registration_azure_get_registration](#cloud_registration_azure_get_registration)__</td></tr><tr><td>PEP 8</td><td>[get_registration](#cloud_registration_azure_get_registration)</td></tr></table> | Retrieve existing Azure registration for a tenant. |
| <table><tr><td colspan='2'>__[cloud_registration_azure_trigger_health_check](#cloud_registration_azure_trigger_health_check)__</td></tr><tr><td>PEP 8</td><td>[health_check](#cloud_registration_azure_trigger_health_check)</td></tr></table> | Trigger health check scan for Azure registrations |
| <table><tr><td colspan='2'>__[cloud_registration_azure_update_registration](#cloud_registration_azure_update_registration)__</td></tr><tr><td>PEP 8</td><td>[update_registration](#cloud_registration_azure_update_registration)</td></tr></table> | Update an existing Azure registration for a tenant. |
| <table><tr><td colspan='2'>__[cloud_registration_azure_validate_registration](#cloud_registration_azure_validate_registration)__</td></tr><tr><td>PEP 8</td><td>[validate_registration](#cloud_registration_azure_validate_registration)</td></tr></table> | Validate an Azure registration by checking service principal, role assignments and deployment stack |
| <table><tr><td colspan='2'>__[download_azure_script](#download_azure_script)__</td></tr><tr><td>PEP 8</td><td>[deployment_script](#download_azure_script)</td></tr></table> | Download Azure deployment script (Terraform or Bicep) |


#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### cloud_registration_azure_get_registration
Retrieve existing Azure registration for a tenant.

#### PEP8 method name
*get_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security-registration-azure/entities/registrations/v1`|

#### Required Scope
![cloud-security-azure-registration:read](https://img.shields.io/badge/Cloud_Security_Azure_Registration-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Tenant ID |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                               client_secret=CLIENT_SECRET
                               )

response = falcon.get_registration(tenant_id="string")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                               client_secret=CLIENT_SECRET
                               )

response = falcon.cloud_registration_azure_get_registration(tenant_id="string")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("cloud_registration_azure_get_registration", tenant_id="string")
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_trigger_health_check
Trigger health check scan for Azure registrations

#### PEP8 method name
*health_check*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security-registration-azure/entities/registrations/healthcheck/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __tenant_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Azure tenant IDs |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.health_check(tenant_ids=["string1", "string2"])

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.cloud_registration_azure_trigger_health_check(tenant_ids=["string1", "string2"])

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("cloud_registration_azure_trigger_health_check", tenant_ids=["string"])

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_create_registration
Create an Azure registration for a tenant.

#### PEP8 method name
*create_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security-registration-azure/entities/registrations/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. |
| __account_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure account type. |
| __additional_features__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Additional features. |
| __additional_properties__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Additional properties. |
| __api_client_key_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure API client key ID. |
| __api_client_key_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure API client key type. |
| __cs_infra_region__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | CrowdStrike infrastructure region. |
| __cs_infra_subscription_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | CrowdStrike infrastructure subscription ID. |
| __deployment_method__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Deployment method. |
| __deployment_stack_host_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure deployment stack host ID. |
| __deployment_stack_name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure deployment stack name. |
| __dspm_regions__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | DSPM regions. |
| __environment__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure environment. |
| __event_hub_settings__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Azure Event Hub settings. |
| __management_group_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Azure management group IDs. |
| __microsoft_graph_permission_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Microsoft Graph permission IDs. |
| __microsoft_graph_permissions_ids_readonly__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _boolean_ | Flag indicating if Microsoft Graph permission IDs are read-only. |
| __products__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Products. |
| __resource_name_prefix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource naming prefix. |
| __resource_name_suffix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource naming suffix. |
| __status__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration status. |
| __subscription_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Azure subscription IDs. |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Additional tags. |
| __template_version__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Deployment template version. |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure tenant ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

additional_features = [
    {
        "feature": "string",
        "product": "string",
        "subscription_ids": ["string"]
    }
]
event_hub_settings = [
    {
        "cid": "string",
        "consumer_group": "string",
        "event_hub_id": "string",
        "purpose": "string",
        "tenant_id": "string"
    }
]
products = [
    {
        "features": ["string"],
        "product": "string"
    }
]
tags = {
    "key": "value"
}

response = falcon.create_registration(account_type="string",
                                      additional_features=additional_features,
                                      additional_properties={},
                                      api_client_key_id="string",
                                      api_client_key_type="string",
                                      cs_infra_region="string",
                                      cs_infra_subscription_id="string",
                                      deployment_method="string",
                                      deployment_stack_host_id="string",
                                      deployment_stack_name="string",
                                      dspm_regions=["string1", "string2"],
                                      environment="string",
                                      event_hub_settings=event_hub_settings,
                                      management_group_ids=["string1", "string2"],
                                      microsoft_graph_permission_ids=["string1", "string2"],
                                      microsoft_graph_permissions_ids_readonly=True,
                                      products=products,
                                      resource_name_prefix="string",
                                      resource_name_suffix="string",
                                      status="string",
                                      subscription_ids=["string1", "string2"],
                                      tags=tags,
                                      template_version="string",
                                      tenant_id="string"
                                      )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

additional_features = [
    {
        "feature": "string",
        "product": "string",
        "subscription_ids": ["string"]
    }
]
event_hub_settings = [
    {
        "cid": "string",
        "consumer_group": "string",
        "event_hub_id": "string",
        "purpose": "string",
        "tenant_id": "string"
    }
]
products = [
    {
        "features": ["string"],
        "product": "string"
    }
]
tags = {
    "key": "value"
}

response = falcon.cloud_registration_azure_create_registration(account_type="string",
                                                               additional_features=additional_features,
                                                               additional_properties={},
                                                               api_client_key_id="string",
                                                               api_client_key_type="string",
                                                               cs_infra_region="string",
                                                               cs_infra_subscription_id="string",
                                                               deployment_method="string",
                                                               deployment_stack_host_id="string",
                                                               deployment_stack_name="string",
                                                               dspm_regions=["string1", "string2"],
                                                               environment="string",
                                                               event_hub_settings=event_hub_settings,
                                                               management_group_ids=["string1", "string2"],
                                                               microsoft_graph_permission_ids=["string1", "string2"],
                                                               microsoft_graph_permissions_ids_readonly=True,
                                                               products=products,
                                                               resource_name_prefix="string",
                                                               resource_name_suffix="string",
                                                               status="string",
                                                               subscription_ids=["string1", "string2"],
                                                               tags=tags,
                                                               template_version="string",
                                                               tenant_id="string"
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

body = {
    "resource": {
        "account_type": "string",
        "additional_features": [
            {
                "feature": "string",
                "product": "string",
                "subscription_ids": [
                    "string"
                ]
            }
        ],
        "additional_properties": {},
        "api_client_key_id": "string",
        "api_client_key_type": "string",
        "cs_infra_region": "string",
        "cs_infra_subscription_id": "string",
        "deployment_method": "string",
        "deployment_stack_host_id": "string",
        "deployment_stack_name": "string",
        "dspm_regions": [
            "string"
        ],
        "environment": "string",
        "event_hub_settings": [
            {
                "cid": "string",
                "consumer_group": "string",
                "event_hub_id": "string",
                "purpose": "string",
                "tenant_id": "string"
            }
        ],
        "management_group_ids": [
            "string"
        ],
        "microsoft_graph_permission_ids": [
            "string"
        ],
        "microsoft_graph_permission_ids_readonly": true,
        "products": [
            {
                "features": [
                    "string"
                ],
                "product": "string"
            }
        ],
        "resource_name_prefix": "string",
        "resource_name_suffix": "string",
        "status": "string",
        "subscription_ids": [
            "string"
        ],
        "tags": {
            "key": "value"
        },
        "template_version": "string",
        "tenant_id": "string"
    }
}

response = falcon.command("cloud_registration_azure_create_registration", body=body)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_update_registration
Update an existing Azure registration for a tenant.

#### PEP8 method name
*update_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/cloud-security-registration-azure/entities/registrations/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. |
| __account_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure account type. |
| __additional_features__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Additional features. |
| __additional_properties__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Additional properties. |
| __api_client_key_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure API client key ID. |
| __api_client_key_type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure API client key type. |
| __cs_infra_region__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | CrowdStrike infrastructure region. |
| __cs_infra_subscription_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | CrowdStrike infrastructure subscription ID. |
| __deployment_method__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Deployment method. |
| __deployment_stack_host_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure deployment stack host ID. |
| __deployment_stack_name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure deployment stack name. |
| __dspm_regions__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | DSPM regions. |
| __environment__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure environment. |
| __event_hub_settings__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Azure Event Hub settings. |
| __management_group_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Azure management group IDs. |
| __microsoft_graph_permission_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Microsoft Graph permission IDs. |
| __microsoft_graph_permissions_ids_readonly__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _boolean_ | Flag indicating if Microsoft Graph permission IDs are read-only. |
| __products__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Products. |
| __resource_name_prefix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource naming prefix. |
| __resource_name_suffix__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Resource naming suffix. |
| __status__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Registration status. |
| __subscription_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Azure subscription IDs. |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | Additional tags. |
| __template_version__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Deployment template version. |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure tenant ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

additional_features = [
    {
        "feature": "string",
        "product": "string",
        "subscription_ids": ["string"]
    }
]
event_hub_settings = [
    {
        "cid": "string",
        "consumer_group": "string",
        "event_hub_id": "string",
        "purpose": "string",
        "tenant_id": "string"
    }
]
products = [
    {
        "features": ["string"],
        "product": "string"
    }
]
tags = {
    "key": "value"
}

response = falcon.update_registration(account_type="string",
                                      additional_features=additional_features,
                                      additional_properties={},
                                      api_client_key_id="string",
                                      api_client_key_type="string",
                                      cs_infra_region="string",
                                      cs_infra_subscription_id="string",
                                      deployment_method="string",
                                      deployment_stack_host_id="string",
                                      deployment_stack_name="string",
                                      dspm_regions=["string1", "string2"],
                                      environment="string",
                                      event_hub_settings=event_hub_settings,
                                      management_group_ids=["string1", "string2"],
                                      microsoft_graph_permission_ids=["string1", "string2"],
                                      microsoft_graph_permissions_ids_readonly=True,
                                      products=products,
                                      resource_name_prefix="string",
                                      resource_name_suffix="string",
                                      status="string",
                                      subscription_ids=["string1", "string2"],
                                      tags=tags,
                                      template_version="string",
                                      tenant_id="string"
                                      )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

additional_features = [
    {
        "feature": "string",
        "product": "string",
        "subscription_ids": ["string"]
    }
]
event_hub_settings = [
    {
        "cid": "string",
        "consumer_group": "string",
        "event_hub_id": "string",
        "purpose": "string",
        "tenant_id": "string"
    }
]
products = [
    {
        "features": ["string"],
        "product": "string"
    }
]
tags = {
    "key": "value"
}

response = falcon.cloud_registration_azure_update_registration(account_type="string",
                                                               additional_features=additional_features,
                                                               additional_properties={},
                                                               api_client_key_id="string",
                                                               api_client_key_type="string",
                                                               cs_infra_region="string",
                                                               cs_infra_subscription_id="string",
                                                               deployment_method="string",
                                                               deployment_stack_host_id="string",
                                                               deployment_stack_name="string",
                                                               dspm_regions=["string1", "string2"],
                                                               environment="string",
                                                               event_hub_settings=event_hub_settings,
                                                               management_group_ids=["string1", "string2"],
                                                               microsoft_graph_permission_ids=["string1", "string2"],
                                                               microsoft_graph_permissions_ids_readonly=True,
                                                               products=products,
                                                               resource_name_prefix="string",
                                                               resource_name_suffix="string",
                                                               status="string",
                                                               subscription_ids=["string1", "string2"],
                                                               tags=tags,
                                                               template_version="string",
                                                               tenant_id="string"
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

body = {
    "resource": {
        "account_type": "string",
        "additional_features": [
            {
                "feature": "string",
                "product": "string",
                "subscription_ids": [
                    "string"
                ]
            }
        ],
        "additional_properties": {},
        "api_client_key_id": "string",
        "api_client_key_type": "string",
        "cs_infra_region": "string",
        "cs_infra_subscription_id": "string",
        "deployment_method": "string",
        "deployment_stack_host_id": "string",
        "deployment_stack_name": "string",
        "dspm_regions": [
            "string"
        ],
        "environment": "string",
        "event_hub_settings": [
            {
                "cid": "string",
                "consumer_group": "string",
                "event_hub_id": "string",
                "purpose": "string",
                "tenant_id": "string"
            }
        ],
        "management_group_ids": [
            "string"
        ],
        "microsoft_graph_permission_ids": [
            "string"
        ],
        "microsoft_graph_permission_ids_readonly": true,
        "products": [
            {
                "features": [
                    "string"
                ],
                "product": "string"
            }
        ],
        "resource_name_prefix": "string",
        "resource_name_suffix": "string",
        "status": "string",
        "subscription_ids": [
            "string"
        ],
        "tags": {
            "key": "value"
        },
        "template_version": "string",
        "tenant_id": "string"
    }
}

response = falcon.command("cloud_registration_azure_update_registration", body=body)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_delete_legacy_subscription
Delete existing legacy Azure subscriptions.

#### PEP8 method name
*delete_legacy_subscription*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/cloud-security-registration-azure/entities/accounts/legacy/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. |
| __retain_client__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _boolean_ | Choose to retain client. |
| __subscription_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure subscription IDs. |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | Azure tenant ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.delete_legacy_subscription(retain_client=True,
                                             subscription_id="string",
                                             tenant_id="string"
                                             )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.cloud_registration_azure_delete_legacy_subscription(retain_client=True,
                                                                      subscription_id="string",
                                                                      tenant_id="string"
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

body = {
    "resources": [
        {
            "retain_client": true,
            "subscription_id": "string",
            "tenant_id": "string"
        }
    ]
}

response = falcon.command("cloud_registration_azure_delete_legacy_subscription", body=body)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_validate_registration
Validate an Azure registration by checking service principal, role assignments and deployment stack (if the deployment method is Bicep)

#### PEP8 method name
*validate_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security-registration-azure/entities/registrations/validate/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0zySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Azure tenant ID to be validated |
| __stack_name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Azure deployment stack name to be validated |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.validate_registration(tenant_id="string",
                                        stack_name="string"
                                        )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.cloud_registration_azure_validate_registration(tenant_id="string",
                                                                 stack_name="string"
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

response = falcon.command("cloud_registration_azure_validate_registration",
                          tenant_id="string",
                          stack_name="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_delete_registration
Deletes existing Azure registrations.

#### PEP8 method name
*delete_registration*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/cloud-security-registration-azure/entities/registrations/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __tenant_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Azure tenant IDs |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.delete_registration(tenant_ids=["string1", "string2"])

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.cloud_registration_azure_delete_registration(tenant_ids=["string1", "string2"])

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("cloud_registration_azure_delete_registration", tenant_ids=["string1", "string2"])

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### download_azure_script
Download Azure deployment script (Terraform or Bicep)

#### PEP8 method name
*deployment_script*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cloud-security-registration-azure/entities/scripts/v1`|

#### Required Scope
![cloud-security-azure-registration:read](https://img.shields.io/badge/Cloud_Security_Azure_Registration-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Azure tenant ID |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.deployment_script(tenant_id="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.download_azure_script(tenant_id="string")

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("download_azure_script", tenant_id="string")

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### cloud_registration_azure_download_script
Retrieve script to create resources

#### PEP8 method name
*download_script*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cloud-security-registration-azure/entities/scripts/v1`|

#### Required Scope
![cloud-security-azure-registration:write](https://img.shields.io/badge/Cloud_Security_Azure_Registration-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format. |
| __tenant_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Azure tenant ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.download_script(tenant_id="string")

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CloudAzureRegistration

# Do not hardcode API credentials!
falcon = CloudAzureRegistration(client_id=CLIENT_ID,
                                client_secret=CLIENT_SECRET
                                )

response = falcon.cloud_registration_azure_download_script(tenant_id="string")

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
            "tenantId": "string"
        }
    ]
}

response = falcon.command("cloud_registration_azure_download_script", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)