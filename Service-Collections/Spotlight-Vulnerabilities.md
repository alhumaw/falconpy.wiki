![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Spotlight Vulnerabilities service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)
[![Samples Available](https://img.shields.io/badge/-Sample_Code-red?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](https://github.com/CrowdStrike/falconpy/tree/main/samples/spotlight)

> This service collection has [code examples](https://github.com/CrowdStrike/falconpy/tree/main/samples/spotlight) posted to the repository.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[combinedQueryVulnerabilities](#combinedqueryvulnerabilities)__</td></tr><tr><td>PEP 8</td><td>[query_vulnerabilities_combined](#combinedqueryvulnerabilities)</td></tr></table> | Search for Vulnerabilities in your environment by providing a FQL filter and paging details. Returns a set of Vulnerability entities which match the filter criteria. |
| <table><tr><td colspan='2'>__[getRemediationsV2](#getremediationsv2)__</td></tr><tr><td>PEP 8</td><td>[get_remediations_v2](#getremediationsv2)</td></tr></table> | Get details on remediation by providing one or more IDs. |
| <table><tr><td colspan='2'>__[getVulnerabilities](#getvulnerabilities)__</td></tr><tr><td>PEP 8</td><td>[get_vulnerabilities](#getvulnerabilities)</td></tr></table> | Get details on vulnerabilities by providing one or more IDs. |
| <table><tr><td colspan='2'>__[queryVulnerabilities](#queryvulnerabilities)__</td></tr><tr><td>PEP 8</td><td>[query_vulnerabilities](#queryvulnerabilities)</td></tr></table> | Search for Vulnerabilities in your environment by providing a FQL filter and paging details. Returns a set of Vulnerability IDs which match the filter criteria. |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### combinedQueryVulnerabilities
Search for Vulnerabilities in your environment by providing a FQL filter and paging details. Returns a set of Vulnerability entities which match the filter criteria.

#### PEP8 method name
*query_vulnerabilities_combined*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/spotlight/combined/vulnerabilities/v1` |

#### Required Scope 
![spotlight-vulnerabilities:read](https://img.shields.io/badge/Spotlight_Vulnerabilities-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __after__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. To access more than 10k indicators, use the `after` parameter instead of `offset`. |
| __facet__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Select various detail blocks to be returned for each vulnerability. <BR/><BR/>Supported values:<ul><li>`host_info`</li><li>`remediation`</li><li>`cve`</li><li>`evaluation_logic`</li></ul>|
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | [FQL Syntax](Falcon-Query-Language) formatted filter that should be used to limit the results. Wildcards `*` are unsupported.<BR/><BR/>You must provide a filter, either via this keyword or as part of a `parameters` payload in order to use this method. Review the [available filters](#available-filters) table below for more detail. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of results to return. (Max: __5000__, Default: __100__) |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | [FQL Syntax](Falcon-Query-Language) formatted sort filter. <BR/><BR/>Common sort options include:<ul><li>`created_timestamp\|desc`</li><li>`closed_timestamp\|asc`</li><li>`updated_timestamp\|desc`</li></ul>|

##### Available filters
| Name | Description |
| :--- | :--- |
| **aid** | Unique agent identifier (AID) of the sensor where the vulnerability was found. For assets without a Falcon sensor installed, this field matches the asset ID field in asset management. For more info, see Asset Management APIs.<BR/><BR/>Get vulnerabilities for a specific AID:<BR/><BR/>`filter="aid:'abcde6b9a3427d8c4a1af416424d6231'"` |
| **apps.remediation.ids** | Unique identifier of a remediation. This filter supports multiple values and negation.<BR/><BR/>Get the vulnerability ID for a specific remediation ID:<BR/><BR/>`filter="apps.remediation.ids:'7bba2e543744a92962be7afeb6484858'"`<BR/><BR/>Get vulnerabilities for multiple remediation IDs:<BR/><BR/>`filter="apps.remediation.ids:['ID1','ID2','ID3']"` |
| **cid** | Unique system-generated customer identifier (CID) of the account.<BR/><BR/>In multi-CID environments:<ul><li>You can filter by both parent and child CIDs.</li><li>If you're in a parent CID and leave this filter empty, the response includes data about the parent CID and all its child CIDs.</li><li>If you're in a parent CID and use this filter, the response includes data for only the CIDs you filtered by.</li><li>If you're in a non-parent CID, this property only shows data for that CID.</li></ul>Get vulnerabilities for a specific CID:<BR/><BR/>`filter="cid:'0123456789ABCDEFGHIJKLMNOPQRSTUV'"` |
| **closed_timestamp** | Date and time a vulnerability was set to a status of CLOSED<BR/><BR/>Get vulnerabilities that were marked as closed after June 25, 2021 at 10:32 UTC:<BR/><BR/>`filter="closed_timestamp:>'2021-06-25T10:32'"`<BR/><BR/>Get vulnerabilities that were marked as closed before October 18, 2021:<BR/><BR/>`filter="closed_timestamp:<'2021-10-18'"` |
| **confidence** | Whether or not the vulnerability has been confirmed:<BR/><BR/>`confirmed`<BR/>`potential`<BR/><BR/>Get vulnerabilities with a potential confidence level:<BR/><BR/>`filter="confidence:<'potential'"` |
| **created_timestamp** | Date and time when this vulnerability was found in your environment.<BR/><BR/>Tip: Use this filter to get only the vulnerabilities created after the timestamp you last pulled data on.<BR/><BR/>Get vulnerabilities created before September 30, 2021 at 13:22 UTC:<BR/><BR/>`filter="created_timestamp:<'2021-09-25T13:22'"`<BR/><BR/>Get vulnerabilities created after February 12, 2021:<BR/><BR/>`filter="created_timestamp:>'2021-02-12'"` |
| **cve.base_score** | CVE base score<BR/><BR/>`filter="cve.base_score:>50"` |
| **cve.cwes** | Unique identifier for a vulnerability from the Common Weakness Enumeration (CWE) list<BR/><BR/>`filter="cve.cwes:>['CWE-787','CWE-699']"` |
| **cve.exploit_status** | Numeric value of the most severe known exploit. This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`0`: Unproven. No known exploits.</li><li>`30`: Available - Medium. At least one known piece of code developed to take advantage of the vulnerability.</li><li>`60`: Easily accessible - High. An exploit that is packaged and easily available in an exploit framework.</li><li>`90`: Actively used - Critical. An exploit that has been used in at least one attack.</li></ul>Get vulnerabilities with an exploit status of 60:<BR/><BR/>`filter="cve.exploit_status:'60'"`<BR/><BR/>Get vulnerabilities with an exploit status of 30, 60, or 90:<BR/><BR/>`filter="cve.exploit_status:!'0'"`<BR/><BR/>or<BR/><BR/>`filter="cve.exploit_status:['30','60','90']"` |
| **cve.exprt_rating** | ExPRT rating assigned by CrowdStrike's predictive AI rating system. The value must be entered in all caps. This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`UNKNOWN`: The CVE Metadata lacks some required properties or a technical/temporary problem.</li><li>`LOW`: Score is < ~50% Percentile OR it does not have an Exploit prediction.</li><li>`MEDIUM`: Score is > ~50% percentile.</li><li>`HIGH`: Exploit Status = Easily Accessible Exploit OR it fits in the ~80-95% ExPRT Scores.</li><li>`CRITICAL`: Exploit Status = Actively Used Exploit OR it fits in the top 5% ExpRT Scores.</li></ul>Get vulnerabilities with an ExPRT rating of high:<BR/><BR/>`filter="cve.exprt_rating:'HIGH'"`<BR/><BR/>Get vulnerabilities with an ExPRT rating of high or critical:<BR/><BR/>`filter="cve.exprt_rating:['HIGH','CRITICAL']"`<BR/><BR/>Get vulnerabilities with any ExPRT rating other than unknown:<BR/><BR/>`filter="cve.exprt_rating:!'UNKNOWN'"` |
| **cve.id** | Tip: For case-insensitive filtering, add .insensitive to the field name in the filter parameters.<BR/><BR/>Unique identifier for a vulnerability as cataloged in the National Vulnerability Database (NVD). This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get vulnerabilities with a specific single CVE ID:<BR/><BR/>`filter="cve.id:['CVE-2022-1234']"`<BR/><BR/>Get vulnerabilities for multiple CVE IDs:<BR/><BR/>`filter="cve.id:['CVE-2022-1234','CVE-2023-1234']"`<BR/><BR/>Get vulnerabilities that do not contain either of 2 specific CVE IDs:<BR/><BR/>`filter="cve.id:!['CVE-2022-1234','CVE-2023-1234']"` |
| **cve.is_cisa_kev** | Filter for vulnerabilities that are in the CISA Known Exploited Vulnerabilities (KEV) catalog: `true` or `false`<BR/><BR/>This filter supports negation.<BR/><BR/>Get vulnerabilities that are in the CISA KEV catalog:<BR/><BR/>`filter="cve.is_cisa_kev:true"` |
| **cve.remediation_level** | CVSS remediation level of the vulnerability.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities with an official fix:<BR/><BR/>`filter="cve.remediation_level:'O'"`<BR/><BR/>Get vulnerabilities no available fix:<BR/><BR/>`filter="cve.remediation_level:'U'"` |
| **cve.severity** | CVSS severity rating of the vulnerability. The value must be entered in all caps.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`UNKNOWN`: A severity that’s not defined</li><li>`NONE`: No severity provided</li><li>`LOW`: A low severity computed out of the base score</li><li>`MEDIUM`: A medium severity computed out of the base score</li><li>`HIGH`: A high severity computed out of the base score</li><li>`CRITICAL`: a critical severity computed out of the base score</li></ul>Get vulnerabilities with a CVE severity of LOW:<BR/><BR/>`filter="cve.severity:'LOW'"`<BR/><BR/>Get vulnerabilities with any CVE severity but UNKNOWN:<BR/><BR/>`filter="cve.severity:!'UNKNOWN'"`<BR/><BR/>Get vulnerabilities with a CVE severity of LOW and MEDIUM:<BR/><BR/>`filter="cve.severity:['LOW','MEDIUM']"` |
| **cve.types** | Vulnerability type:<ul><li>`Vulnerability`</li><li>`Misconfiguration`</li><li>`Unsupported software`</li></ul>`filter="cve.types:!'Misconfiguration'"` |
| **data_providers.ports** | Ports on the host where the vulnerability was found by the third-party provider<BR/><BR/>Get vulnerabilities found on port 53:<BR/><BR/>`filter="data_providers.ports:'53'"`<BR/><BR/>Get vulnerabilities found on any port:<BR/><BR/>`filter="data_providers.ports:!'0'"`<BR/><BR/> |
| **data_providers.provider** | Name of the data provider<BR/><BR/>Get vulnerabilities for a specific third-party provider:<BR/><BR/>`filter="data_providers.provider:'{provider name}'"` |
| **data_providers.rating** | Possible values:<ul><li>`UNKNOWN`: A severity that’s not defined</li><li>`NONE`: No severity provided</li><li>`LOW`: A low severity computed out of the base score</li><li>`MEDIUM`: A medium severity computed out of the base score</li><li>`HIGH`: A high severity computed out of the base score</li><li>`CRITICAL`: a critical severity computed out of the base score</li></ul>Get vulnerabilities with a third-party rating of `CRITICAL`:<BR/><BR/>`filter="data_providers.rating:'CRITICAL'"` |
| **data_providers.scan_time** | UTC date and time when the vulnerability was most recently identified by the third-party provider<BR/><BR/>Get vulnerabilities scanned by a third-party provider after August 3, 2023:<BR/><BR/>`filter="data_providers.scan_time:>'023-08-03'"` |
| **data_providers.scanner_id** | ID of the third-party scanner that identified the vulnerability<BR/><BR/>Get vulnerabilities found by a specific scanner:<BR/><BR/>`filter="data_providers.scanner_id:'{scanner id}'"` |
| **host_info.asset_criticality** | Assigned criticality level of the asset<BR/><BR/>Possible values:<ul><li>`Critical`</li><li>`High`</li><li>`Noncritical`</li><li>`Unassigned`</li></ul>Get vulnerabilities on hosts with high and critical levels of asset criticality:<BR/><BR/>`filter="host_info.asset_criticality:['Critical','High']"`<BR/><BR/>Get vulnerabilities on hosts without an assigned asset criticality level:<BR/><BR/>`filter="host_info.asset_criticality:!'Unassigned'"` |
| **host_info.groups** | Unique system-assigned ID of a host group. Retrieve the host group ID from Host Group APIs. For more info, see Host and Host Group Management APIs.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get vulnerabilities on hosts in a specific host group ID:<BR/><BR/>`filter="host_info.groups:['03f0b54af2692e99c4cec945818fbef7']"`<BR/><BR/>Get vulnerabilities on hosts in all host groups except a specific host group ID:<BR/><BR/>`filter="host_info.groups:!['03f0b54af2692e99c4cec945818fbef7']"`<BR/><BR/>Get vulnerabilities on hosts in multiple host group IDs:<BR/><BR/>`filter="host_info.groups:['03f0b54af2692e99c4cec945818fbef7','1676624bb307f5054406a3c343d40212']"` |
| **host_info.has_run_container** | Whether or not the host is running Kubernetes containers: `true` or `false`<BR/><BR/>Get vulnerabilities on hosts running Kubernetes containers:<BR/><BR/>`filter="host_info.has_run_container:'true'"` |
| **host_info.instance_state** | Host instance state. |
| **host_info.internet_exposure** | Whether or not the asset is internet-facing:<ul><li>`Yes`</li><li>`No`</li><li>`Pending`</li></ul>Get vulnerabilities on internet-exposed hosts:<BR/><BR/>`filter="host_info.internet_exposure:'Yes'"` |
| **host_info.managed_by** | Indicates if the asset has the Falcon sensor installed:<ul><li>`Falcon sensor`</li><li>`Unmanaged`</li></ul>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities on assets without a Falcon sensor installed:<BR/><BR/>`filter="host_info.managed_by:'Unmanaged'"` |
| **host_info.platform_name** | Operating system platform.<BR/><BR/>This filter supports negation.<BR/><BR/>Possible values:<ul><li>`Windows`</li><li>`Mac`</li><li>`Linux`</li></ul>Get Windows OS vulnerabilities:<BR/><BR/>`filter="host_info.platform_name:'Windows'"`<BR/><BR/>Get Windows OS and macOS vulnerabilities:<BR/><BR/>`filter="host_info.platform_name:!'Linux'"` |
| **host_info.product_type_desc** | Tip: For case-insensitive filtering, add .insensitive to the field name in the filter parameters.<BR/><BR/>Type of host a sensor is running on. This filter supports multiple values and negation. Enter values as shown with the first letter capitalized.<BR/><BR/>Possible values:<ul><li>`Workstation`</li><li>`Server`</li><li>`Domain Controller`</li></ul>Get vulnerabilities on workstation hosts:<BR/><BR/>`filter="host_info.product_type_desc:'Workstation'"`<BR/><BR/>Get vulnerabilities on server and domain controller hosts:<BR/><BR/>`filter="host_info.product_type_desc:!'Workstation'"`<BR/><BR/>or<BR/><BR/>`filter="host_info.product_type_desc:['Domain Controller','Server']"` |
| **host_info.tags** | Name of a tag assigned to a host. Retrieve tags from Host Tags APIs. For more info, see Host and Host Group Management APIs.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get vulnerabilities on hosts tagged with “ephemeral”:<BR/><BR/>`filter="host_info.tags:['ephemeral']"`<BR/><BR/>Get vulnerabilities on hosts with any tag but “search” or “ephemeral”:<BR/><BR/>`filter="host_info.tags:!['search','ephemeral']"`<BR/><BR/>Get vulnerabilities on hosts tagged with “workstation” or “main”:<BR/><BR/>`filter="host_info.tags:['workstation','main']"` |
| **host_info.third_party_asset_ids** | Asset IDs assigned to the host by third-party providers in the format:<BR/><BR/>{data_provider}: {data_provider_asset_id}<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities for a specific third-party asset:<BR/><BR/>`filter="host_info.third_party_asset_ids:'{data_provider}: {data_provider_asset_id}'"` |
| **last_seen_within** | Filter for vulnerabilities based on the number of days since a host last connected to Falcon. Enter a numeric value from 3 to 45 to indicate the number of days you want to look back. All active hosts seen up to the specified number of days are returned with a host_last_seen_timestamp response field populated as follows:<BR/><BR/>A UTC timestamp of the most recent connection displays for hosts that were last seen online more than 3 days ago<BR/><BR/>Null for hosts that have been online in the last 3 days<BR/><BR/>Possible values: Integer, from 3–45<BR/><BR/>Note: Values less than 3 and greater than 45 are not supported and will result in an error.<BR/><BR/>Get vulnerabilities for hosts that last connected to Falcon within the last 10 days:<BR/><BR/>`filter="last_seen_within:'10'"`<BR/><BR/>The host_last_seen_timestamp in the response shows:<ul><li>A timestamp for last host activity detected on days 4-10</li><li>Null for last host activity detected on days 1-3</li></ul> |
| **services.port** | Port on the host where a vulnerability was found by Falcon EASM or a third-party provider<BR/><BR/>`filter="services.port:'443'"` |
| **services.protocol** | Network protocols recognized by Falcon EASM<BR/><BR/>`filter="services.protocol:'pop3'"` |
| **services.transport** | Transport methods recognized by Falcon EASM<BR/><BR/>`filter="services.transport:'tcp'"` |
| **status** | Status of a vulnerability. The value must be entered in all lowercase letters.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`open`: Vulnerabilities that are currently open. A vulnerability is automatically assigned the open status upon creation.</li><li>`closed`: Vulnerabilities that are closed. You can close a vulnerability from the open or reopen status.</li><li>`reopen`: Vulnerabilities that are currently reopened after previously being closed.</li><li>`expired`: Vulnerabilities on decommissioned hosts that are set to be deleted. The expired status appears 3 days before a vulnerability is deleted from the system.</li></ul>Note that vulnerabilities in the expired status are visible only through the API. They do not appear in the Falcon console or in reports.<BR/><BR/>Get vulnerabilities with a status of open:<BR/><BR/>`filter="status:'open'"`<BR/><BR/>Get vulnerabilities with any status except closed:<BR/><BR/>`filter="status:!'closed'"`<BR/><BR/>Get vulnerabilities with a status of open or reopen:<BR/><BR/>`filter="status:['open','reopen']"`<BR/><BR/>or<BR/><BR/>`filter="status:!['closed','expired']"` |
| **suppression_info.is_suppressed** | Indicates if the vulnerability is suppressed by a suppression rule or not<BR/><BR/>Get suppressed vulnerabilities:<BR/><BR/>`filter="suppression_info.is_suppressed:true"` |
| **suppression_info.reason** | Attribute assigned to a suppression rule. One of `ACCEPT_RISK`, `COMPENSATING_CONTROL`, or `FALSE_POSITIVE`.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get suppressed vulnerabilities where the reason for the rule is “accept risk”:<BR/><BR/>`filter="suppression_info.reason:['ACCEPT_RISK']"`<BR/><BR/>Get suppressed vulnerabilities where the reason for the rule is anything except “false positive”:<BR/><BR/>`filter="suppression_info.reason:!['FALSE_POSITIVE']"`<BR/><BR/>Get suppressed vulnerabilities where the reason for the rule is “compensating control” or “false positive”:<BR/><BR/>`filter="suppression_info.reason:['COMPENSATING_CONTROL','FALSE_POSITIVE']"` |
| **updated_timestamp** | UTC date and time of the last update made on a vulnerability<BR/><BR/>Get vulnerabilities that were last updated before October 20, 2021 at 10:36 PM UTC:<BR/><BR/>`filter="updated_timestamp:<'2021-10-20T22:36'"`<BR/><BR/>Get vulnerabilities that were last updated after September 15, 2021:<BR/><BR/>`filter="updated_timestamp:>'2021-09-15'"` |
| **vulnerability_id** | Tip: For case-insensitive filtering, add .insensitive to the field name in the filter parameters.<BR/><BR/>CVE ID of the vulnerability. If there’s no CVE ID, this is the CrowdStrike or third-party ID of the vulnerability<BR/><BR/>For more info, see Asset Management APIs.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities with a specific single CVE ID:<BR/><BR/>`filter="vulnerability_id:['CVE-2022-1234']"`<BR/><BR/>Get vulnerabilities for multiple CVE IDs:<BR/><BR/>`filter="vulnerability_id:['CVE-2022-1234','CVE-2023-4321']"`<BR/><BR/>Get vulnerabilities that do not contain either of 2 specific CVE IDs:<BR/><BR/>`filter="vulnerability_id:!['CVE-2022-1234','CVE-2023-4321']"` |

#### Usage
You must provide a value for _filter_ to make use of this operation, either by using the `filter` keyword or as part of your `parameters` payload.

##### Service class example (PEP8 syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.query_vulnerabilities_combined(filter="string",
                                                 facet="string",
                                                 limit=integer,
                                                 sort="string",
                                                 after="string"
                                                 )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.combinedQueryVulnerabilities(filter="string",
                                               facet="string",
                                               limit=integer,
                                               sort="string",
                                               after="string"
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

response = falcon.command("combinedQueryVulnerabilities",
                          filter="string",
                          facet="string",
                          limit=integer,
                          sort="string",
                          after="string"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### getRemediationsV2
Get details on remediation by providing one or more IDs

#### PEP8 method name
*get_remediations_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/spotlight/entities/remediations/v2` |

#### Required Scope 
![spotlight-vulnerabilities:read](https://img.shields.io/badge/Spotlight_Vulnerabilities-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more remediation IDs. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_remediations_v2(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getRemediationsV2(ids=id_list)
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

response = falcon.command("getRemediationsV2", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### getVulnerabilities
Get details on vulnerabilities by providing one or more IDs

#### PEP8 method name
*get_vulnerabilities*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/spotlight/entities/vulnerabilities/v2` |

#### Required Scope 
![spotlight-vulnerabilities:read](https://img.shields.io/badge/Spotlight_Vulnerabilities-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | One or more vulnerability IDs (max: 400). Find vulnerability IDs with [queryVulnerabilities](#queryvulnerabilities). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_vulnerabilities(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.getVulnerabilities(ids=id_list)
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

response = falcon.command("getVulnerabilities", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### queryVulnerabilities
Search for Vulnerabilities in your environment by providing a FQL filter and paging details. Returns a set of Vulnerability IDs which match the filter criteria

#### PEP8 method name
*query_vulnerabilities*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/spotlight/queries/vulnerabilities/v1` |

#### Required Scope 
![spotlight-vulnerabilities:read](https://img.shields.io/badge/Spotlight_Vulnerabilities-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __after__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | A pagination token used with the `limit` parameter to manage pagination of results. On your first request, don't provide an `after` token. On subsequent requests, provide the `after` token from the previous response to continue from that place in the results. |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The number of items to return in this response (default: 100, max: 400). Use with the after parameter to manage pagination of results. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Sort vulnerabilities by their properties. Common sort options include:  <ul><li>`created_timestamp\|desc`</li><li>`closed_timestamp\|asc`</li><li>`updated_timestamp\|desc`</li></ul> |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Filter items using a query in Falcon Query Language (FQL). Wildcards * are unsupported.   Common filter options include:  <ul><li>`created_timestamp:>'2019-11-25T22:36:12Z'`</li><li>`closed_timestamp:>'2019-11-25T22:36:12Z'`</li><li>`aid:'8e7656b27d8c49a34a1af416424d6231'`</li></ul>You must provide a filter, either via this keyword or as part of a `parameters` payload in order to use this method. Review the [available filters](#available-filters-1) table below for more detail. |

##### Available filters
| Name | Description |
| :--- | :--- |
| **aid** | Unique agent identifier (AID) of the sensor where the vulnerability was found. For assets without a Falcon sensor installed, this field matches the asset ID field in asset management. For more info, see Asset Management APIs.<BR/><BR/>Get vulnerabilities for a specific AID:<BR/><BR/>`filter="aid:'abcde6b9a3427d8c4a1af416424d6231'"` |
| **apps.remediation.ids** | Unique identifier of a remediation. This filter supports multiple values and negation.<BR/><BR/>Get the vulnerability ID for a specific remediation ID:<BR/><BR/>`filter="apps.remediation.ids:'7bba2e543744a92962be7afeb6484858'"`<BR/><BR/>Get vulnerabilities for multiple remediation IDs:<BR/><BR/>`filter="apps.remediation.ids:['ID1','ID2','ID3']"` |
| **cid** | Unique system-generated customer identifier (CID) of the account.<BR/><BR/>In multi-CID environments:<ul><li>You can filter by both parent and child CIDs.</li><li>If you're in a parent CID and leave this filter empty, the response includes data about the parent CID and all its child CIDs.</li><li>If you're in a parent CID and use this filter, the response includes data for only the CIDs you filtered by.</li><li>If you're in a non-parent CID, this property only shows data for that CID.</li></ul>Get vulnerabilities for a specific CID:<BR/><BR/>`filter="cid:'0123456789ABCDEFGHIJKLMNOPQRSTUV'"` |
| **closed_timestamp** | Date and time a vulnerability was set to a status of CLOSED<BR/><BR/>Get vulnerabilities that were marked as closed after June 25, 2021 at 10:32 UTC:<BR/><BR/>`filter="closed_timestamp:>'2021-06-25T10:32'"`<BR/><BR/>Get vulnerabilities that were marked as closed before October 18, 2021:<BR/><BR/>`filter="closed_timestamp:<'2021-10-18'"` |
| **confidence** | Whether or not the vulnerability has been confirmed:<BR/><BR/>`confirmed`<BR/>`potential`<BR/><BR/>Get vulnerabilities with a potential confidence level:<BR/><BR/>`filter="confidence:<'potential'"` |
| **created_timestamp** | Date and time when this vulnerability was found in your environment.<BR/><BR/>Tip: Use this filter to get only the vulnerabilities created after the timestamp you last pulled data on.<BR/><BR/>Get vulnerabilities created before September 30, 2021 at 13:22 UTC:<BR/><BR/>`filter="created_timestamp:<'2021-09-25T13:22'"`<BR/><BR/>Get vulnerabilities created after February 12, 2021:<BR/><BR/>`filter="created_timestamp:>'2021-02-12'"` |
| **cve.base_score** | CVE base score<BR/><BR/>`filter="cve.base_score:>50"` |
| **cve.cwes** | Unique identifier for a vulnerability from the Common Weakness Enumeration (CWE) list<BR/><BR/>`filter="cve.cwes:>['CWE-787','CWE-699']"` |
| **cve.exploit_status** | Numeric value of the most severe known exploit. This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`0`: Unproven. No known exploits.</li><li>`30`: Available - Medium. At least one known piece of code developed to take advantage of the vulnerability.</li><li>`60`: Easily accessible - High. An exploit that is packaged and easily available in an exploit framework.</li><li>`90`: Actively used - Critical. An exploit that has been used in at least one attack.</li></ul>Get vulnerabilities with an exploit status of 60:<BR/><BR/>`filter="cve.exploit_status:'60'"`<BR/><BR/>Get vulnerabilities with an exploit status of 30, 60, or 90:<BR/><BR/>`filter="cve.exploit_status:!'0'"`<BR/><BR/>or<BR/><BR/>`filter="cve.exploit_status:['30','60','90']"` |
| **cve.exprt_rating** | ExPRT rating assigned by CrowdStrike's predictive AI rating system. The value must be entered in all caps. This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`UNKNOWN`: The CVE Metadata lacks some required properties or a technical/temporary problem.</li><li>`LOW`: Score is < ~50% Percentile OR it does not have an Exploit prediction.</li><li>`MEDIUM`: Score is > ~50% percentile.</li><li>`HIGH`: Exploit Status = Easily Accessible Exploit OR it fits in the ~80-95% ExPRT Scores.</li><li>`CRITICAL`: Exploit Status = Actively Used Exploit OR it fits in the top 5% ExpRT Scores.</li></ul>Get vulnerabilities with an ExPRT rating of high:<BR/><BR/>`filter="cve.exprt_rating:'HIGH'"`<BR/><BR/>Get vulnerabilities with an ExPRT rating of high or critical:<BR/><BR/>`filter="cve.exprt_rating:['HIGH','CRITICAL']"`<BR/><BR/>Get vulnerabilities with any ExPRT rating other than unknown:<BR/><BR/>`filter="cve.exprt_rating:!'UNKNOWN'"` |
| **cve.id** | Tip: For case-insensitive filtering, add .insensitive to the field name in the filter parameters.<BR/><BR/>Unique identifier for a vulnerability as cataloged in the National Vulnerability Database (NVD). This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get vulnerabilities with a specific single CVE ID:<BR/><BR/>`filter="cve.id:['CVE-2022-1234']"`<BR/><BR/>Get vulnerabilities for multiple CVE IDs:<BR/><BR/>`filter="cve.id:['CVE-2022-1234','CVE-2023-1234']"`<BR/><BR/>Get vulnerabilities that do not contain either of 2 specific CVE IDs:<BR/><BR/>`filter="cve.id:!['CVE-2022-1234','CVE-2023-1234']"` |
| **cve.is_cisa_kev** | Filter for vulnerabilities that are in the CISA Known Exploited Vulnerabilities (KEV) catalog: `true` or `false`<BR/><BR/>This filter supports negation.<BR/><BR/>Get vulnerabilities that are in the CISA KEV catalog:<BR/><BR/>`filter="cve.is_cisa_kev:true"` |
| **cve.remediation_level** | CVSS remediation level of the vulnerability.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities with an official fix:<BR/><BR/>`filter="cve.remediation_level:'O'"`<BR/><BR/>Get vulnerabilities no available fix:<BR/><BR/>`filter="cve.remediation_level:'U'"` |
| **cve.severity** | CVSS severity rating of the vulnerability. The value must be entered in all caps.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`UNKNOWN`: A severity that’s not defined</li><li>`NONE`: No severity provided</li><li>`LOW`: A low severity computed out of the base score</li><li>`MEDIUM`: A medium severity computed out of the base score</li><li>`HIGH`: A high severity computed out of the base score</li><li>`CRITICAL`: a critical severity computed out of the base score</li></ul>Get vulnerabilities with a CVE severity of LOW:<BR/><BR/>`filter="cve.severity:'LOW'"`<BR/><BR/>Get vulnerabilities with any CVE severity but UNKNOWN:<BR/><BR/>`filter="cve.severity:!'UNKNOWN'"`<BR/><BR/>Get vulnerabilities with a CVE severity of LOW and MEDIUM:<BR/><BR/>`filter="cve.severity:['LOW','MEDIUM']"` |
| **cve.types** | Vulnerability type:<ul><li>`Vulnerability`</li><li>`Misconfiguration`</li><li>`Unsupported software`</li></ul>`filter="cve.types:!'Misconfiguration'"` |
| **data_providers.ports** | Ports on the host where the vulnerability was found by the third-party provider<BR/><BR/>Get vulnerabilities found on port 53:<BR/><BR/>`filter="data_providers.ports:'53'"`<BR/><BR/>Get vulnerabilities found on any port:<BR/><BR/>`filter="data_providers.ports:!'0'"`<BR/><BR/> |
| **data_providers.provider** | Name of the data provider<BR/><BR/>Get vulnerabilities for a specific third-party provider:<BR/><BR/>`filter="data_providers.provider:'{provider name}'"` |
| **data_providers.rating** | Possible values:<ul><li>`UNKNOWN`: A severity that’s not defined</li><li>`NONE`: No severity provided</li><li>`LOW`: A low severity computed out of the base score</li><li>`MEDIUM`: A medium severity computed out of the base score</li><li>`HIGH`: A high severity computed out of the base score</li><li>`CRITICAL`: a critical severity computed out of the base score</li></ul>Get vulnerabilities with a third-party rating of `CRITICAL`:<BR/><BR/>`filter="data_providers.rating:'CRITICAL'"` |
| **data_providers.scan_time** | UTC date and time when the vulnerability was most recently identified by the third-party provider<BR/><BR/>Get vulnerabilities scanned by a third-party provider after August 3, 2023:<BR/><BR/>`filter="data_providers.scan_time:>'023-08-03'"` |
| **data_providers.scanner_id** | ID of the third-party scanner that identified the vulnerability<BR/><BR/>Get vulnerabilities found by a specific scanner:<BR/><BR/>`filter="data_providers.scanner_id:'{scanner id}'"` |
| **host_info.asset_criticality** | Assigned criticality level of the asset<BR/><BR/>Possible values:<ul><li>`Critical`</li><li>`High`</li><li>`Noncritical`</li><li>`Unassigned`</li></ul>Get vulnerabilities on hosts with high and critical levels of asset criticality:<BR/><BR/>`filter="host_info.asset_criticality:['Critical','High']"`<BR/><BR/>Get vulnerabilities on hosts without an assigned asset criticality level:<BR/><BR/>`filter="host_info.asset_criticality:!'Unassigned'"` |
| **host_info.groups** | Unique system-assigned ID of a host group. Retrieve the host group ID from Host Group APIs. For more info, see Host and Host Group Management APIs.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get vulnerabilities on hosts in a specific host group ID:<BR/><BR/>`filter="host_info.groups:['03f0b54af2692e99c4cec945818fbef7']"`<BR/><BR/>Get vulnerabilities on hosts in all host groups except a specific host group ID:<BR/><BR/>`filter="host_info.groups:!['03f0b54af2692e99c4cec945818fbef7']"`<BR/><BR/>Get vulnerabilities on hosts in multiple host group IDs:<BR/><BR/>`filter="host_info.groups:['03f0b54af2692e99c4cec945818fbef7','1676624bb307f5054406a3c343d40212']"` |
| **host_info.has_run_container** | Whether or not the host is running Kubernetes containers: `true` or `false`<BR/><BR/>Get vulnerabilities on hosts running Kubernetes containers:<BR/><BR/>`filter="host_info.has_run_container:'true'"` |
| **host_info.instance_state** | Host instance state. |
| **host_info.internet_exposure** | Whether or not the asset is internet-facing:<ul><li>`Yes`</li><li>`No`</li><li>`Pending`</li></ul>Get vulnerabilities on internet-exposed hosts:<BR/><BR/>`filter="host_info.internet_exposure:'Yes'"` |
| **host_info.managed_by** | Indicates if the asset has the Falcon sensor installed:<ul><li>`Falcon sensor`</li><li>`Unmanaged`</li></ul>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities on assets without a Falcon sensor installed:<BR/><BR/>`filter="host_info.managed_by:'Unmanaged'"` |
| **host_info.platform_name** | Operating system platform.<BR/><BR/>This filter supports negation.<BR/><BR/>Possible values:<ul><li>`Windows`</li><li>`Mac`</li><li>`Linux`</li></ul>Get Windows OS vulnerabilities:<BR/><BR/>`filter="host_info.platform_name:'Windows'"`<BR/><BR/>Get Windows OS and macOS vulnerabilities:<BR/><BR/>`filter="host_info.platform_name:!'Linux'"` |
| **host_info.product_type_desc** | Tip: For case-insensitive filtering, add .insensitive to the field name in the filter parameters.<BR/><BR/>Type of host a sensor is running on. This filter supports multiple values and negation. Enter values as shown with the first letter capitalized.<BR/><BR/>Possible values:<ul><li>`Workstation`</li><li>`Server`</li><li>`Domain Controller`</li></ul>Get vulnerabilities on workstation hosts:<BR/><BR/>`filter="host_info.product_type_desc:'Workstation'"`<BR/><BR/>Get vulnerabilities on server and domain controller hosts:<BR/><BR/>`filter="host_info.product_type_desc:!'Workstation'"`<BR/><BR/>or<BR/><BR/>`filter="host_info.product_type_desc:['Domain Controller','Server']"` |
| **host_info.tags** | Name of a tag assigned to a host. Retrieve tags from Host Tags APIs. For more info, see Host and Host Group Management APIs.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get vulnerabilities on hosts tagged with “ephemeral”:<BR/><BR/>`filter="host_info.tags:['ephemeral']"`<BR/><BR/>Get vulnerabilities on hosts with any tag but “search” or “ephemeral”:<BR/><BR/>`filter="host_info.tags:!['search','ephemeral']"`<BR/><BR/>Get vulnerabilities on hosts tagged with “workstation” or “main”:<BR/><BR/>`filter="host_info.tags:['workstation','main']"` |
| **host_info.third_party_asset_ids** | Asset IDs assigned to the host by third-party providers in the format:<BR/><BR/>{data_provider}: {data_provider_asset_id}<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities for a specific third-party asset:<BR/><BR/>`filter="host_info.third_party_asset_ids:'{data_provider}: {data_provider_asset_id}'"` |
| **last_seen_within** | Filter for vulnerabilities based on the number of days since a host last connected to Falcon. Enter a numeric value from 3 to 45 to indicate the number of days you want to look back. All active hosts seen up to the specified number of days are returned with a host_last_seen_timestamp response field populated as follows:<BR/><BR/>A UTC timestamp of the most recent connection displays for hosts that were last seen online more than 3 days ago<BR/><BR/>Null for hosts that have been online in the last 3 days<BR/><BR/>Possible values: Integer, from 3–45<BR/><BR/>Note: Values less than 3 and greater than 45 are not supported and will result in an error.<BR/><BR/>Get vulnerabilities for hosts that last connected to Falcon within the last 10 days:<BR/><BR/>`filter="last_seen_within:'10'"`<BR/><BR/>The host_last_seen_timestamp in the response shows:<ul><li>A timestamp for last host activity detected on days 4-10</li><li>Null for last host activity detected on days 1-3</li></ul> |
| **services.port** | Port on the host where a vulnerability was found by Falcon EASM or a third-party provider<BR/><BR/>`filter="services.port:'443'"` |
| **services.protocol** | Network protocols recognized by Falcon EASM<BR/><BR/>`filter="services.protocol:'pop3'"` |
| **services.transport** | Transport methods recognized by Falcon EASM<BR/><BR/>`filter="services.transport:'tcp'"` |
| **status** | Status of a vulnerability. The value must be entered in all lowercase letters.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Possible values:<ul><li>`open`: Vulnerabilities that are currently open. A vulnerability is automatically assigned the open status upon creation.</li><li>`closed`: Vulnerabilities that are closed. You can close a vulnerability from the open or reopen status.</li><li>`reopen`: Vulnerabilities that are currently reopened after previously being closed.</li><li>`expired`: Vulnerabilities on decommissioned hosts that are set to be deleted. The expired status appears 3 days before a vulnerability is deleted from the system.</li></ul>Note that vulnerabilities in the expired status are visible only through the API. They do not appear in the Falcon console or in reports.<BR/><BR/>Get vulnerabilities with a status of open:<BR/><BR/>`filter="status:'open'"`<BR/><BR/>Get vulnerabilities with any status except closed:<BR/><BR/>`filter="status:!'closed'"`<BR/><BR/>Get vulnerabilities with a status of open or reopen:<BR/><BR/>`filter="status:['open','reopen']"`<BR/><BR/>or<BR/><BR/>`filter="status:!['closed','expired']"` |
| **suppression_info.is_suppressed** | Indicates if the vulnerability is suppressed by a suppression rule or not<BR/><BR/>Get suppressed vulnerabilities:<BR/><BR/>`filter="suppression_info.is_suppressed:true"` |
| **suppression_info.reason** | Attribute assigned to a suppression rule. One of `ACCEPT_RISK`, `COMPENSATING_CONTROL`, or `FALSE_POSITIVE`.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Note: All values must be enclosed in brackets, including single values.<BR/><BR/>Get suppressed vulnerabilities where the reason for the rule is “accept risk”:<BR/><BR/>`filter="suppression_info.reason:['ACCEPT_RISK']"`<BR/><BR/>Get suppressed vulnerabilities where the reason for the rule is anything except “false positive”:<BR/><BR/>`filter="suppression_info.reason:!['FALSE_POSITIVE']"`<BR/><BR/>Get suppressed vulnerabilities where the reason for the rule is “compensating control” or “false positive”:<BR/><BR/>`filter="suppression_info.reason:['COMPENSATING_CONTROL','FALSE_POSITIVE']"` |
| **updated_timestamp** | UTC date and time of the last update made on a vulnerability<BR/><BR/>Get vulnerabilities that were last updated before October 20, 2021 at 10:36 PM UTC:<BR/><BR/>`filter="updated_timestamp:<'2021-10-20T22:36'"`<BR/><BR/>Get vulnerabilities that were last updated after September 15, 2021:<BR/><BR/>`filter="updated_timestamp:>'2021-09-15'"` |
| **vulnerability_id** | Tip: For case-insensitive filtering, add .insensitive to the field name in the filter parameters.<BR/><BR/>CVE ID of the vulnerability. If there’s no CVE ID, this is the CrowdStrike or third-party ID of the vulnerability<BR/><BR/>For more info, see Asset Management APIs.<BR/><BR/>This filter supports multiple values and negation.<BR/><BR/>Get vulnerabilities with a specific single CVE ID:<BR/><BR/>`filter="vulnerability_id:['CVE-2022-1234']"`<BR/><BR/>Get vulnerabilities for multiple CVE IDs:<BR/><BR/>`filter="vulnerability_id:['CVE-2022-1234','CVE-2023-4321']"`<BR/><BR/>Get vulnerabilities that do not contain either of 2 specific CVE IDs:<BR/><BR/>`filter="vulnerability_id:!['CVE-2022-1234','CVE-2023-4321']"` |


#### Usage
You must provide a value for _filter_ to make use of this operation, either by using the `filter` keyword or as part of your `parameters` payload.

##### Service class example (PEP8 syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.query_vulnerabilities(after="string",
                                        limit=integer,
                                        sort="string",
                                        filter="string"
                                        )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import SpotlightVulnerabilities

# Do not hardcode API credentials!
falcon = SpotlightVulnerabilities(client_id=CLIENT_ID,
                                  client_secret=CLIENT_SECRET
                                  )

response = falcon.queryVulnerabilities(after="string",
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

response = falcon.command("queryVulnerabilities",
                          after="string",
                          limit=integer,
                          sort="string",
                          filter="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)