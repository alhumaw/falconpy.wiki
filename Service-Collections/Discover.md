![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Discover service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)
[![Samples Available](https://img.shields.io/badge/-Sample_Code-red?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](https://github.com/CrowdStrike/falconpy/tree/main/samples/discover)

> This service collection has [code examples](https://github.com/CrowdStrike/falconpy/tree/main/samples/discover) posted to the repository.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[combined_applications](#combined_applications)__</td></tr><tr><td>PEP 8</td><td>[query_combined_applications](#combined_applications)</td></tr></table> | Search for applications in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns details on applications which match the filter criteria. |
| <table><tr><td colspan='2'>__[combined_hosts](#combined_hosts)__</td></tr><tr><td>PEP 8</td><td>[query_combined_hosts](#combined_hosts)</td></tr></table> | Search for assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns details on assets which match the filter criteria. |
| <table><tr><td colspan='2'>__[get_accounts](#get_accounts)__</td></tr><tr><td>PEP 8</td><td>[get_accounts](#get_accounts)</td></tr></table> | Get details on accounts by providing one or more IDs. |
| <table><tr><td colspan='2'>__[get_applications](#get_applications)__</td></tr><tr><td>PEP 8</td><td>[get_applications](#get_applications)</td></tr></table> | Get details on applications by providing one or more IDs. |
| <table><tr><td colspan='2'>__[get_hosts](#get_hosts)__</td></tr><tr><td>PEP 8</td><td>[get_hosts](#get_hosts)</td></tr></table> | Get details on assets by providing one or more IDs. |
| <table><tr><td colspan='2'>__[get_iot_hosts](#get_iot_hosts)__</td></tr><tr><td>PEP 8</td><td>[get_iot_hosts](#get_iot_hosts)</td></tr></table> | Get details on IoT assets by providing one or more IDs. |
| <table><tr><td colspan='2'>__[get_logins](#get_logins)__</td></tr><tr><td>PEP 8</td><td>[get_logins](#get_logins)</td></tr></table> | Get details on logins by providing one or more IDs. |
| <table><tr><td colspan='2'>__[query_accounts](#query_accounts)__</td></tr><tr><td>PEP 8</td><td>[query_accounts](#query_accounts)</td></tr></table> | Search for accounts in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <table><tr><td colspan='2'>__[query_applications](#query_applications)__</td></tr><tr><td>PEP 8</td><td>[query_applications](#query_applications)</td></tr></table> | Search for applications in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of application IDs which match the filter criteria. |
| <table><tr><td colspan='2'>__[query_hosts](#query_hosts)__</td></tr><tr><td>PEP 8</td><td>[query_hosts](#query_hosts)</td></tr></table> | Search for assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <table><tr><td colspan='2'>__[query_iot_hosts](#query_iot_hosts)__</td></tr><tr><td>PEP 8</td><td>[query_iot_hosts](#query_iot_hosts)</td></tr></table> | Search for IoT assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <table><tr><td colspan='2'>__[query_iot_hostsV2](#query_iot_hostsv2)__</td></tr><tr><td>PEP 8</td><td>[query_iot_hosts_v2](#query_iot_hostsv2)</td></tr></table> | Search for IoT assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <table><tr><td colspan='2'>__[query_logins](#query_logins)__</td></tr><tr><td>PEP 8</td><td>[query_logins](#query_logins)</td></tr></table> | Search for logins in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### combined_applications
Search for applications in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns details on applications which match the filter criteria.

#### PEP8 method name
*query_combined_applications*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/combined/applications/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __facet__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Select various details blocks to be returned for each application entity. Supported values: <ul><li>`browser_extension`</li><li>`host_info`</li><li>`install_usage`</li><li>`package`</li><li>`ide_extension`</li></ul> |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter applications using a [FQL query](Falcon-Query-Language). A list of available filters can be found [here](#available-filters). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of account IDs to return in this response (Max: __1000__, Default: __100__).<BR/><BR/> Use with the `after` parameter to manage pagination of results. |
| __after__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | A pagination token used with the limit parameter to manage pagination of results. On your first request, don't provide an after token. On subsequent requests, provide the after token from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort accounts by their properties. A single sort field is allowed. Common sort options include:  <ul><li>`username\|asc`</li><li>`last_failed_login_timestamp\|desc`</li></ul> |

##### Available filters
The following properties can be using for filtering and sorting.

| Name | Description |
| :-- | :-- |
| `id` | Unique ID of the application. Each application ID represents a particular instance of an application on a particular asset.<BR/><BR/>__Example__: <ul><li>`id:'a89xxxxxxxxxxxxxxxxxxxxxxxxx08e_137xxxxxxxxxxxx191'`</li></ul>|
| `cid` | The application's customer ID. In multi-CID environments:<ul><li>You can filter on both parent and child CIDs.</li><li>If you're in a parent CID and leave this filter empty, the response includes data about the parent CID and all its child CIDs.</li><li>If you're in a parent CID and use this filter, the response includes data for only the CIDs you filtered on.</li><li>If you're in a child CID, this property will only show data for that CID.</li></ul>__Examples__: <ul><li>`cid:'cxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx4'`</li><li>`cid:!'cxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx4'`</li><li>`cid:'cxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx4',cid:'dxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx5'`</li></ul> |
| `name` | Name of the application.<BR/><BR/>__Example__: `name:'Chrome'` |
| `vendor` | Name of the application vendor.<BR/><BR/>__Examples__: <ul><li>`vendor:'Microsoft Corporation'`</li><li>`vendor:'CrowdStrike'`</li></ul> |
| `version` | Application version.<BR/><BR/>__Examples__: <ul><li>`version:'4.8.4320.0'`</li><li>`version:'108.0.5359.99'`</li></ul> |
| `name_vendor` | The app name and vendor name for all application IDs with this application name, this field can be used to group results by application. .<BR/><BR/>__Examples__: <ul><li>`name_vendor:'Chrome-Google'`</li><li>`name_vendor:'Tools-VMware'`</li></ul> |
| `name_vendor_version` | The app name, vendor name, and vendor version for all application IDs with this application name, this field can be used to group results by application version.<BR/><BR/>__Examples__: <ul><li>`name_vendor_version:'Chrome-Google-108.0.5359.99'`</li><li>`name_vendor_version:'Flash Player-Adobe-32.0.0.387'`</li></ul> |
| `versioning_scheme` | Versioning scheme of the application.<BR/><BR/>__Example__: `versioning_scheme:'semver'` |
| `groups` | All application groups the application is assigned to. For more info, see Create application groups.<BR/><BR/>__Example__: `groups:'ExampleAppGroup'` |
| `category` | Category the application is in. For more info, see Understanding applications.<BR/><BR/>__Examples__: <ul><li>`category:'IT/Security Apps'`</li><li>`category:'Web Browsers'`</li><li>`category:'Back up and Recovery'`</li> |
| `architectures` | Application architecture. <BR/><BR/>__Examples__: <ul><li>`architectures:'x86'`</li><li>`architectures:!'x64'`</li></ul> |
| `installation_paths` | File paths of the application or executable file to the folder on the asset.<BR/><BR/>__Examples__: <ul><li>`installation_paths:'C:\Program Files\Internet Explorer\iexplore.exe'`</li><li>`installation_paths:'C:\Program Files (x86)\Google\Chrome\Application\chrome.exe'`</li></ul> |
| `installation_timestamp` | Date and time the application was installed, if available.<BR/><BR/>__Example__: `installation_timestamp:'2023-01-11T00:00:00.000Z'` |
| `first_seen_timestamp` | Date and time the application was first seen.<BR/><BR/>__Example__: `first_seen_timestamp:'2022-12-22T12:41:47.417Z'` |
| `last_updated_timestamp` | Date and time the installation fields of the application instance most recently changed.<BR/><BR/>__Example__: `last_updated_timestamp:'2022-12-22T12:41:47.417Z'` |
| `last_used_user_sid` | For Windows and macOS: Security identifier of the account that most recently used the application.<BR/><BR/>__Example__: `last_used_user_sid:'S-1-x-x-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxx1'` |
| `last_used_user_name` | For Windows and macOS: Username of the account that most recently used the application.<BR/><BR/>__Examples__: <ul><li>`last_used_user_name:'Administrator'`</li><li>`last_used_user_name:'xiany'`</li></ul> |
| `last_used_file_name` | For Windows and macOS: Most recent file name used for the application.<BR/><BR/>__Examples__: <ul><li>`last_used_file_name:'setup.exe'`</li><li>`last_used_file_name:'putty.exe'`</li></ul> |
| `last_used_file_hash` | For Windows and macOS: Most recent file hash used for the application.<BR/><BR/>__Example__: `last_used_file_hash:'0xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxa'` |
| `last_used_timestamp` | For Windows and macOS: Date and time the application was most recently used.<BR/><BR/>__Example__: `last_used_timestamp:'2023-01-10T23:00:00.000Z'` |
| `is_normalized` | For Windows: Whether the application name is normalized (true or false).<BR/><BR/>Applications can have different naming variations that result in different records for each variation, for example, Acrobat Reader, Adobe Acrobat Reader, and Acrobat. To avoid this duplication, the most common applications are listed under a single normalized application name, for example, Acrobat.<BR/><BR/>__Example__: `is_normalized:true` |
| `is_suspicious` | Whether the application is suspicious based on how often it's been seen in a detection on that asset (true or false).<BR/><BR/>__Examples__: `is_suspicious:true` or `is_suspicious:!false` |
| `host.id` | Unique ID of the asset the application is on.<BR/><BR/>__Example__: `host.id:'a89xxxxxxxxxxxxxxxxxxxxxxxxx08e_137xxxxxxxxxxxx191'` |
| `host.aid` | ID of the Falcon sensor installed on the asset the application is on.<BR/><BR/>__Example__: `host.aid:'14xxxxxxxxxxxxxxxxxxxxxxxxxxxx2f'` |
| `host.country` | Name of the country where the asset the application is on is located.<BR/><BR/>__Examples__: `host.country:'United States Of America'` or `host.country:!'Germany'` |
| `host.platform_name` | The platform name of the asset the application is on (Windows, Mac, Linux).<BR/><BR/>__Examples__: `host.platform_name:'Windows'` or `host.platform_name:!'Linux'`|
| `host.os_version` | OS version of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.os_version:'Windows 10'`</li><li>`host.os_version:!'Ubuntu 16.04'`</li><li>`host.os_version:*'Win*'`</li></ul> |
| `host.kernel_version` | For Linux and Mac: The major version, minor version, and patch version of the kernel for the asset the application is on.<BR/><BR/>For Windows: the build number of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.kernel_version:'7601'`</li><li>`host.kernel_version:!'7601'`</li><li>`host.kernel_version:*'*01'`</li></ul> |
| `host.product_type_desc` | The product type of the asset the application is on (Workstation, Domain Controller, Server).<BR/><BR/>__Examples__: <ul><li>`host.product_type_desc:'Workstation'`</li><li>`host.product_type_desc:!'Domain Controller'`</li><li>`host.product_type_desc:'Server'`</li></ul> |
| `host.tags` | Sensor and cloud tags of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.tags:'FalconTag/Tag1'`</li><li>`host.tags:!'FalconTag/Tag1'`</li><li>`host.tags:*'Falcon*'`</li> |
| `host.groups` | Host management groups the asset the application is on is part of.<BR/><BR/>__Examples__: <ul><li>`host.groups:'Workstations'`</li><li>`host.groups:!'QA Computers'`</li><li>`host.groups:*'Windows*'`</li></ul> |
| `host.agent_version` | Version of the Falcon sensor that's installed on the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.agent_version:'6.24.13806.0'`</li><li>`host.agent_version:!'6.24.13806.0'`</li><li>`host.agent_version:*'6.24.*'`</li></ul> |
| `host.system_manufacturer` | System manufacturer of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.system_manufacturer:'VMware, Inc.'`</li><li>`host.system_manufacturer:!'VMware, Inc.'`</li><li>`host.system_manufacturer:*'*VMware*'`</li></ul> |
| `host.ou` | Organizational unit of the asset the application is on.<BR/><BR/>__Examples__: `host.ou:'Endpoints'` or `host.ou:!'Endpoints'` |
| `host.machine_domain` | Domain name the asset the application is on is currently joined to.<BR/><BR/>__Examples__: <ul><li>`host.machine_domain:'domain.example.com'`</li><li>`host.machine_domain:!'domain.example.com'`</li><li>`host.machine_domain:*'*example.com'`</li></ul> |
| `host.site_name` | Site name of the domain the asset the asset the application is on is joined to (applies only to Windows hosts).<BR/><BR/>__Examples__: <ul><li>`host.site_name:'web-120.example.com'`</li><li>`host.site_name:!'web-120.examplee.com'`</li><li>`host.site_name:*'web-120.*'`</li></ul> |
| `host.external_ip` | External IPv4 address of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.external_ip:'192.0.2.71'`</li><li>`host.external_ip:!'192.0.2.71'`</li><li>`host.external_ip:'192.0.2.71/24'`</li></ul> |
| `host.hostname` | Hostname of the asset the application is on.<BR/><BR/>__Examples__: `host.hostname:'ABC-123-DEF-456'` or `host.hostname:!'ABC-123-DEF-456'` |
| `host.current_network_prefix` | Most recent network prefix of the asset the application is on.<BR/><BR/>__Examples__: `host.network_prefix:'192.0'` or `host.network_prefix:!'192.0'` |
| `host.internet_exposure` | Whether the asset the application is on is exposed to the internet (Yes or Unknown).<BR/><BR/>__Examples__: `host.internet_exposure:'Yes'` or `host.internet_exposure:!'Unknown'` |
| `host.current_mac_address` | Most recent MAC address of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.current_mac_address:'A1-B2-C4-D5-E5-F6'`</li><li>`host.current_mac_address:*'A1-B2-C4*'`</li></ul> |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_combined_applications(after="string",
                                              limit=integer,
                                              sort="string",
                                              filter="string",
                                              facet="string"
                                              )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.combined_applications(after="string",
                                        limit=integer,
                                        sort="string",
                                        filter="string",
                                        facet="string"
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

response = falcon.command("combined_applications",
                          after="string",
                          limit=integer,
                          sort="string",
                          filter="string",
                          facet="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### combined_hosts
Search for assets in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns details on assets which match the filter criteria.

#### PEP8 method name
*query_combined_hosts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/combined/hosts/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __facet__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Select various details blocks to be returned for each host entity. <BR/><BR/> Supported values: system_insights, third_party, risk_factors. |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter assets using a [FQL query](Falcon-Query-Language). <BR/><BR/>A complete list of available filters can be found [here](#available-fql-filters-1). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of asset IDs to return in this response (Max: __1000__, Default: __100__).<BR/><BR/> Use with the `after` parameter to manage pagination of results. |
| __after__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | A pagination token used with the limit parameter to manage pagination of results. On your first request, don't provide an after token. On subsequent requests, provide the after token from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort assets by their properties. A single sort field is allowed. Common sort options include:  <ul><li>hostname\|asc</li><li>product_type_desc\|desc</li></ul> |

##### Available FQL Filters
Available filter fields that support exact match:
| | | | |
| :-- | :-- | :-- | :-- |
| id | aid | entity_type | country | 
| city | platform_name | os_version | kernel_version | 
| product_type_desc | tags | groups | agent_version | 
| system_product_name | system_manufacturer | system_serial_number | bios_manufacturer |
| bios_version | ou | machine_domain | site_name |
| external_ip | hostname | local_ips_count | network_interfaces.local_ip |
| network_interfaces.mac_address | network_interfaces.interface_alias | network_interfaces.interface_description | network_interfaces.network_prefix |
| last_discoverer_aid | discoverer_count | discoverer_aids | discoverer_tags |
| discoverer_platform_names | discoverer_product_type_descs | confidence | internet_exposure |
| os_is_eol | data_providers | data_providers_count | mac_addresses |
| local_ip_addresses | reduced_functionality_mode | number_of_disk_drives | processor_package_count |
| physical_core_count | logical_core_count | total_disk_space | disk_sizes.disk_name |
| disk_sizes.disk_space | cpu_processor_name | total_memory | encryption_status |
| encrypted_drives | encrypted_drives_count | unencrypted_drives | unencrypted_drives_count |
| os_security.secure_boot_requested_status | os_security.device_guard_status | os_security.device_guard_status | os_security.device_guard_status |
| os_security.system_guard_status | os_security.credential_guard_status | os_security.iommu_protection_status | os_security.secure_boot_enabled_status |
| os_security.uefi_memory_protection_status | os_security.virtualization_based_security_status | os_security.kernel_dma_protection_status | total_bios_files |
| bios_hashes_data.sha256_hash | bios_hashes_data.measurement_type | bios_id | average_processor_usage |
| average_memory_usage | average_memory_usage_pct | max_processor_usage | max_memory_usage |
| max_memory_usage_pct | used_disk_space | used_disk_space_pct | available_disk_space |
| available_disk_space_pct | mount_storage_info.mount_path | mount_storage_info.used_space | mount_storage_info.available_space |
| form_factor | servicenow_id | owned_by | managed_by |
| assigned_to | department | fqdn | used_for |
| object_guid | object_sid | ad_user_account_control | account_enabled |
| creation_timestamp | email | os_service_pack | location |
| state | cpu_manufacturer | discovering_by | scan_details.scan_id |
| scan_details.schedule_id | &nbsp; | &nbsp; | &nbsp; |

Available filter fields that supports wildcard (*): id, aid, entity_type, country, city, platform_name, os_version, kernel_version, product_type_desc, tags, groups, agent_version, system_product_name, system_manufacturer, system_serial_number, bios_manufacturer, bios_version, ou, machine_domain, site_name, external_ip, hostname, network_interfaces.local_ip, network_interfaces.mac_address, network_interfaces.interface_alias, network_interfaces.interface_description, network_interfaces.network_prefix, last_discoverer_aid, discoverer_aids, discoverer_tags, discoverer_platform_names, discoverer_product_type_descs, confidence, internet_exposure, os_is_eol, data_providers, mac_addresses, local_ip_addresses, reduced_functionality_mode, disk_sizes.disk_name, cpu_processor_name, encryption_status, encrypted_drives, unencrypted_drives, os_security.secure_boot_requested_status, os_security.device_guard_status, os_security.device_guard_status, os_security.device_guard_status, os_security.system_guard_status, os_security.credential_guard_status, os_security.iommu_protection_status, os_security.secure_boot_enabled_status, os_security.uefi_memory_protection_status, os_security.virtualization_based_security_status, os_security.kernel_dma_protection_status, bios_hashes_data.sha256_hash, bios_hashes_data.measurement_type, bios_id, mount_storage_info.mount_path, form_factor, servicenow_id, owned_by, managed_by, assigned_to, department, fqdn, used_for, object_guid, object_sid, account_enabled, email, os_service_pack, location, state, cpu_manufacturer, discovering_by

Available filter fields that supports range comparisons (>, <, >=, <=): first_seen_timestamp, last_seen_timestamp, local_ips_count, discoverer_count, confidence, number_of_disk_drives, processor_package_count, physical_core_count, data_providers_count, logical_core_count, total_disk_space, disk_sizes.disk_space, total_memory, encrypted_drives_count, unencrypted_drives_count, total_bios_files, average_processor_usage, average_memory_usage, average_memory_usage_pct, max_processor_usage, max_memory_usage, max_memory_usage_pct, used_disk_space, used_disk_space_pct, available_disk_space, available_disk_space_pct, mount_storage_info.used_space, mount_storage_info.available_space, ad_user_account_control, creation_timestamp, scan_details.scan_date, vulnerability_assessment_date

All filter fields and operations supports negation (!).

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_combined_hosts(after="string",
                                       limit=integer,
                                       sort="string",
                                       filter="string",
                                       facet="string"
                                       )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.combined_hosts(after="string",
                                 limit=integer,
                                 sort="string",
                                 filter="string",
                                 facet="string"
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

response = falcon.command("combined_hosts",
                          after="string",
                          limit=integer,
                          sort="string",
                          filter="string",
                          facet="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### get_accounts
Get details on assets by providing one or more IDs.

#### PEP8 method name
*get_accounts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/entities/accounts/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more account IDs. (Max: __100__)<BR/><BR/>Find account IDs with [`query_accounts`](#query_accounts). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_accounts(ids=id_list)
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

response = falcon.command("get_accounts", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### get_applications
Get details on applications by providing one or more IDs.

#### PEP8 method name
*get_applications*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/entities/applications/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more account IDs. (Max: __100__)<BR/><BR/>Find account IDs with [`query_accounts`](#query_accounts). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_applications(ids=id_list)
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

response = falcon.command("get_applications", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### get_hosts
Get details on assets by providing one or more IDs.

#### PEP8 method name
*get_hosts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/entities/hosts/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more asset IDs. (Max: __100__)<BR/><BR/>Find asset IDs with [`query_hosts`](#query_hosts). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_hosts(ids=id_list)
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

response = falcon.command("get_hosts", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### get_iot_hosts
Get details on assets by providing one or more IDs.

#### PEP8 method name
*get_iot_hosts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/entities/iot-hosts/v1` |

#### Required Scope 
![discover-iot:read](https://img.shields.io/badge/Discover_IoT-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more IoT asset IDs. (Max: __100__)<BR/><BR/>Find asset IDs with [`query_iot_hosts`](#query_iot_hosts). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_iot_hosts(ids=id_list)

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

response = falcon.command("get_iot_hosts", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### get_logins
Get details on assets by providing one or more IDs.

#### PEP8 method name
*get_logins*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/entities/logins/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more login IDs. (Max: __100__)<BR/><BR/>Find login IDs with [`query_logins`](#query_logins). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_logins(ids=id_list)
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

response = falcon.command("get_logins", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### query_accounts
Search for accounts in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria.

#### PEP8 method name
*query_accounts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/queries/accounts/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter accounts using a [FQL query](Falcon-Query-Language). <BR/><BR/>A complete list of available filters can be found [here](#available-fql-filters). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of account IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort accounts by their properties. A single sort field is allowed. Common sort options include:  <ul><li>`username\|asc`</li><li>`last_failed_login_timestamp\|desc`</li></ul> |

##### Available FQL Filters
Common filters include:
- `account_type:'Local'`
- `admin_privileges:'Yes'`
- `first_seen_timestamp:<'now-7d'`
- `last_successful_login_type:'Terminal server'`

The following table lists acceptable values for the filter keyword described above.

| | |
| :---- | :---- |
| id | last_successful_login_timestamp |
| cid | last_successful_login_hostname |
| user_sid | last_successful_login_remote_ip |
| login_domain | last_successful_login_host_country |
| account_name | last_successful_login_host_city |
| username | last_failed_login_type |
| account_type | last_failed_login_timestamp |
| admin_privileges | last_failed_login_hostname |
| first_seen_timestamp | password_last_set_timestamp |
| last_successful_login_type | &nbsp; |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_accounts(offset=integer,
                              limit=integer,
                              sort="string",
                              filter="string"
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

response = falcon.command("query_accounts",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### query_applications
Search for applications in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of application IDs which match the filter criteria.

#### PEP8 method name
*query_applications*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/queries/applications/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter applications using a [FQL query](Falcon-Query-Language). A list of available filters can be found [here](#available-filters). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of account IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort accounts by their properties. A single sort field is allowed. Common sort options include:  <ul><li>`username\|asc`</li><li>`last_failed_login_timestamp\|desc`</li></ul> |

##### Available filters
The following properties can be using for filtering and sorting.

| Name | Description |
| :-- | :-- |
| `id` | Unique ID of the application. Each application ID represents a particular instance of an application on a particular asset.<BR/><BR/>__Example__: <ul><li>`id:'a89xxxxxxxxxxxxxxxxxxxxxxxxx08e_137xxxxxxxxxxxx191'`</li></ul>|
| `cid` | The application's customer ID. In multi-CID environments:<ul><li>You can filter on both parent and child CIDs.</li><li>If you're in a parent CID and leave this filter empty, the response includes data about the parent CID and all its child CIDs.</li><li>If you're in a parent CID and use this filter, the response includes data for only the CIDs you filtered on.</li><li>If you're in a child CID, this property will only show data for that CID.</li></ul>__Examples__: <ul><li>`cid:'cxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx4'`</li><li>`cid:!'cxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx4'`</li><li>`cid:'cxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx4',cid:'dxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx5'`</li></ul> |
| `name` | Name of the application.<BR/><BR/>__Example__: `name:'Chrome'` |
| `vendor` | Name of the application vendor.<BR/><BR/>__Examples__: <ul><li>`vendor:'Microsoft Corporation'`</li><li>`vendor:'CrowdStrike'`</li></ul> |
| `version` | Application version.<BR/><BR/>__Examples__: <ul><li>`version:'4.8.4320.0'`</li><li>`version:'108.0.5359.99'`</li></ul> |
| `name_vendor` | The app name and vendor name for all application IDs with this application name, this field can be used to group results by application. .<BR/><BR/>__Examples__: <ul><li>`name_vendor:'Chrome-Google'`</li><li>`name_vendor:'Tools-VMware'`</li></ul> |
| `name_vendor_version` | The app name, vendor name, and vendor version for all application IDs with this application name, this field can be used to group results by application version.<BR/><BR/>__Examples__: <ul><li>`name_vendor_version:'Chrome-Google-108.0.5359.99'`</li><li>`name_vendor_version:'Flash Player-Adobe-32.0.0.387'`</li></ul> |
| `versioning_scheme` | Versioning scheme of the application.<BR/><BR/>__Example__: `versioning_scheme:'semver'` |
| `groups` | All application groups the application is assigned to. For more info, see Create application groups.<BR/><BR/>__Example__: `groups:'ExampleAppGroup'` |
| `category` | Category the application is in. For more info, see Understanding applications.<BR/><BR/>__Examples__: <ul><li>`category:'IT/Security Apps'`</li><li>`category:'Web Browsers'`</li><li>`category:'Back up and Recovery'`</li> |
| `architectures` | Application architecture. <BR/><BR/>__Examples__: <ul><li>`architectures:'x86'`</li><li>`architectures:!'x64'`</li></ul> |
| `installation_paths` | File paths of the application or executable file to the folder on the asset.<BR/><BR/>__Examples__: <ul><li>`installation_paths:'C:\Program Files\Internet Explorer\iexplore.exe'`</li><li>`installation_paths:'C:\Program Files (x86)\Google\Chrome\Application\chrome.exe'`</li></ul> |
| `installation_timestamp` | Date and time the application was installed, if available.<BR/><BR/>__Example__: `installation_timestamp:'2023-01-11T00:00:00.000Z'` |
| `first_seen_timestamp` | Date and time the application was first seen.<BR/><BR/>__Example__: `first_seen_timestamp:'2022-12-22T12:41:47.417Z'` |
| `last_updated_timestamp` | Date and time the installation fields of the application instance most recently changed.<BR/><BR/>__Example__: `last_updated_timestamp:'2022-12-22T12:41:47.417Z'` |
| `last_used_user_sid` | For Windows and macOS: Security identifier of the account that most recently used the application.<BR/><BR/>__Example__: `last_used_user_sid:'S-1-x-x-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxx1'` |
| `last_used_user_name` | For Windows and macOS: Username of the account that most recently used the application.<BR/><BR/>__Examples__: <ul><li>`last_used_user_name:'Administrator'`</li><li>`last_used_user_name:'xiany'`</li></ul> |
| `last_used_file_name` | For Windows and macOS: Most recent file name used for the application.<BR/><BR/>__Examples__: <ul><li>`last_used_file_name:'setup.exe'`</li><li>`last_used_file_name:'putty.exe'`</li></ul> |
| `last_used_file_hash` | For Windows and macOS: Most recent file hash used for the application.<BR/><BR/>__Example__: `last_used_file_hash:'0xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxa'` |
| `last_used_timestamp` | For Windows and macOS: Date and time the application was most recently used.<BR/><BR/>__Example__: `last_used_timestamp:'2023-01-10T23:00:00.000Z'` |
| `is_normalized` | For Windows: Whether the application name is normalized (true or false).<BR/><BR/>Applications can have different naming variations that result in different records for each variation, for example, Acrobat Reader, Adobe Acrobat Reader, and Acrobat. To avoid this duplication, the most common applications are listed under a single normalized application name, for example, Acrobat.<BR/><BR/>__Example__: `is_normalized:true` |
| `is_suspicious` | Whether the application is suspicious based on how often it's been seen in a detection on that asset (true or false).<BR/><BR/>__Examples__: `is_suspicious:true` or `is_suspicious:!false` |
| `host.id` | Unique ID of the asset the application is on.<BR/><BR/>__Example__: `host.id:'a89xxxxxxxxxxxxxxxxxxxxxxxxx08e_137xxxxxxxxxxxx191'` |
| `host.aid` | ID of the Falcon sensor installed on the asset the application is on.<BR/><BR/>__Example__: `host.aid:'14xxxxxxxxxxxxxxxxxxxxxxxxxxxx2f'` |
| `host.country` | Name of the country where the asset the application is on is located.<BR/><BR/>__Examples__: `host.country:'United States Of America'` or `host.country:!'Germany'` |
| `host.platform_name` | The platform name of the asset the application is on (Windows, Mac, Linux).<BR/><BR/>__Examples__: `host.platform_name:'Windows'` or `host.platform_name:!'Linux'`|
| `host.os_version` | OS version of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.os_version:'Windows 10'`</li><li>`host.os_version:!'Ubuntu 16.04'`</li><li>`host.os_version:*'Win*'`</li></ul> |
| `host.kernel_version` | For Linux and Mac: The major version, minor version, and patch version of the kernel for the asset the application is on.<BR/><BR/>For Windows: the build number of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.kernel_version:'7601'`</li><li>`host.kernel_version:!'7601'`</li><li>`host.kernel_version:*'*01'`</li></ul> |
| `host.product_type_desc` | The product type of the asset the application is on (Workstation, Domain Controller, Server).<BR/><BR/>__Examples__: <ul><li>`host.product_type_desc:'Workstation'`</li><li>`host.product_type_desc:!'Domain Controller'`</li><li>`host.product_type_desc:'Server'`</li></ul> |
| `host.tags` | Sensor and cloud tags of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.tags:'FalconTag/Tag1'`</li><li>`host.tags:!'FalconTag/Tag1'`</li><li>`host.tags:*'Falcon*'`</li> |
| `host.groups` | Host management groups the asset the application is on is part of.<BR/><BR/>__Examples__: <ul><li>`host.groups:'Workstations'`</li><li>`host.groups:!'QA Computers'`</li><li>`host.groups:*'Windows*'`</li></ul> |
| `host.agent_version` | Version of the Falcon sensor that's installed on the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.agent_version:'6.24.13806.0'`</li><li>`host.agent_version:!'6.24.13806.0'`</li><li>`host.agent_version:*'6.24.*'`</li></ul> |
| `host.system_manufacturer` | System manufacturer of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.system_manufacturer:'VMware, Inc.'`</li><li>`host.system_manufacturer:!'VMware, Inc.'`</li><li>`host.system_manufacturer:*'*VMware*'`</li></ul> |
| `host.ou` | Organizational unit of the asset the application is on.<BR/><BR/>__Examples__: `host.ou:'Endpoints'` or `host.ou:!'Endpoints'` |
| `host.machine_domain` | Domain name the asset the application is on is currently joined to.<BR/><BR/>__Examples__: <ul><li>`host.machine_domain:'domain.example.com'`</li><li>`host.machine_domain:!'domain.example.com'`</li><li>`host.machine_domain:*'*example.com'`</li></ul> |
| `host.site_name` | Site name of the domain the asset the asset the application is on is joined to (applies only to Windows hosts).<BR/><BR/>__Examples__: <ul><li>`host.site_name:'web-120.example.com'`</li><li>`host.site_name:!'web-120.examplee.com'`</li><li>`host.site_name:*'web-120.*'`</li></ul> |
| `host.external_ip` | External IPv4 address of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.external_ip:'192.0.2.71'`</li><li>`host.external_ip:!'192.0.2.71'`</li><li>`host.external_ip:'192.0.2.71/24'`</li></ul> |
| `host.hostname` | Hostname of the asset the application is on.<BR/><BR/>__Examples__: `host.hostname:'ABC-123-DEF-456'` or `host.hostname:!'ABC-123-DEF-456'` |
| `host.current_network_prefix` | Most recent network prefix of the asset the application is on.<BR/><BR/>__Examples__: `host.network_prefix:'192.0'` or `host.network_prefix:!'192.0'` |
| `host.internet_exposure` | Whether the asset the application is on is exposed to the internet (Yes or Unknown).<BR/><BR/>__Examples__: `host.internet_exposure:'Yes'` or `host.internet_exposure:!'Unknown'` |
| `host.current_mac_address` | Most recent MAC address of the asset the application is on.<BR/><BR/>__Examples__: <ul><li>`host.current_mac_address:'A1-B2-C4-D5-E5-F6'`</li><li>`host.current_mac_address:*'A1-B2-C4*'`</li></ul> |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_applications(offset=integer,
                                     limit=integer,
                                     sort="string",
                                     filter="string"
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

response = falcon.command("query_applications",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### query_hosts
Search for assets in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria.

#### PEP8 method name
*query_hosts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/queries/hosts/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter assets using a [FQL query](Falcon-Query-Language). <BR/><BR/>A complete list of available filters can be found [here](#available-fql-filters-1). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of asset IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort assets by their properties. A single sort field is allowed. Common sort options include:  <ul><li>hostname\|asc</li><li>product_type_desc\|desc</li></ul> |

##### Available FQL Filters
The following table lists acceptable values for the filter keyword described above.

| | |
| :---- | :---- |
| agent_version | kernel_version |
| aid | last_discoverer_aid |
| bios_manufacturer | last_seen_timestamp |
| bios_version | local_ips_count |
| cid | machine_domain |
| city | network_interfaces |
| confidence | network_interfaces.interface_alias |
| country | network_interfaces.interface_description |
| current_local_ip | network_interfaces.local_ip |
| discoverer_aids | network_interfaces.mac_address |
| discoverer_count | network_interfaces.network_prefix |
| discoverer_platform_names | os_version |
| discoverer_product_type_descs | ou |
| discoverer_tags | platform_name |
| entity_type | product_type |
| external_ip | product_type_desc |
| first_discoverer_aid | site_name |
| first_discoverer_ip | system_manufacturer |
| first_seen_timestamp | system_product_name |
| groups | system_serial_number |
| hostname | tags |
| id | scan_details.scan_id |
| scan_details.schedule_id | &nbsp; |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_hosts(offset=integer,
                              limit=integer,
                              sort="string",
                              filter="string"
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

response = falcon.command("query_hosts",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### query_iot_hosts
Search for IoT assets in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria.

#### PEP8 method name
*query_iot_hosts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/queries/iot-hosts/v1` |

#### Required Scope 
![discover-iot:read](https://img.shields.io/badge/Discover_IoT-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter assets using a [FQL query](Falcon-Query-Language). <BR/><BR/>A complete list of available filters can be found [here](#available-fql-filters-2). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of IoT asset IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort IoT assets by their properties. A single sort field is allowed. Common sort options include:  <ul><li>hostname\|asc</li><li>product_type_desc\|desc</li></ul> |

##### Available FQL Filters
The following table lists acceptable values for the filter keyword described above.

| | |
| :---- | :---- |
| agent_version | local_ips_count |
| aid | mac_addresses |
| bios_manufacturer | machine_domain |
| bios_version | network_id |
| business_criticality | network_interfaces |
| cid | network_interfaces.interface_alias |
| city | network_interfaces.interface_description |
| claroty_id | network_interfaces.local_ip |
| confidence | network_interfaces.mac_address |
| country | network_interfaces.network_prefix |
| current_local_ip | number_of_disk_drives |
| data_providers | os_is_eol |
| data_providers_count | os_version |
| device_class | ou |
| device_family | physical_core_count |
| device_type | platform_name |
| discoverer_count | processor_package_count |
| discoverer_product_type_descs | product_type_desc |
| discoverer_tags | protocols |
| entity_type | purdue_level |
| external_ip | reduced_functionality_mode |
| first_seen_timestamp | site_name |
| groups | subnet |
| hostname | system_manufacturer |
| ics_id | system_product_name |
| id | system_serial_number |
| internet_exposure | tags |
| kernel_version | virtual_zone |
| last_seen_timestamp | vlan |
| local_ip_addresses | &nbsp; |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_iot_hosts(offset=integer,
                                  limit=integer,
                                  sort="string",
                                  filter="string"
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

response = falcon.command("query_iot_hosts",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### query_logins
Search for accounts in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria.

#### PEP8 method name
*query_logins*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/queries/logins/v1` |

#### Required Scope 
![discover:read](https://img.shields.io/badge/Discover-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter logins using a [FQL query](Falcon-Query-Language). <BR/><BR/>A complete list of available filters can be found [here](#available-fql-filters-2). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of login IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort logins by their properties. A single sort field is allowed. Common sort options include:  <ul><li>`account_name\|asc`</li><li>`login_timestamp\|desc`</li></ul> |

##### Available FQL Filters
Common filters include:
- `account_type:'Local'`
- `login_type:'Interactive'`
- `first_seen_timestamp:<'now-7d'`
- `admin_privileges:'No'`

The following table lists acceptable values for the filter keyword described above.

| | |
| :---- | :---- |
| id | login_timestamp |
| cid | login_domain |
| login_status | admin_privileges |
| account_id | local_ip |
| host_id | remote_ip |
| user_sid | host_country |
| aid | host_city |
| account_name | is_suspicious |
| username | failure_description |
| hostname | login_event_count |
| account_type | aggregation_time_interval |
| login_type | &nbsp; |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_logins(offset=integer,
                              limit=integer,
                              sort="string",
                              filter="string"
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

response = falcon.command("query_logins",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### query_iot_hostsV2
Search for IoT assets in your environment by providing an FQL (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria.

#### PEP8 method name
*query_iot_hosts_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/discover/queries/iot-hosts/v2` |

#### Required Scope 
![discover-iot:read](https://img.shields.io/badge/Discover_IoT-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Filter assets using a [FQL query](Falcon-Query-Language). <BR/><BR/>A complete list of available filters can be found [here](#available-fql-filters-3). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The number of IoT asset IDs to return in this response (Max: __100__, Default: __100__).<BR/><BR/> Use with the `offset` parameter to manage pagination of results. |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | An offset used with the `limit` parameter to manage pagination of results. On your first request, don’t provide an `offset`. On subsequent requests, provide the `offset` from the previous response to continue from that place in the results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | Sort IoT assets by their properties. A single sort field is allowed. Common sort options include:  <ul><li>hostname\|asc</li><li>product_type_desc\|desc</li></ul> |

##### Available FQL Filters
The following table lists acceptable values for the filter keyword described above.

| | |
| :---- | :---- |
| agent_version | local_ips_count |
| aid | mac_addresses |
| bios_manufacturer | machine_domain |
| bios_version | network_id |
| business_criticality | network_interfaces |
| cid | network_interfaces.interface_alias |
| city | network_interfaces.interface_description |
| claroty_id | network_interfaces.local_ip |
| confidence | network_interfaces.mac_address |
| country | network_interfaces.network_prefix |
| current_local_ip | number_of_disk_drives |
| data_providers | os_is_eol |
| data_providers_count | os_version |
| device_class | ou |
| device_family | physical_core_count |
| device_type | platform_name |
| discoverer_count | processor_package_count |
| discoverer_product_type_descs | product_type_desc |
| discoverer_tags | protocols |
| entity_type | purdue_level |
| external_ip | reduced_functionality_mode |
| first_seen_timestamp | site_name |
| groups | subnet |
| hostname | system_manufacturer |
| ics_id | system_product_name |
| id | system_serial_number |
| internet_exposure | tags |
| kernel_version | virtual_zone |
| last_seen_timestamp | vlan |
| local_ip_addresses | &nbsp; |

#### Usage

##### Service class example (PEP8 / Operation ID syntax)

```python
from falconpy import Discover

# Do not hardcode API credentials!
falcon = Discover(client_id=CLIENT_ID,
                  client_secret=CLIENT_SECRET
                  )

response = falcon.query_iot_hosts_v2(offset=integer,
                                     limit=integer,
                                     sort="string",
                                     filter="string"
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

response = falcon.command("query_iot_hosts_v2",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)