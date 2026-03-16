![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Hosts service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)
[![Samples Available](https://img.shields.io/badge/-Sample_Code-red?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](https://github.com/CrowdStrike/falconpy/tree/main/samples/hosts)

> This service collection has [code examples](https://github.com/CrowdStrike/falconpy/tree/main/samples/hosts) posted to the repository.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[CombinedHiddenDevicesByFilter](#combinedhiddendevicesbyfilter)__</td></tr><tr><td>PEP 8</td><td>[query_hidden_devices_combined](#combinedhiddendevicesbyfilter)</td></tr></table> | Search for hidden hosts in your environment by platform, hostname, IP, and other criteria. Returns full device records. |
| <table><tr><td colspan='2'>__[CombinedDevicesByFilter](#combineddevicesbyfilter)__</td></tr><tr><td>PEP 8</td><td>[query_devices_by_filter_combined](#combineddevicesbyfilter)</td></tr></table> | Search for hosts in your environment by platform, hostname, IP, and other criteria. Returns full device records. |
| <table><tr><td colspan='2'>__[GetDeviceDetails](#getdevicedetails)__ ![Redirect](https://img.shields.io/badge/-redirect-yellow) ![Recommended](https://img.shields.io/badge/-recommended-green)</td></tr><tr><td>PEP 8</td><td>[get_device_details](#getdevicedetails)</td></tr></table> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API. (Maximum: __5000__) |
| <table><tr><td colspan='2'>__[GetDeviceDetailsV1](#getdevicedetailsv1)__ ![Deprecated](https://img.shields.io/badge/-deprecated-red)</td></tr><tr><td>PEP 8</td><td>[get_device_details_v1](#getdevicedetailsv1)</td></tr></table> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API. (Maximum: __500__) |
| <table><tr><td colspan='2'>__[GetDeviceDetailsV2](#getdevicedetailsv2)__</td></tr><tr><td>PEP 8</td><td>[get_device_details_v2](#getdevicedetailsv2)</td></tr></table> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API. (Maximum: __100__) |
| <table><tr><td colspan='2'>__[PostDeviceDetailsV2](#postdevicedetailsv2)__</td></tr><tr><td>PEP 8</td><td>[post_device_details_v2](#postdevicedetailsv2)</td></tr></table> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API. (Maximum: __5000__)|
| <table><tr><td colspan='2'>__[PerformActionV2](#performactionv2)__</td></tr><tr><td>PEP 8</td><td>[perform_action](#performactionv2)</td></tr></table> | Take various actions on the hosts in your environment. Contain or lift containment on a host. Delete or restore a host. |
| <table><tr><td colspan='2'>__[entities_perform_action](#entities_perform_action)__</td></tr><tr><td>PEP 8</td><td>[perform_group_action](#entities_perform_action)</td></tr></table> | Performs the specified action on the provided prevention policy IDs. |
| <table><tr><td colspan='2'>__[QueryDevicesByFilter](#querydevicesbyfilter)__</td></tr><tr><td>PEP 8</td><td>[query_devices_by_filter](#querydevicesbyfilter)</td></tr></table> | Search for hosts in your environment by platform, hostname, IP, and other criteria. |
| <table><tr><td colspan='2'>__[QueryDevicesByFilterScroll](#querydevicesbyfilterscroll)__</td></tr><tr><td>PEP 8</td><td>[query_devices_by_filter_scroll](#querydevicesbyfilterscroll)</td></tr></table> | Search for hosts in your environment by platform, hostname, IP, and other criteria with continuous pagination capability (based on offset pointer which expires after 2 minutes with no maximum limit) |
| <table><tr><td colspan='2'>__[QueryDeviceLoginHistory](#querydeviceloginhistory)__</td></tr><tr><td>PEP 8</td><td>[query_device_login_history_v1](#querydeviceloginhistoryv1)</td></tr></table> | Retrieve details about recent login sessions for a set of devices. |
| <table><tr><td colspan='2'>__[QueryDeviceLoginHistoryV2](#querydeviceloginhistoryv2)__</td></tr><tr><td>PEP 8</td><td>[query_device_login_history_v2](#querydeviceloginhistoryv2)</td></tr></table> | Retrieve details about recent login sessions for a set of devices. |
| <table><tr><td colspan='2'>__[QueryGetNetworkAddressHistoryV1](#querygetnetworkaddresshistoryv1)__</td></tr><tr><td>PEP 8</td><td>[query_network_address_history](#querygetnetworkaddresshistoryv1)</td></tr></table> | Retrieve history of IP and MAC addresses of devices. |
| <table><tr><td colspan='2'>__[GetOnlineState_V1](#getonlinestate_v1)__</td></tr><tr><td>PEP 8</td><td>[get_online_state](#getonlinestate_v1)</td></tr></table> | Get the online status for one or more hosts by specifying each host’s unique ID. |
| <table><tr><td colspan='2'>__[QueryHiddenDevices](#queryhiddendevices)__</td></tr><tr><td>PEP 8</td><td>[query_hidden_devices](#queryhiddendevices)</td></tr></table> | Retrieve hidden hosts that match the provided filter criteria. |
| <table><tr><td colspan='2'>__[UpdateDeviceTags](#updatedevicetags)__</td></tr><tr><td>PEP 8</td><td>[update_device_tags](#updatedevicetags)</td></tr></table> | Append or remove one or more Falcon Grouping Tags on one or more hosts. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### CombinedHiddenDevicesByFilter
Search for hidden hosts in your environment by platform, hostname, IP, and other criteria. Returns full device records.

#### PEP8 method name
*query_hidden_devices_combined*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/combined/devices-hidden/v1`|

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. [1-10000] |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The filter expression that should be used to limit the results. This should be supplied for each consecutive call. |
| __fields__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The fields to return, comma delimited if specifying more than one field. For example: fields=hostname,device_id would return device records only containing the hostname and device_id |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The offset to page from, provided from the previous call as the "next" value, for the next result set. For the first call, do not supply an offset. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort by (e.g. status.desc or hostname.asc). Available sort options: `_all`, `agent_load_flags`, `agent_version`, `bios_manufacturer`, `bios_version`, `chassis_type`, `chassis_type_desc`, `cid`, `config_id_base`, `config_id_build`, `config_id_platform`, `connection_ip`, `connection_mac_address`, `cpu_signature`, `cpu_vendor`, `default_gateway_ip`, `deployment_type`, `detection_suppression_status`, `device_id`, `device_policies.airlock.applied`, `device_policies.airlock.policy_id`, `device_policies.airlock.policy_type`, `device_policies.application-abuse-prevention.applied`, `device_policies.application-abuse-prevention.policy_id`, `device_policies.application-abuse-prevention.policy_type`, `device_policies.automox.applied`, `device_policies.automox.policy_id`, `device_policies.automox.policy_type`, `device_policies.aws-verified-access.applied`, `device_policies.aws-verified-access.policy_id`, `device_policies.aws-verified-access.policy_type`, `device_policies.browser-extension.applied`, `device_policies.browser-extension.policy_id`, `device_policies.browser-extension.policy_type`, `device_policies.cloud-ml.applied`, `device_policies.cloud-ml.policy_id`, `device_policies.cloud-ml.policy_type`, `device_policies.consumer-subscription.applied`, `device_policies.consumer-subscription.policy_id`, `device_policies.consumer-subscription.policy_type`, `device_policies.content-update.applied`, `device_policies.content-update.policy_id`, `device_policies.content-update.policy_type`, `device_policies.data-protection.applied`, `device_policies.data-protection.policy_id`, `device_policies.data-protection.policy_type`, `device_policies.data-protection-cloud.applied`, `device_policies.data-protection-cloud.policy_id`, `device_policies.data-protection-cloud.policy_type`, `device_policies.device_control.applied`, `device_policies.device_control.policy_id`, `device_policies.device_control.policy_type`, `device_policies.exposure-management.applied`, `device_policies.exposure-management.policy_id`, `device_policies.exposure-management.policy_type`, `device_policies.fem-browser-extension-control.applied`, `device_policies.fem-browser-extension-control.policy_id`, `device_policies.fem-browser-extension-control.policy_type`, `device_policies.fim.applied`, `device_policies.fim.policy_id`, `device_policies.fim.policy_type`, `device_policies.firewall.applied`, `device_policies.firewall.policy_id`, `device_policies.firewall.policy_type`, `device_policies.firewall.rule_set_id`, `device_policies.host-retention.applied`, `device_policies.host-retention.policy_id`, `device_policies.host-retention.policy_type`, `device_policies.identity-endpoint.applied`, `device_policies.identity-endpoint.policy_id`, `device_policies.identity-endpoint.policy_type`, `device_policies.identity-protection.applied`, `device_policies.identity-protection.policy_id`, `device_policies.identity-protection.policy_type`, `device_policies.it-automation.applied`, `device_policies.it-automation.policy_id`, `device_policies.it-automation.policy_type`, `device_policies.jumpcloud.applied`, `device_policies.jumpcloud.policy_id`, `device_policies.jumpcloud.policy_type`, `device_policies.kubernetes-admission-control.applied`, `device_policies.kubernetes-admission-control.policy_id`, `device_policies.kubernetes-admission-control.policy_type`, `device_policies.logscale-collector.applied`, `device_policies.logscale-collector.policy_id`, `device_policies.logscale-collector.policy_type`, `device_policies.mobile.applied`, `device_policies.mobile.policy_id`, `device_policies.mobile.policy_type`, `device_policies.netskope.applied`, `device_policies.netskope.policy_id`, `device_policies.netskope.policy_type`, `device_policies.network-scan-content.applied`, `device_policies.network-scan-content.policy_id`, `device_policies.network-scan-content.policy_type`, `device_policies.prevention.applied`, `device_policies.prevention.policy_id`, `device_policies.prevention.policy_type`, `device_policies.remote_response.applied`, `device_policies.remote_response.policy_id`, `device_policies.remote_response.policy_type`, `device_policies.sca.applied`, `device_policies.sca.policy_id`, `device_policies.sca.policy_type`, `device_policies.sensor_update.applied`, `device_policies.sensor_update.policy_id`, `device_policies.sensor_update.policy_type`, `device_policies.sensor_update.uninstall_protection`, `device_policies.system-tray.applied`, `device_policies.system-tray.policy_id`, `device_policies.system-tray.policy_type`, `device_policies.vulnerability-management.applied`, `device_policies.vulnerability-management.policy_id`, `device_policies.vulnerability-management.policy_type`, `device_policies.ztl.applied`, `device_policies.ztl.policy_id`, `device_policies.ztl.policy_type`, `email`, `external_ip`, `filesystem_containment_status`, `first_login_timestamp`, `first_login_user`, `first_seen`, `group_hash`, `groups`, `host_utc_offset`, `hostname`, `instance_id`, `internet_exposure`, `k8s_cluster_git_version`, `k8s_cluster_id`, `k8s_cluster_version`, `kernel_version`, `last_login_timestamp`, `last_login_uid`, `last_login_user`, `last_login_user_sid`, `last_reboot`, `last_seen`, `license_activation_state`, `linux_sensor_mode`, `local_ip`, `local_ip.raw`, `mac_address`, `machine_domain`, `major_version`, `managed_apps.airlock.version`, `managed_apps.automox.version`, `managed_apps.aws-verified-access.version`, `managed_apps.identity-protection.version`, `managed_apps.jumpcloud.version`, `managed_apps.netskope.version`, `migration_completed_time`, `minor_version`, `modified_timestamp`, `os_build`, `os_product_name`, `os_version`, `ou`, `platform_id`, `platform_name`, `pod_annotations`, `pod_host_ip4`, `pod_host_ip6`, `pod_hostname`, `pod_id`, `pod_ip4`, `pod_ip6`, `pod_labels`, `pod_name`, `pod_namespace`, `pod_service_account_name`, `pointer_size`, `policies.applied`, `policies.policy_id`, `policies.policy_type`, `policy_id`, `product_type`, `product_type_desc`, `reduced_functionality_mode`, `release_group`, `rtr_state`, `safe_mode`, `serial_number`, `service_provider`, `service_provider_account_id`, `site_name`, `status`, `system_manufacturer`, `system_product_name`, `tags`, `zone_group`. If not specified, the default sort will be device_id.asc. This should be supplied for each consecutive call. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.query_hidden_devices_combined(offset="string",
                                                limit=integer,
                                                sort="string",
                                                filter="string",
                                                fields="string"
                                                )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.CombinedHiddenDevicesByFilter(offset="string",
                                                limit=integer,
                                                sort="string",
                                                filter="string",
                                                fields="string"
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

response = falcon.command("CombinedHiddenDevicesByFilter",
                          offset="string",
                          limit=integer,
                          sort="string",
                          filter="string",
                          fields="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### CombinedDevicesByFilter
Search for hosts in your environment by platform, hostname, IP, and other criteria. Returns full device records.

#### PEP8 method name
*query_devices_by_filter_combined*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/combined/devices/v1`|

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The filter expression that should be used to limit the results. This should be supplied for each consecutive call. |
| __fields__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The fields to return, comma delimited if specifying more than one field. For example: fields=hostname,device_id would return device records only containing the hostname and device_id |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. [1-10000] |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The offset to page from, provided from the previous call as the "next" value, for the next result set. For the first call, do not supply an offset. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort by (e.g. status.desc or hostname.asc). Available sort options: `_all`, `agent_load_flags`, `agent_version`, `bios_manufacturer`, `bios_version`, `chassis_type`, `chassis_type_desc`, `cid`, `config_id_base`, `config_id_build`, `config_id_platform`, `connection_ip`, `connection_mac_address`, `cpu_signature`, `cpu_vendor`, `default_gateway_ip`, `deployment_type`, `detection_suppression_status`, `device_id`, `device_policies.airlock.applied`, `device_policies.airlock.policy_id`, `device_policies.airlock.policy_type`, `device_policies.application-abuse-prevention.applied`, `device_policies.application-abuse-prevention.policy_id`, `device_policies.application-abuse-prevention.policy_type`, `device_policies.automox.applied`, `device_policies.automox.policy_id`, `device_policies.automox.policy_type`, `device_policies.aws-verified-access.applied`, `device_policies.aws-verified-access.policy_id`, `device_policies.aws-verified-access.policy_type`, `device_policies.browser-extension.applied`, `device_policies.browser-extension.policy_id`, `device_policies.browser-extension.policy_type`, `device_policies.cloud-ml.applied`, `device_policies.cloud-ml.policy_id`, `device_policies.cloud-ml.policy_type`, `device_policies.consumer-subscription.applied`, `device_policies.consumer-subscription.policy_id`, `device_policies.consumer-subscription.policy_type`, `device_policies.content-update.applied`, `device_policies.content-update.policy_id`, `device_policies.content-update.policy_type`, `device_policies.data-protection.applied`, `device_policies.data-protection.policy_id`, `device_policies.data-protection.policy_type`, `device_policies.data-protection-cloud.applied`, `device_policies.data-protection-cloud.policy_id`, `device_policies.data-protection-cloud.policy_type`, `device_policies.device_control.applied`, `device_policies.device_control.policy_id`, `device_policies.device_control.policy_type`, `device_policies.exposure-management.applied`, `device_policies.exposure-management.policy_id`, `device_policies.exposure-management.policy_type`, `device_policies.fem-browser-extension-control.applied`, `device_policies.fem-browser-extension-control.policy_id`, `device_policies.fem-browser-extension-control.policy_type`, `device_policies.fim.applied`, `device_policies.fim.policy_id`, `device_policies.fim.policy_type`, `device_policies.firewall.applied`, `device_policies.firewall.policy_id`, `device_policies.firewall.policy_type`, `device_policies.firewall.rule_set_id`, `device_policies.host-retention.applied`, `device_policies.host-retention.policy_id`, `device_policies.host-retention.policy_type`, `device_policies.identity-endpoint.applied`, `device_policies.identity-endpoint.policy_id`, `device_policies.identity-endpoint.policy_type`, `device_policies.identity-protection.applied`, `device_policies.identity-protection.policy_id`, `device_policies.identity-protection.policy_type`, `device_policies.it-automation.applied`, `device_policies.it-automation.policy_id`, `device_policies.it-automation.policy_type`, `device_policies.jumpcloud.applied`, `device_policies.jumpcloud.policy_id`, `device_policies.jumpcloud.policy_type`, `device_policies.kubernetes-admission-control.applied`, `device_policies.kubernetes-admission-control.policy_id`, `device_policies.kubernetes-admission-control.policy_type`, `device_policies.logscale-collector.applied`, `device_policies.logscale-collector.policy_id`, `device_policies.logscale-collector.policy_type`, `device_policies.mobile.applied`, `device_policies.mobile.policy_id`, `device_policies.mobile.policy_type`, `device_policies.netskope.applied`, `device_policies.netskope.policy_id`, `device_policies.netskope.policy_type`, `device_policies.network-scan-content.applied`, `device_policies.network-scan-content.policy_id`, `device_policies.network-scan-content.policy_type`, `device_policies.prevention.applied`, `device_policies.prevention.policy_id`, `device_policies.prevention.policy_type`, `device_policies.remote_response.applied`, `device_policies.remote_response.policy_id`, `device_policies.remote_response.policy_type`, `device_policies.sca.applied`, `device_policies.sca.policy_id`, `device_policies.sca.policy_type`, `device_policies.sensor_update.applied`, `device_policies.sensor_update.policy_id`, `device_policies.sensor_update.policy_type`, `device_policies.sensor_update.uninstall_protection`, `device_policies.system-tray.applied`, `device_policies.system-tray.policy_id`, `device_policies.system-tray.policy_type`, `device_policies.vulnerability-management.applied`, `device_policies.vulnerability-management.policy_id`, `device_policies.vulnerability-management.policy_type`, `device_policies.ztl.applied`, `device_policies.ztl.policy_id`, `device_policies.ztl.policy_type`, `email`, `external_ip`, `filesystem_containment_status`, `first_login_timestamp`, `first_login_user`, `first_seen`, `group_hash`, `groups`, `host_utc_offset`, `hostname`, `instance_id`, `internet_exposure`, `k8s_cluster_git_version`, `k8s_cluster_id`, `k8s_cluster_version`, `kernel_version`, `last_login_timestamp`, `last_login_uid`, `last_login_user`, `last_login_user_sid`, `last_reboot`, `last_seen`, `license_activation_state`, `linux_sensor_mode`, `local_ip`, `local_ip.raw`, `mac_address`, `machine_domain`, `major_version`, `managed_apps.airlock.version`, `managed_apps.automox.version`, `managed_apps.aws-verified-access.version`, `managed_apps.identity-protection.version`, `managed_apps.jumpcloud.version`, `managed_apps.netskope.version`, `migration_completed_time`, `minor_version`, `modified_timestamp`, `os_build`, `os_product_name`, `os_version`, `ou`, `platform_id`, `platform_name`, `pod_annotations`, `pod_host_ip4`, `pod_host_ip6`, `pod_hostname`, `pod_id`, `pod_ip4`, `pod_ip6`, `pod_labels`, `pod_name`, `pod_namespace`, `pod_service_account_name`, `pointer_size`, `policies.applied`, `policies.policy_id`, `policies.policy_type`, `policy_id`, `product_type`, `product_type_desc`, `reduced_functionality_mode`, `release_group`, `rtr_state`, `safe_mode`, `serial_number`, `service_provider`, `service_provider_account_id`, `site_name`, `status`, `system_manufacturer`, `system_product_name`, `tags`, `zone_group`. If not specified, the default sort will be device_id.asc. This should be supplied for each consecutive call. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.query_devices_by_filter_combined(offset="string",
                                                   limit=integer,
                                                   sort="string",
                                                   filter="string",
                                                   fields="string"
                                                   )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.CombinedDevicesByFilter(offset="string",
                                          limit=integer,
                                          sort="string",
                                          filter="string",
                                          fields="string"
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

response = falcon.command("CombinedDevicesByFilter",
                          offset="string",
                          limit=integer,
                          sort="string",
                          filter="string",
                          fields="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetDeviceDetails
Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API.

> Starting in [v1.2.0](https://github.com/CrowdStrike/falconpy/releases/tag/v1.2.0) all methods for this operation redirect to the new [PostDeviceDetailsV2](#postdevicedetailsv2) operation. In prior versions, this operation ID represented a `GET` operation, whereas now it is a `POST` operation. For backwards-compatibility purposes, IDs provided to this operation as part of a query string payload (`parameters`) will be converted to the body payload. This migration of IDs will not override a provided `body` payload, or `ids` array.

#### PEP8 method name
*get_device_details* (or *post_device_details_v2*)

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/entities/devices/v2` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | Full body payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The host agent IDs used to get details on.<BR/>Maximum: __5000__. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query<BR/>(_will be converted to body_) | _dictionary_ | Full query string parameters payload in JSON format.<BR/><BR/>_This operation does not use a query string payload_. This keyword is maintained for backwards compatibility purposes only. When provided, this dictionary is converted to be the body payload, but it will __not__ override an existing body payload. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_device_details(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetDeviceDetails(ids=id_list)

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

response = falcon.command("GetDeviceDetails", ids=id_list)

print(response)
```


> Back to [Table of Contents](#table-of-contents)

### GetDeviceDetailsV1
Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API.

> This operation is deprecated and scheduled to be removed from the API in 2023.

#### PEP8 method name
*get_device_details_v1*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/entities/devices/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | The host agent IDs used to get details on.<BR/>Maximum: __500__ |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_device_details_v1(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetDeviceDetailsV1(ids=id_list)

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

response = falcon.command("GetDeviceDetailsV1", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetDeviceDetailsV2
Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API.

#### PEP8 method name
*get_device_details_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/entities/devices/v2` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | The host agent IDs used to get details on.<BR/>Maximum: __100__ |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_device_details_v2(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetDeviceDetailsV2(ids=id_list)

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

response = falcon.command("GetDeviceDetailsV2", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### PostDeviceDetailsV2
Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the [QueryDevicesByFilterScroll](https://www.falconpy.io/Service-Collections/Hosts.html#querydevicesbyfilterscroll) operation, the Falcon console or the Streaming API.

> Starting in [v1.2.0](https://github.com/CrowdStrike/falconpy/releases/tag/v1.2.0) this operation is redirected to from methods previously providing the [GetDeviceDetails](#getdevicedetails) operation. The PEP 8 and Operation ID methods for this operation are aliases for the new `get_device_details` method. Developers may use either operation ID and either syntax as per their preference to access this operation.

#### PEP8 method name
*post_device_details_v2* (or *get_device_details*)

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/entities/devices/v2` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | Full body payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The host agent IDs used to get details on.<BR/>Maximum: __5000__ |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.post_device_details_v2(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.PostDeviceDetailsV2(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = ['ID1', 'ID2', 'ID3']

response = falcon.command("PostDeviceDetailsV2", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### PerformActionV2
Take various actions on the hosts in your environment. Contain or lift containment on a host. Delete or restore a host.

#### PEP8 method name
*perform_action*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/entities/devices-actions/v2` |

#### Required Scope
![hosts:write](https://img.shields.io/badge/Hosts-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __action_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/> <img width="20"> | query | _string_ | Specify one of these actions:<BR/><ul><li>`contain`: This action contains the host, which stops any network communications to locations other than the CrowdStrike cloud and IPs specified in your [containment policy](https://falcon.crowdstrike.com/support/documentation/11/getting-started-guide#containmentpolicy)</li><li>`detection_suppress`: Supress detections for the host.</li><li>`detection_unsuppress`: Allow detections for the host.</li><li>`lift_containment`: This action lifts containment on the host, which returns its network communications to normal</li><li>`hide_host`: This action will delete a host. After the host is deleted, no new detections for that host will be reported via UI or APIs</li><li>`unhide_host`: This action will restore a host. Detection reporting will resume after the host is restored</li></ul> |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | The host agent ID (AID) of the host you want to impact. Get an agent ID from a detection, the Falcon console, or the Streaming API.<BR/><BR/>Provide the ID in JSON format with the key `ids` and the value in square brackets, such as:   `"ids": ["123456789"]` |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The host agent ID (AID) of the host you want to impact. If you provide IDs to the method using this keyword, you do not have to provide a __body__ payload. (Service class usage only) A maximum of __100 IDs__ may be provided to this keyword. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="200"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage
In order to use this method, either a __body__ payload or the __ids__ keyword must be provided.

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.perform_action(action_name="string", ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.PerformActionV2(action_name="string", ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

PARAMS = {
    "action_name": "string"
}

BODY = {
    "action_parameters": [
      {
          "name": "string",
          "value": "string"
      }
    ],
    "ids": [
        "string"
    ]
}

response = falcon.command("PerformActionV2", parameters=PARAMS, body=BODY)
print(response)

# Could also be accomplished using the following syntax
response = falcon.command("PerformActionV2", action_name="string", body=BODY)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_perform_action
Performs the specified action on the provided prevention policy IDs.

#### PEP8 method name
*perform_group_action*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/entities/group-actions/v1` |

#### Required Scope
![hosts:write](https://img.shields.io/badge/Hosts-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __action_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/> <img width="20"> | query | _string_ | Action to perform:<ul><li>`add_group_member`</li><li>`remove_all`</li><li>`remove_group_member`</li></ul> |
| __action_parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/> <img width="20"> | query | _dictionary_ | Dictionary containing the `name` and `value` for the action parameter. |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | Full body payload in JSON format. Not required if using the `action_parameters` or keyword. |
| __disable_hostname_check__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/> <img width="20"> | query | _boolean_ | Flag to indicate that hostnames should not be checked when using the `add_group_member` action. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | Group ID(s) to perform action against. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="200"> | query | _dictionary_ | Full query string parameters payload in JSON format. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

act_params = {
    "name": "string",
    "value": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.perform_group_action(action_name="string",
                                       action_parameters=act_params,
                                       disable_hostname_check=boolean,
                                       ids=id_list
                                       )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

act_params = {
    "name": "string",
    "value": "string"
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_perform_action(action_name="string",
                                          action_parameters=act_params,
                                          disable_hostname_check=boolean,
                                          ids=id_list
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

BODY = {
    "action_parameters": [
        {
          "name": "string",
          "value": "string"
        }
    ]
}

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.command("entities_perform_action",
                          action_name="string",
                          body=BODY,
                          disable_hostname_check=boolean,
                          ids=id_list
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### QueryDevicesByFilter
Search for hosts in your environment by platform, hostname, IP, and other criteria.

#### PEP8 method name
*query_devices_by_filter*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/queries/devices/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The offset to start retrieving records from |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. [1-5000] |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort by (e.g. status.desc or hostname.asc) |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The filter expression that should be used to limit the results.<BR/><BR/>Review the following table for a complete list of available filters. |

##### Available filters
For more detail regarding filters and their usage, please review the [Falcon Query Language](Falcon-Query-Language) documentation.

| Name | Type | Operators | Description |
| :--- | :--- | :--: | :--- |
| device_id | String | ![No](https://img.shields.io/badge/-No-red) | The ID of the device.<BR/><BR/>Ex: _`061a51ec742c44624a176f079d742052`_  | 
| agent_load_flags | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| agent_version | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| bios_manufacturer | String | ![No](https://img.shields.io/badge/-No-red) | Bios manufacture name.<BR/><BR/>Ex: _`Phoenix Technologies LTD`_ |
| bios_version | String | ![No](https://img.shields.io/badge/-No-red) | Bios version.<BR/><BR/>Ex: _`6.00`_ |
| config_id_base | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| config_id_build | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| config_id_platform | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| cpu_signature | String | ![Yes](https://img.shields.io/badge/-Yes-green) | The CPU signature of the device.<BR/><BR/>Ex: _`GenuineIntel`_ |
| deployment_type | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Linux deployment type: <ul><li>_`Standard`_</li><li>_`DaemonSet`_</li></ul> |
| external_ip | IP Address | ![Yes](https://img.shields.io/badge/-Yes-green) | External IP of the device, as seen by CrowdStrike.<BR/><BR/>Ex: _`192.0.2.100`_ |
| first_seen | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | Timestamp of device’s first connection to Falcon, in UTC date format ("YYYY-MM-DDTHH:MM:SSZ").<BR/><BR/>Ex: _`2016-07-19T11:14:15Z`_ |
| hostname | String | ![No](https://img.shields.io/badge/-No-red) | The name of the machine. Supports prefix and suffix searching with *wildcard, so you can search for terms like abc* and *abc.<BR/><BR/>Ex: _`WinPC9251`_ |
| last_login_timestamp | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | User logon event timestamp, once a week. |
| last_seen | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | Timestamp of device’s most recent connection to Falcon, in UTC date format ("YYYY-MM-DDTHH:MM:SSZ").<BR/><BR/>Ex: _`2016-07-19T11:14:15Z`_ |
| linux_sensor_mode | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Linux sensor mode: <ul><li>_`Kernel Mode`_</li><li>_`User Mode`_</li></ul> |
| local_ip | IP Address | ![No](https://img.shields.io/badge/-No-red) | The device's local IP address. As a device management parameter, this is the IP address of this device at the last time it connected to the CrowdStrike Cloud.<BR/><BR/>Ex: _`192.0.2.1`_ |
| local_ip.raw | IP Address with wildcards (*) | ![No](https://img.shields.io/badge/-No-red) | A portion of the device's local IP address, used only for searches that include wildcard characters. Using a wildcard requires specific syntax: when you specify an IP address with this parameter, prefix the IP address with an asterisk (*) and enclose the IP address in single quotes. <BR/><BR/>Search for a device with the IP address 192.0.2.100:<ul><li>_`local_ip.raw:*'192.0.2.*'`_</li><li>_`local_ip.raw:*'*.0.2.100'`_</li></ul> |
| mac_address | String | ![No](https://img.shields.io/badge/-No-red) | The MAC address of the device<BR/><BR/>Ex: _`2001:db8:ffff:ffff:ffff:ffff:ffff:ffff`_ |
| machine_domain | String | ![No](https://img.shields.io/badge/-No-red) | Active Directory domain name. |
| major_version | String | ![No](https://img.shields.io/badge/-No-red) | Major version of the Operating System |
| minor_version | String | ![No](https://img.shields.io/badge/-No-red) | Minor version of the Operating System |
| modified_timestamp | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | The last time that the machine record was updated. Can include status like containment status changes or configuration group changes. |
| os_version | String | ![No](https://img.shields.io/badge/-No-red) | Operating system version.<BR/><BR/>Ex: _`Windows 7`_ |
| ou | String | ![No](https://img.shields.io/badge/-No-red) | Active Directory organizational unit name. |
| platform_id | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| platform_name | String | ![No](https://img.shields.io/badge/-No-red) | Operating system platform.<BR/><BR/>Available options:<ul><li>_`Windows`_</li><li>_`Mac`_</li><li>_`Linux`_</li></ul> |
| product_type_desc | String | ![No](https://img.shields.io/badge/-No-red) | Name of product type. <ul><li>_`Workstation`_</li><li>_`Server`_</li><li>_`Domain Controller`_</li></ul> |
| reduced_functionality_mode | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Reduced functionality mode (RFM) status:<ul><li>_`yes`_</li><li>_`no`_</li><li>_Unknown_ (displayed as a blank string)</li><li>Unknown is used for hosts with an unavailable RFM status:<ul><li>The sensor was deployed less than 24 hours ago and has not yet provided an RFM status.</li><li>The sensor version does not support RFM.</li></ul></li></ul> |
| release_group | String | ![No](https://img.shields.io/badge/-No-red) | Name of the Falcon deployment group, if the this machine is part of a Falcon sensor deployment group. |
| serial_number | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Serial number of the device.<BR/><BR/>Ex: _`C42AFKEBM563`_ |
| site_name | String | ![No](https://img.shields.io/badge/-No-red) | Active Directory site name. |
| status | String | ![No](https://img.shields.io/badge/-No-red) | Containment Status of the machine. "Normal" denotes good operations; other values might mean reduced functionality or support.<BR/><BR/>Possible values:<ul><li>_`normal`_</li><li>_`containment_pending`_</li><li>_`contained`_</li><li>_`lift_containment_pending`_</li></ul> |
| system_manufacturer | String | ![No](https://img.shields.io/badge/-No-red) | Name of system manufacturer<BR/><BR/>Ex: _`VMware, Inc.`_ |
| system_product_name | String | ![No](https://img.shields.io/badge/-No-red) | Name of system product<BR/><BR/>Ex: _`VMware Virtual Platform`_ |
| tags | String | ![No](https://img.shields.io/badge/-No-red) | Falcon grouping tags |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.query_devices_by_filter(offset=integer,
                                          limit=integer,
                                          sort="string",
                                          filter="string"
                                          )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.QueryDevicesByFilter(offset=integer,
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

response = falcon.command("QueryDevicesByFilter",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )

print(response)
```



> Back to [Table of Contents](#table-of-contents)

### QueryDevicesByFilterScroll
Search for hosts in your environment by platform, hostname, IP, and other criteria with continuous pagination capability (based on offset pointer which expires after 2 minutes with no maximum limit)

#### PEP8 method name
*query_devices_by_filter_scroll*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/queries/devices-scroll/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | The offset to page from, for the next result set |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _integer_ | The maximum records to return. [1-10000] |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | The property to sort by (e.g. status.desc or hostname.asc) |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| query | _string_ | The filter expression that should be used to limit the results.<BR/><BR/>Review the following table for a complete list of available filters. |

##### Available filters
For more detail regarding filters and their usage, please review the [Falcon Query Language](Falcon-Query-Language) documentation.

| Name | Type | Operators | Description |
| :--- | :--- | :--: | :--- |
| device_id | String | ![No](https://img.shields.io/badge/-No-red) | The ID of the device.<BR/><BR/>Ex: _`061a51ec742c44624a176f079d742052`_  | 
| agent_load_flags | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| agent_version | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| bios_manufacturer | String | ![No](https://img.shields.io/badge/-No-red) | Bios manufacture name.<BR/><BR/>Ex: _`Phoenix Technologies LTD`_ |
| bios_version | String | ![No](https://img.shields.io/badge/-No-red) | Bios version.<BR/><BR/>Ex: _`6.00`_ |
| config_id_base | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| config_id_build | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| config_id_platform | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| cpu_signature | String | ![Yes](https://img.shields.io/badge/-Yes-green) | The CPU signature of the device.<BR/><BR/>Ex: _`GenuineIntel`_ |
| deployment_type | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Linux deployment type: <ul><li>_`Standard`_</li><li>_`DaemonSet`_</li></ul> |
| external_ip | IP Address | ![Yes](https://img.shields.io/badge/-Yes-green) | External IP of the device, as seen by CrowdStrike.<BR/><BR/>Ex: _`192.0.2.100`_ |
| first_seen | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | Timestamp of device’s first connection to Falcon, in UTC date format ("YYYY-MM-DDTHH:MM:SSZ").<BR/><BR/>Ex: _`2016-07-19T11:14:15Z`_ |
| hostname | String | ![No](https://img.shields.io/badge/-No-red) | The name of the machine. Supports prefix and suffix searching with *wildcard, so you can search for terms like abc* and *abc.<BR/><BR/>Ex: _`WinPC9251`_ |
| last_login_timestamp | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | User logon event timestamp, once a week. |
| last_seen | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | Timestamp of device’s most recent connection to Falcon, in UTC date format ("YYYY-MM-DDTHH:MM:SSZ").<BR/><BR/>Ex: _`2016-07-19T11:14:15Z`_ |
| linux_sensor_mode | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Linux sensor mode: <ul><li>_`Kernel Mode`_</li><li>_`User Mode`_</li></ul> |
| local_ip | IP Address | ![No](https://img.shields.io/badge/-No-red) | The device's local IP address. As a device management parameter, this is the IP address of this device at the last time it connected to the CrowdStrike Cloud.<BR/><BR/>Ex: _`192.0.2.1`_ |
| local_ip.raw | IP Address with wildcards (*) | ![No](https://img.shields.io/badge/-No-red) | A portion of the device's local IP address, used only for searches that include wildcard characters. Using a wildcard requires specific syntax: when you specify an IP address with this parameter, prefix the IP address with an asterisk (*) and enclose the IP address in single quotes. <BR/><BR/>Search for a device with the IP address 192.0.2.100:<ul><li>_`local_ip.raw:*'192.0.2.*'`_</li><li>_`local_ip.raw:*'*.0.2.100'`_</li></ul> |
| mac_address | String | ![No](https://img.shields.io/badge/-No-red) | The MAC address of the device<BR/><BR/>Ex: _`2001:db8:ffff:ffff:ffff:ffff:ffff:ffff`_ |
| machine_domain | String | ![No](https://img.shields.io/badge/-No-red) | Active Directory domain name. |
| major_version | String | ![No](https://img.shields.io/badge/-No-red) | Major version of the Operating System |
| minor_version | String | ![No](https://img.shields.io/badge/-No-red) | Minor version of the Operating System |
| modified_timestamp | Timestamp | ![Yes](https://img.shields.io/badge/-Yes-green) | The last time that the machine record was updated. Can include status like containment status changes or configuration group changes. |
| os_version | String | ![No](https://img.shields.io/badge/-No-red) | Operating system version.<BR/><BR/>Ex: _`Windows 7`_ |
| ou | String | ![No](https://img.shields.io/badge/-No-red) | Active Directory organizational unit name. |
| platform_id | String | ![No](https://img.shields.io/badge/-No-red) | CrowdStrike agent configuration notes |
| platform_name | String | ![No](https://img.shields.io/badge/-No-red) | Operating system platform.<BR/><BR/>Available options:<ul><li>_`Windows`_</li><li>_`Mac`_</li><li>_`Linux`_</li></ul> |
| product_type_desc | String | ![No](https://img.shields.io/badge/-No-red) | Name of product type. <ul><li>_`Workstation`_</li><li>_`Server`_</li><li>_`Domain Controller`_</li></ul> |
| reduced_functionality_mode | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Reduced functionality mode (RFM) status:<ul><li>_`yes`_</li><li>_`no`_</li><li>_Unknown_ (displayed as a blank string)</li><li>Unknown is used for hosts with an unavailable RFM status:<ul><li>The sensor was deployed less than 24 hours ago and has not yet provided an RFM status.</li><li>The sensor version does not support RFM.</li></ul></li></ul> |
| release_group | String | ![No](https://img.shields.io/badge/-No-red) | Name of the Falcon deployment group, if the this machine is part of a Falcon sensor deployment group. |
| serial_number | String | ![Yes](https://img.shields.io/badge/-Yes-green) | Serial number of the device.<BR/><BR/>Ex: _`C42AFKEBM563`_ |
| site_name | String | ![No](https://img.shields.io/badge/-No-red) | Active Directory site name. |
| status | String | ![No](https://img.shields.io/badge/-No-red) | Containment Status of the machine. "Normal" denotes good operations; other values might mean reduced functionality or support.<BR/><BR/>Possible values:<ul><li>_`normal`_</li><li>_`containment_pending`_</li><li>_`contained`_</li><li>_`lift_containment_pending`_</li></ul> |
| system_manufacturer | String | ![No](https://img.shields.io/badge/-No-red) | Name of system manufacturer<BR/><BR/>Ex: _`VMware, Inc.`_ |
| system_product_name | String | ![No](https://img.shields.io/badge/-No-red) | Name of system product<BR/><BR/>Ex: _`VMware Virtual Platform`_ |
| tags | String | ![No](https://img.shields.io/badge/-No-red) | Falcon grouping tags |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.query_devices_by_filter_scroll(offset="string",
                                                 limit=integer,
                                                 sort="string",
                                                 filter="string"
                                                 )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.QueryDevicesByFilterScroll(offset="string",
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

response = falcon.command("QueryDevicesByFilterScroll",
                          offset="string",
                          limit=integer,
                          sort="string",
                          filter="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### QueryDeviceLoginHistoryV1
Retrieve details about recent login sessions for a set of devices.

#### PEP8 method name
*query_device_login_history_v1* (or *query_device_login_history*)

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/combined/devices/login-history/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | The host agent ID (AID) of the host you want to query. Get an agent ID from a detection, the Falcon console, or the Streaming API.<BR/><BR/>Provide the ID in JSON format with the key `ids` and the value in square brackets, such as:   `"ids": ["123456789"]` |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The host agent ID (AID) of the host you want to query. If you provide IDs to the method using this keyword, you do not have to provide a __body__ payload. |


#### Usage
In order to use this method, either a __body__ payload or the __ids__ keyword must be provided.

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.query_device_login_history_v1(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.QueryDeviceLoginHistory(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = ['ID1', 'ID2', 'ID3']

response = falcon.command("QueryDeviceLoginHistory", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### QueryDeviceLoginHistoryV2
Retrieve details about recent login sessions for a set of devices.

#### PEP8 method name
*query_device_login_history_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/combined/devices/login-history/v2` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | The host agent ID (AID) of the host you want to query. Get an agent ID from a detection, the Falcon console, or the Streaming API.<BR/><BR/>Provide the ID in JSON format with the key `ids` and the value in square brackets, such as:   `"ids": ["123456789"]` |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The host agent ID (AID) of the host you want to query. If you provide IDs to the method using this keyword, you do not have to provide a __body__ payload. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum number of results to return. Integer. Default: 10, Max: 100 |
| __from__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ |The inclusive beginning of the time window to search. |
| __to__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The inclusive end of the time window to search. String. |

#### Usage
In order to use this method, either a __body__ payload or the __ids__ keyword must be provided.

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.query_device_login_history_v2(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.QueryDeviceLoginHistoryV2(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = ['ID1', 'ID2', 'ID3']

response = falcon.command("QueryDeviceLoginHistoryV2", ids=id_list)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### QueryGetNetworkAddressHistoryV1
Retrieve history of IP and MAC addresses of devices.

#### PEP8 method name
*query_network_address_history*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/devices/combined/devices/network-address-history/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | The host agent ID (AID) of the host you want to query. Get an agent ID from a detection, the Falcon console, or the Streaming API.<BR/><BR/>Provide the ID in JSON format with the key `ids` and the value in square brackets, such as:   `"ids": ["123456789"]` |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The host agent ID (AID) of the host you want to query. If you provide IDs to the method using this keyword, you do not have to provide a __body__ payload. (Service class usage only) |

#### Usage
In order to use this method, either a __body__ payload or the __ids__ keyword must be provided.

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.query_network_address_history(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.QueryGetNetworkAddressHistoryV1(ids=id_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

id_list = ['ID1', 'ID2', 'ID3']

response = falcon.command("QueryGetNetworkAddressHistoryV1", ids=id_list)

print(response)
```


> Back to [Table of Contents](#table-of-contents)

### GetOnlineState_V1
Get the online status for one or more hosts by specifying each host’s unique ID.

#### PEP8 method name
*get_online_state*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/entities/online-state/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | The host AIDs used to retrieve state details for. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_online_state(ids=id_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetOnlineState_V1(ids=id_list)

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

response = falcon.command("GetOnlineState_V1", ids=id_list)

print(response)
```


> Back to [Table of Contents](#table-of-contents)

### QueryHiddenDevices
Retrieve hidden hosts that match the provided filter criteria.

#### PEP8 method name
*query_hidden_devices*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/devices/queries/devices-hidden/v1` |

#### Required Scope
![hosts:read](https://img.shields.io/badge/Hosts-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Data type | Description |
| :---- | :---: | :----: | :---- | :-------- | :---------- |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The offset to start retrieving records from |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. [1-5000] |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort by (e.g. status.desc or hostname.asc) |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The filter expression that should be used to limit the results |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.query_hidden_devices(offset=integer,
                                       limit=integer,
                                       sort="string",
                                       filter="string"
                                       )

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

response = falcon.QueryHiddenDevices(offset=integer,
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

response = falcon.command("QueryHiddenDevices",
                          offset=integer,
                          limit=integer,
                          sort="string",
                          filter="string"
                          )

print(response)
```


> Back to [Table of Contents](#table-of-contents)

### UpdateDeviceTags
Append or remove one or more Falcon Grouping Tags on one or more hosts.

#### PEP8 method name
*update_device_tags*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/devices/entities/devices/tags/v1` |

#### Required Scope
![hosts:write](https://img.shields.io/badge/Hosts-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![No Service Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | body | _dictionary_ | Full body payload containing all parameters in JSON format. |
| __action_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | The action to perform. (`add` or `remove`).<BR/>_Service class only_ |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The AID of the host(s) to update.<BR/>_Service class only_ |
| __tags__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | The tags to adjust on the host.<BR/>_Service class only_ |

#### Usage
This operation only supports the Uber class providing __body__ payloads directly. When using the Hosts Service Class, you specify the necessary parameters for this operation as required keywords.

##### Service class example (PEP8 syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']
tag_list = 'TAG1,TAG2,TAG3'  # Can also pass a list here: ['TAG1', 'TAG2', 'TAG3']

response = falcon.update_device_tags(action_name="string", ids=id_list, tags=tag_list)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import Hosts

# Do not hardcode API credentials!
falcon = Hosts(client_id=CLIENT_ID,
               client_secret=CLIENT_SECRET
               )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']
tag_list = 'TAG1,TAG2,TAG3'  # Can also pass a list here: ['TAG1', 'TAG2', 'TAG3']

response = falcon.UpdateDeviceTags(action_name="string", ids=id_list, tags=tag_list)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

BODY = {
  "action": "string",
  "device_ids": [
    "string"
  ],
  "tags": [
    "string"
  ]
}

response = falcon.command("UpdateDeviceTags", body=BODY)

print(response)
```

> Back to [Table of Contents](#table-of-contents)
