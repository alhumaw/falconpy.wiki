![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Case Management service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.5.5-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[aggregates_file_details_post_v1](#aggregates_file_details_post_v1)__</td></tr><tr><td>PEP 8</td><td>[aggregates_file_details_post_v1](#aggregates_file_details_post_v1)</td></tr></table> | Get file details aggregates as specified via json in the request body. |
| <table><tr><td colspan='2'>__[combined_file_details_get_v1](#combined_file_details_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_file_details](#combined_file_details_get_v1)</td></tr></table> | Query file details |
| <table><tr><td colspan='2'>__[entities_file_details_get_v1](#entities_file_details_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_file_details](#entities_file_details_get_v1)</td></tr></table> | Get file details by id |
| <table><tr><td colspan='2'>__[entities_file_details_patch_v1](#entities_file_details_patch_v1)__</td></tr><tr><td>PEP 8</td><td>[update_file_details](#entities_file_details_patch_v1)</td></tr></table> | Update file details |
| <table><tr><td colspan='2'>__[entities_files_bulk_download_post_v1](#entities_files_bulk_download_post_v1)__</td></tr><tr><td>PEP 8</td><td>[bulk_download_files](#entities_files_bulk_download_post_v1)</td></tr></table> | Download multiple existing file from case as a ZIP |
| <table><tr><td colspan='2'>__[entities_files_download_get_v1](#entities_files_download_get_v1)__</td></tr><tr><td>PEP 8</td><td>[download_existing_files](#entities_files_download_get_v1)</td></tr></table> | Download existing file from case |
| <table><tr><td colspan='2'>__[entities_files_download_post_v1](#entities_files_download_post_v1)__</td></tr><tr><td>PEP 8</td><td>[entities_files_download_post_v1](#entities_files_download_post_v1)</td></tr></table> | Download existing files from case |
| <table><tr><td colspan='2'>__[entities_files_upload_post_v1](#entities_files_upload_post_v1)__</td></tr><tr><td>PEP 8</td><td>[upload_file](#entities_files_upload_post_v1)</td></tr></table> | Upload file for case |
| <table><tr><td colspan='2'>__[entities_files_delete_v1](#entities_files_delete_v1)__</td></tr><tr><td>PEP 8</td><td>[delete_file_details](#entities_files_delete_v1)</td></tr></table> | Delete file details by id |
| <table><tr><td colspan='2'>__[queries_file_details_get_v1](#queries_file_details_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_file_detail_ids](#queries_file_details_get_v1)</td></tr></table> | Query for ids of file details |
| <table><tr><td colspan='2'>__[entities_get_rtr_file_metadata_post_v1](#entities_get_rtr_file_metadata_post_v1)__</td></tr><tr><td>PEP 8</td><td>[get_rtr_file_metadata](#entities_get_rtr_file_metadata_post_v1)</td></tr></table> | Get metadata for a file via RTR without retrieving it |
| <table><tr><td colspan='2'>__[entities_retrieve_rtr_file_post_v1](#entities_retrieve_rtr_file_post_v1)__</td></tr><tr><td>PEP 8</td><td>[retrieve_rtr_file](#entities_retrieve_rtr_file_post_v1)</td></tr></table> | Retrieve a file from host using RTR and add it to a case |
| <table><tr><td colspan='2'>__[entities_retrieve_rtr_recent_file_post_v1](#entities_retrieve_rtr_recent_file_post_v1)__</td></tr><tr><td>PEP 8</td><td>[retrieve_rtr_recent_file](#entities_retrieve_rtr_recent_file_post_v1)</td></tr></table> | Retrieve a recently fetched RTR file and add it to a case |
| <table><tr><td colspan='2'>__[aggregates_notification_groups_post_v1](#aggregates_notification_groups_post_v1)__</td></tr><tr><td>PEP 8</td><td>[get_notification_groups_aggregation](#aggregates_notification_groups_post_v1)</td></tr></table> | Get notification groups aggregations |
| <table><tr><td colspan='2'>__[aggregates_notification_groups_post_v2](#aggregates_notification_groups_post_v2)__</td></tr><tr><td>PEP 8</td><td>[get_notification_groups_aggregation_v2](#aggregates_notification_groups_post_v2)</td></tr></table> | Get notification groups aggregations |
| <table><tr><td colspan='2'>__[aggregates_slas_post_v1](#aggregates_slas_post_v1)__</td></tr><tr><td>PEP 8</td><td>[get_sla_aggregations](#aggregates_slas_post_v1)</td></tr></table> | Get SLA aggregations |
| <table><tr><td colspan='2'>__[aggregates_templates_post_v1](#aggregates_templates_post_v1)__</td></tr><tr><td>PEP 8</td><td>[get_template_aggregations](#aggregates_templates_post_v1)</td></tr></table> | Get templates aggregations |
| <table><tr><td colspan='2'>__[aggregates_access_tags_post_v1](#aggregates_access_tags_post_v1)__</td></tr><tr><td>PEP 8</td><td>[get_access_tag_aggregations](#aggregates_access_tags_post_v1)</td></tr></table> | Get access tag aggregates |
| <table><tr><td colspan='2'>__[entities_access_tags_get_v1](#entities_access_tags_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_access_tags](#entities_access_tags_get_v1)</td></tr></table> | Get access tags |
| <table><tr><td colspan='2'>__[entities_fields_get_v1](#entities_fields_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_fields](#entities_fields_get_v1)</td></tr></table> | Get fields by ID |
| <table><tr><td colspan='2'>__[entities_notification_groups_get_v1](#entities_notification_groups_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_notification_groups](#entities_notification_groups_get_v1)</td></tr></table> | Get notification groups by ID |
| <table><tr><td colspan='2'>__[entities_notification_groups_post_v1](#entities_notification_groups_post_v1)__</td></tr><tr><td>PEP 8</td><td>[create_notification_group](#entities_notification_groups_post_v1)</td></tr></table> | Create notification group |
| <table><tr><td colspan='2'>__[entities_notification_groups_patch_v1](#entities_notification_groups_patch_v1)__</td></tr><tr><td>PEP 8</td><td>[update_notification_group](#entities_notification_groups_patch_v1)</td></tr></table> | Update notification group |
| <table><tr><td colspan='2'>__[entities_notification_groups_delete_v1](#entities_notification_groups_delete_v1)__</td></tr><tr><td>PEP 8</td><td>[delete_notification_group](#entities_notification_groups_delete_v1)</td></tr></table> | Delete notification groups by ID |
| <table><tr><td colspan='2'>__[entities_notification_groups_get_v2](#entities_notification_groups_get_v2)__</td></tr><tr><td>PEP 8</td><td>[get_notification_groups_v2](#entities_notification_groups_get_v2)</td></tr></table> | Get notification groups by ID |
| <table><tr><td colspan='2'>__[entities_notification_groups_post_v2](#entities_notification_groups_post_v2)__</td></tr><tr><td>PEP 8</td><td>[create_notification_group_v2](#entities_notification_groups_post_v2)</td></tr></table> | Create notification group |
| <table><tr><td colspan='2'>__[entities_notification_groups_patch_v2](#entities_notification_groups_patch_v2)__</td></tr><tr><td>PEP 8</td><td>[update_notification_group_v2](#entities_notification_groups_patch_v2)</td></tr></table> | Update notification group |
| <table><tr><td colspan='2'>__[entities_notification_groups_delete_v2](#entities_notification_groups_delete_v2)__</td></tr><tr><td>PEP 8</td><td>[delete_notification_group_v2](#entities_notification_groups_delete_v2)</td></tr></table> | Delete notification groups by ID |
| <table><tr><td colspan='2'>__[entities_slas_get_v1](#entities_slas_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_slas](#entities_slas_get_v1)</td></tr></table> | Get SLAs by ID |
| <table><tr><td colspan='2'>__[entities_slas_post_v1](#entities_slas_post_v1)__</td></tr><tr><td>PEP 8</td><td>[create_sla](#entities_slas_post_v1)</td></tr></table> | Create SLA |
| <table><tr><td colspan='2'>__[entities_slas_patch_v1](#entities_slas_patch_v1)__</td></tr><tr><td>PEP 8</td><td>[update_sla](#entities_slas_patch_v1)</td></tr></table> | Update SLA |
| <table><tr><td colspan='2'>__[entities_slas_delete_v1](#entities_slas_delete_v1)__</td></tr><tr><td>PEP 8</td><td>[delete_sla](#entities_slas_delete_v1)</td></tr></table> | Delete SLAs |
| <table><tr><td colspan='2'>__[entities_template_snapshots_get_v1](#entities_template_snapshots_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_template_snapshots](#entities_template_snapshots_get_v1)</td></tr></table> | Get template snapshots |
| <table><tr><td colspan='2'>__[entities_templates_export_get_v1](#entities_templates_export_get_v1)__</td></tr><tr><td>PEP 8</td><td>[export_templates](#entities_templates_export_get_v1)</td></tr></table> | Export templates to files in a zip archive |
| <table><tr><td colspan='2'>__[entities_templates_import_post_v1](#entities_templates_import_post_v1)__</td></tr><tr><td>PEP 8</td><td>[import_template](#entities_templates_import_post_v1)</td></tr></table> | Import a template from a file |
| <table><tr><td colspan='2'>__[entities_templates_get_v1](#entities_templates_get_v1)__</td></tr><tr><td>PEP 8</td><td>[get_templates](#entities_templates_get_v1)</td></tr></table> | Get templates by ID |
| <table><tr><td colspan='2'>__[entities_templates_post_v1](#entities_templates_post_v1)__</td></tr><tr><td>PEP 8</td><td>[create_template](#entities_templates_post_v1)</td></tr></table> | Create template |
| <table><tr><td colspan='2'>__[entities_templates_patch_v1](#entities_templates_patch_v1)__</td></tr><tr><td>PEP 8</td><td>[update_template](#entities_templates_patch_v1)</td></tr></table> | Update template |
| <table><tr><td colspan='2'>__[entities_templates_delete_v1](#entities_templates_delete_v1)__</td></tr><tr><td>PEP 8</td><td>[delete_templates](#entities_templates_delete_v1)</td></tr></table> | Delete templates |
| <table><tr><td colspan='2'>__[queries_access_tags_get_v1](#queries_access_tags_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_access_tags](#queries_access_tags_get_v1)</td></tr></table> | Query access tags |
| <table><tr><td colspan='2'>__[queries_fields_get_v1](#queries_fields_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_fields](#queries_fields_get_v1)</td></tr></table> | Query fields |
| <table><tr><td colspan='2'>__[queries_notification_groups_get_v1](#queries_notification_groups_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_notification_groups](#queries_notification_groups_get_v1)</td></tr></table> | Query notification groups |
| <table><tr><td colspan='2'>__[queries_notification_groups_get_v2](#queries_notification_groups_get_v2)__</td></tr><tr><td>PEP 8</td><td>[query_notification_groups_v2](#queries_notification_groups_get_v2)</td></tr></table> | Query notification groups |
| <table><tr><td colspan='2'>__[queries_slas_get_v1](#queries_slas_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_slas](#queries_slas_get_v1)</td></tr></table> | Query SLAs |
| <table><tr><td colspan='2'>__[queries_template_snapshots_get_v1](#queries_template_snapshots_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_template_snapshots](#queries_template_snapshots_get_v1)</td></tr></table> | Query template snapshots |
| <table><tr><td colspan='2'>__[queries_templates_get_v1](#queries_templates_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_templates](#queries_templates_get_v1)</td></tr></table> | Query templates |
| <table><tr><td colspan='2'>__[entities_alert_evidence_post_v1](#entities_alert_evidence_post_v1)__</td></tr><tr><td>PEP 8</td><td>[add_case_alert_evidence](#entities_alert_evidence_post_v1)</td></tr></table> | Adds the given list of alert evidence to the specified case |
| <table><tr><td colspan='2'>__[entities_case_tags_post_v1](#entities_case_tags_post_v1)__</td></tr><tr><td>PEP 8</td><td>[add_case_tags](#entities_case_tags_post_v1)</td></tr></table> | Adds the given list of tags to the specified case |
| <table><tr><td colspan='2'>__[entities_case_tags_delete_v1](#entities_case_tags_delete_v1)__</td></tr><tr><td>PEP 8</td><td>[delete_case_tags](#entities_case_tags_delete_v1)</td></tr></table> | Removes the specified tags from the specified case |
| <table><tr><td colspan='2'>__[entities_cases_put_v2](#entities_cases_put_v2)__</td></tr><tr><td>PEP 8</td><td>[create_case](#entities_cases_put_v2)</td></tr></table> | Creates the given Case |
| <table><tr><td colspan='2'>__[entities_cases_post_v2](#entities_cases_post_v2)__</td></tr><tr><td>PEP 8</td><td>[get_cases](#entities_cases_post_v2)</td></tr></table> | Retrieves all Cases given their IDs |
| <table><tr><td colspan='2'>__[entities_cases_patch_v2](#entities_cases_patch_v2)__</td></tr><tr><td>PEP 8</td><td>[update_case_fields](#entities_cases_patch_v2)</td></tr></table> | Updates given fields on the specified case |
| <table><tr><td colspan='2'>__[entities_event_evidence_post_v1](#entities_event_evidence_post_v1)__</td></tr><tr><td>PEP 8</td><td>[add_case_event_evidence](#entities_event_evidence_post_v1)</td></tr></table> | Adds the given list of event evidence to the specified case |
| <table><tr><td colspan='2'>__[queries_cases_get_v1](#queries_cases_get_v1)__</td></tr><tr><td>PEP 8</td><td>[query_case_ids](#queries_cases_get_v1)</td></tr></table> | Retrieves all Cases IDs that match a given query |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### aggregates_file_details_post_v1
Get file details aggregates as specified via json in the request body.

#### PEP8 method name
*aggregates_file_details_post_v1*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/aggregates/file-details/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.aggregates_file_details_post_v1(ids=id_list,
                                                  filter="string"
                                                  )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.aggregates_file_details_post_v1(ids=id_list,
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

response = falcon.command("aggregates_file_details_post_v1",
                          ids="string",
                          filter="string",
                          body={}
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### combined_file_details_get_v1
Query file details

#### PEP8 method name
*query_file_details*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/case-files/combined/file-details/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 10. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_file_details(filter="string",
                                     limit=10,
                                     offset=0
                                     )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.combined_file_details_get_v1(filter="string",
                                               limit=10,
                                               offset=0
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

response = falcon.command("combined_file_details_get_v1",
                          filter="string",
                          limit=10,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_files_upload_post_v1
Upload file for case

#### PEP8 method name
*upload_file*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/entities/files/upload/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __case_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | formData | _string_ | Case ID for the file. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | formData | _string_ | Description of the file. |
| __file__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | formData | _file_ | Local file to Upload. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.upload_file(file="path/to/file.txt",
                              case_id="CASE_ID",
                              description="File description"
                              )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_files_upload_post_v1(file="path/to/file.txt",
                                                case_id="CASE_ID",
                                                description="File description"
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

response = falcon.command("entities_files_upload_post_v1",
                          file="path/to/file.txt",
                          case_id="CASE_ID",
                          description="File description"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_file_details_patch_v1
Update file details

#### PEP8 method name
*update_file_details*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/case-files/entities/file-details/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | File details description. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | File details ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.update_file_details(id="file_id",
                                      description="Updated file description"
                                      )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_file_details_patch_v1(id="file_id",
                                                 description="Updated file description"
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
    "id": "file_id",
    "description": "Updated file description"
}


response = falcon.command("entities_file_details_patch_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_file_details_get_v1
Get file details by id

#### PEP8 method name
*get_file_details*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/case-files/entities/file-details/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_file_details(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_file_details_get_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_file_details_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_files_bulk_download_post_v1
Download multiple existing file from case as a ZIP

#### PEP8 method name
*bulk_download_files*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/entities/files/bulk-download/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/octet-stream_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ or _list of strings_ | List of files to download. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.bulk_download_files(ids=["file_id_1", "file_id_2", "file_id_3"])
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_files_bulk_download_post_v1(ids=["file_id_1", "file_id_2", "file_id_3"])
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
    "ids": ["file_id_1", "file_id_2", "file_id_3"]
}

response = falcon.command("entities_files_bulk_download_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_files_download_get_v1
Download existing file from case

#### PEP8 method name
*download_existing_files*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/case-files/entities/files/download/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/octet-stream_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Resource ID. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.download_existing_files(id="FILE_ID")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_files_download_get_v1(id="FILE_ID")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_files_download_get_v1",
                          id="FILE_ID"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_files_download_post_v1
Download existing files from case.

#### PEP8 method name
*entities_files_download_post_v1*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/entities/files/download/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/octet-stream_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![No Service Class Support](https://img.shields.io/badge/-No-red) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |

#### Usage

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_files_download_post_v1", body={})

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_files_delete_v1
Delete file details by id

#### PEP8 method name
*delete_file_details*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/case-files/entities/files/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_file_details(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_files_delete_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_files_delete_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_file_details_get_v1
Query for ids of file details

#### PEP8 method name
*query_file_detail_ids*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/case-files/queries/file-details/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 10. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_file_detail_ids(filter="string",
                                        limit=10,
                                        offset=0
                                        )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_file_details_get_v1(filter="string",
                                              limit=10,
                                              offset=0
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

response = falcon.command("queries_file_details_get_v1",
                          filter="string",
                          limit=10,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_get_rtr_file_metadata_post_v1
Get metadata for a file via RTR without retrieving it.

#### PEP8 method name
*get_rtr_file_metadata*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/entities/get-rtr-file-metadata/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __aid__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The agent ID of the host to retrieve file metadata from. |
| __file_path__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The path to the file on the host. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_rtr_file_metadata(aid="AGENT_ID",
                                        file_path="/path/to/file"
                                        )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_get_rtr_file_metadata_post_v1(aid="AGENT_ID",
                                                          file_path="/path/to/file"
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
    "aid": "AGENT_ID",
    "file_path": "/path/to/file"
}

response = falcon.command("entities_get_rtr_file_metadata_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_retrieve_rtr_file_post_v1
Retrieve a file from host using RTR and add it to a case.

#### PEP8 method name
*retrieve_rtr_file*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/entities/retrieve-rtr-file/v1`|

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __aid__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The agent ID of the host to retrieve the file from. |
| __case_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the case to add the file to. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | A description of the file being retrieved. |
| __file_path__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The path to the file on the host. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.retrieve_rtr_file(aid="AGENT_ID",
                                    case_id="CASE_ID",
                                    description="File description",
                                    file_path="/path/to/file"
                                    )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_retrieve_rtr_file_post_v1(aid="AGENT_ID",
                                                      case_id="CASE_ID",
                                                      description="File description",
                                                      file_path="/path/to/file"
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
    "aid": "AGENT_ID",
    "case_id": "CASE_ID",
    "description": "File description",
    "file_path": "/path/to/file"
}

response = falcon.command("entities_retrieve_rtr_file_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_retrieve_rtr_recent_file_post_v1
Retrieve a recently fetched RTR file and add it to a case.

#### PEP8 method name
*retrieve_rtr_recent_file*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/case-files/entities/retrieve-rtr-recent-file/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __aid__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The agent ID of the host. |
| __case_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the case to add the file to. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | A description of the file being retrieved. |
| __session_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The RTR session ID for the file retrieval. |
| __sha256__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The SHA256 hash of the file to retrieve. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.retrieve_rtr_recent_file(aid="AGENT_ID",
                                           case_id="CASE_ID",
                                           description="File description",
                                           session_id="SESSION_ID",
                                           sha256="SHA256_HASH"
                                           )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_retrieve_rtr_recent_file_post_v1(aid="AGENT_ID",
                                                             case_id="CASE_ID",
                                                             description="File description",
                                                             session_id="SESSION_ID",
                                                             sha256="SHA256_HASH"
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
    "aid": "AGENT_ID",
    "case_id": "CASE_ID",
    "description": "File description",
    "session_id": "SESSION_ID",
    "sha256": "SHA256_HASH"
}

response = falcon.command("entities_retrieve_rtr_recent_file_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### aggregates_notification_groups_post_v1
Get notification groups aggregations

#### PEP8 method name
*get_notification_groups_aggregation*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/aggregates/notification-groups/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __date_ranges__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary or list_ | Date range timeframe. |
| __field__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to retrieve. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | FQL syntax. |
| __from__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |
| __size__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to sort on. |
| __type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_notification_groups_aggregation(date_ranges=[
                                                          {
                                                              "from": "2024-01-01T00:00:00Z",
                                                              "to": "2024-12-31T23:59:59Z"
                                                          }
                                                      ],
                                                      field="status",
                                                      filter="string",
                                                      name="string",
                                                      size=0,
                                                      sort="string",
                                                      type="terms"
                                                      )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.aggregates_notification_groups_post_v1(date_ranges=[
                                                            {
                                                                "from": "2024-01-01T00:00:00Z",
                                                                "to": "2024-12-31T23:59:59Z"
                                                            }
                                                         ],
                                                         field="status",
                                                         filter="string",
                                                         name="string",
                                                         size=0,
                                                         sort="string",
                                                         type="terms"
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
    "date_ranges": [
        {
            "from": "2024-01-01T00:00:00Z",
            "to": "2024-12-31T23:59:59Z"
        }
    ],
    "field": "status",
    "filter": "string",
    "from": 0,
    "name": "string",
    "size": 0,
    "sort": "string",
    "type": "terms"
}

response = falcon.command("aggregates_notification_groups_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### aggregates_notification_groups_post_v2
Get notification groups aggregations

#### PEP8 method name
*get_notification_groups_aggregation_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/aggregates/notification-groups/v2`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __date_ranges__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary or list_ | Date range timeframe. |
| __field__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to retrieve. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | FQL syntax. |
| __from__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |
| __size__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to sort on. |
| __type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_notification_groups_aggregation_v2(date_ranges=[
                                                             {
                                                                 "from": "2024-01-01T00:00:00Z",
                                                                 "to": "2024-12-31T23:59:59Z"
                                                             }
                                                         ],
                                                         field="status",
                                                         filter="string",
                                                         name="string",
                                                         size=0,
                                                         sort="string",
                                                         type="terms"
                                                         )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.aggregates_notification_groups_post_v2(date_ranges=[
                                                             {
                                                                 "from": "2024-01-01T00:00:00Z",
                                                                 "to": "2024-12-31T23:59:59Z"
                                                             }
                                                         ],
                                                         field="status",
                                                         filter="string",
                                                         name="string",
                                                         size=0,
                                                         sort="string",
                                                         type="terms"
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
    "date_ranges": [
        {
            "from": "2024-01-01T00:00:00Z",
            "to": "2024-12-31T23:59:59Z"
        }
    ],
    "field": "status",
    "filter": "string",
    "from": 0,
    "name": "string",
    "size": 0,
    "sort": "string",
    "type": "terms"
}

response = falcon.command("aggregates_notification_groups_post_v2", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### aggregates_slas_post_v1
Get SLA aggregations

#### PEP8 method name
*get_sla_aggregations*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/aggregates/slas/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __date_ranges__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary or list_ | Date range timeframe. |
| __field__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to retrieve. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | FQL syntax. |
| __from__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |
| __size__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to sort on. |
| __type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_sla_aggregations(date_ranges=[
                                          {
                                              "from": "2024-01-01T00:00:00Z",
                                              "to": "2024-12-31T23:59:59Z"
                                          }
                                       ],
                                       field="status",
                                       filter="string",
                                       name="string",
                                       size=0,
                                       sort="string",
                                       type="terms"
                                       )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.aggregates_slas_post_v1(date_ranges=[
                                             {
                                                 "from": "2024-01-01T00:00:00Z",
                                                 "to": "2024-12-31T23:59:59Z"
                                              }
                                          ],
                                          field="status",
                                          filter="string",
                                          name="string",
                                          size=0,
                                          sort="string",
                                          type="terms"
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
    "date_ranges": [
        {
            "from": "2024-01-01T00:00:00Z",
            "to": "2024-12-31T23:59:59Z"
        }
    ],
    "field": "status",
    "filter": "string",
    "from": 0,
    "name": "string",
    "size": 0,
    "sort": "string",
    "type": "terms"
}

response = falcon.command("aggregates_slas_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### aggregates_templates_post_v1
Get templates aggregations

#### PEP8 method name
*get_template_aggregations*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/aggregates/templates/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __date_ranges__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary or list_ | Date range timeframe. |
| __field__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to retrieve. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | FQL syntax. |
| __from__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |
| __size__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to sort on. |
| __type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_template_aggregations(date_ranges=[
                                                {
                                                    "from": "2024-01-01T00:00:00Z",
                                                    "to": "2024-12-31T23:59:59Z"
                                                }
                                            ],
                                            field="status",
                                            filter="string",
                                            name="string",
                                            size=0,
                                            sort="string",
                                            type="terms"
                                            )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.aggregates_templates_post_v1(date_ranges=[
                                                  {
                                                      "from": "2024-01-01T00:00:00Z",
                                                      "to": "2024-12-31T23:59:59Z"
                                                  }
                                               ],
                                               field="status",
                                               filter="string",
                                               name="string",
                                               size=0,
                                               sort="string",
                                               type="terms"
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
    "date_ranges": [
        {
            "from": "2024-01-01T00:00:00Z",
            "to": "2024-12-31T23:59:59Z"
        }
    ],
    "field": "status",
    "filter": "string",
    "from": 0,
    "name": "string",
    "size": 0,
    "sort": "string",
    "type": "terms"
}

response = falcon.command("aggregates_templates_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### aggregates_access_tags_post_v1
Get access tag aggregates.

#### PEP8 method name
*get_access_tag_aggregations*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/aggregates/access-tags/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __date_ranges__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary or list_ | Date range timeframe. |
| __field__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to retrieve. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | FQL syntax. |
| __from__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |
| __size__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Field to sort on. |
| __type__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_access_tag_aggregations(date_ranges=[
                                                  {
                                                      "from": "2024-01-01T00:00:00Z",
                                                      "to": "2024-12-31T23:59:59Z"
                                                  }
                                              ],
                                              field="status",
                                              filter="string",
                                              name="string",
                                              size=0,
                                              sort="string",
                                              type="terms"
                                              )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.aggregates_access_tags_post_v1(date_ranges=[
                                                      {
                                                          "from": "2024-01-01T00:00:00Z",
                                                          "to": "2024-12-31T23:59:59Z"
                                                      }
                                                  ],
                                                  field="status",
                                                  filter="string",
                                                  name="string",
                                                  size=0,
                                                  sort="string",
                                                  type="terms"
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
    "date_ranges": [
        {
            "from": "2024-01-01T00:00:00Z",
            "to": "2024-12-31T23:59:59Z"
        }
    ],
    "field": "status",
    "filter": "string",
    "from": 0,
    "name": "string",
    "size": 0,
    "sort": "string",
    "type": "terms"
}

response = falcon.command("aggregates_access_tags_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_access_tags_get_v1
Get access tags.

#### PEP8 method name
*get_access_tags*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/access-tags/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_access_tags(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_access_tags_get_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_access_tags_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_get_v1
Get notification groups by ID

#### PEP8 method name
*get_notification_groups*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/notification-groups/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_notification_groups(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_notification_groups_get_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_notification_groups_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_post_v1
Create notification group

#### PEP8 method name
*create_notification_group*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/entities/notification-groups/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __channels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The notification group channel configuration parameters. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group description. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group name. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels = [
    {
        "config_id": "string",
        "config_name": "string",
        "recipients": [
            "string"
        ],
        "severity": "string",
        "type": "email"
    }
]

response = falcon.create_notification_group(channels=channels,
                                            description="string",
                                            name="string"
                                            )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels = [
    {
        "config_id": "string",
        "config_name": "string",
        "recipients": [
            "string"
        ],
        "severity": "string",
        "type": "email"
    }
]

response = falcon.entities_notification_groups_post_v1(channels=channels,
                                                       description="string",
                                                       name="string"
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
    "channels": [
        {
            "config_id": "string",
            "config_name": "string",
            "recipients": [
                "string"
            ],
            "severity": "string",
            "type": "email"
        }
    ],
    "description": "string",
    "name": "string"
}

response = falcon.command("entities_notification_groups_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_patch_v1
Update notification group

#### PEP8 method name
*update_notification_group*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/casemgmt/entities/notification-groups/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __channels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The notification group channel configuration parameters. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group description. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the notification group. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group name. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels = [
    {
        "config_id": "string",
        "config_name": "string",
        "recipients": [
            "string"
        ],
        "severity": "string",
        "type": "email"
    }
]

response = falcon.update_notification_group(channels=channels,
                                            description="string",
                                            id="string",
                                            name="string"
                                            )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )
channels = [
    {
        "config_id": "string",
        "config_name": "string",
        "recipients": [
            "string"
        ],
        "severity": "string",
        "type": "email"
    }
]

response = falcon.entities_notification_groups_patch_v1(channels=channels,
                                                        description="string",
                                                        id="string",
                                                        name="string"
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
    "channels": [
        {
        "config_id": "string",
        "config_name": "string",
        "recipients": [
            "string"
        ],
        "severity": "string",
        "type": "email"
        }
    ],
    "description": "string",
    "id": "string",
    "name": "string"
}

response = falcon.command("entities_notification_groups_patch_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_delete_v1
Delete notification groups by ID

#### PEP8 method name
*delete_notification_group*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/casemgmt/entities/notification-groups/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_notification_group(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_notification_groups_delete_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_notification_groups_delete_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_get_v2
Get notification groups by ID

#### PEP8 method name
*get_notification_groups_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/notification-groups/v2`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_notification_groups_v2(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_notification_groups_get_v2(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_notification_groups_get_v2",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_post_v2
Create notification group

#### PEP8 method name
*create_notification_group_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/entities/notification-groups/v2`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __channels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The notification group channel configuration parameters. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group description. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group name. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels = [
    {
        "config_id": "string",
        "config_name": "string",
        "params": {},
        "type": "email"
    }
]

response = falcon.create_notification_group_v2(channels=channels,
                                               description="string",
                                               name="string"
                                               )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels = [
    {
        "config_id": "string",
        "config_name": "string",
        "params": {},
        "type": "email"
    }
]

response = falcon.entities_notification_groups_post_v2(channels=channels,
                                                       description="string",
                                                       name="string"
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
    "channels": [
        {
        "config_id": "string",
        "config_name": "string",
        "params": {},
        "type": "email"
        }
    ],
    "description": "string",
    "name": "string"
}


response = falcon.command("entities_notification_groups_post_v2", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_patch_v2
Update notification group

#### PEP8 method name
*update_notification_group_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/casemgmt/entities/notification-groups/v2`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __channels__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The notification group channel configuration parameters. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group description. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Notification group name. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the notification group. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels=[
    {
        "config_id": "string",
        "config_name": "string",
        "params": {},
        "type": "email"
    }
]

response = falcon.update_notification_group_v2(channels=channels,
                                               description="string",
                                               name="string",
                                               id="string"
                                               )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

channels=[
    {
        "config_id": "string",
        "config_name": "string",
        "params": {},
        "type": "email"
    }
]

response = falcon.entities_notification_groups_patch_v2(channels=channels,
                                                        description="string",
                                                        name="string",
                                                        id="string"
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
    "channels": [
        {
        "config_id": "string",
        "config_name": "string",
        "params": {},
        "type": "email"
        }
    ],
    "description": "string",
    "name": "string",
    "id": "string"
}

response = falcon.command("entities_notification_groups_patch_v2", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_notification_groups_delete_v2
Delete notification groups by ID

#### PEP8 method name
*delete_notification_group_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/casemgmt/entities/notification-groups/v2`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_notification_group_v2(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_notification_groups_delete_v2(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_notification_groups_delete_v2",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_fields_get_v1
Get fields by ID

#### PEP8 method name
*get_fields*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/fields/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-orange?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_fields(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_fields_get_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_fields_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_slas_get_v1
Get SLAs by ID

#### PEP8 method name
*get_slas*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/slas/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-orange?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_slas(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_slas_get_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_slas_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_slas_post_v1
Create SLA

#### PEP8 method name
*create_sla*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/entities/slas/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The description of the SLA. |
| __goals__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The SLA goals. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The name of the SLA. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

goals = [
    {
        "duration_seconds": 0,
        "escalation_policy": {
            "steps": [
                {
                    "escalate_after_seconds": 0,
                    "notification_group_id": "string"
                }
            ]
        },
        "type": "string"
    }
]

response = falcon.create_sla(description="string",
                             goals=goals,
                             name="string"
                             )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

goals = [
    {
        "duration_seconds": 0,
        "escalation_policy": {
            "steps": [
                {
                    "escalate_after_seconds": 0,
                    "notification_group_id": "string"
                }
            ]
        },
        "type": "string"
    }
]

response = falcon.entities_slas_post_v1(description="string",
                                        goals=goals,
                                        name="string"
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
    "description": "string",
    "goals": [
        {
        "duration_seconds": 0,
        "escalation_policy": {
            "steps": [
            {
                "escalate_after_seconds": 0,
                "notification_group_id": "string"
            }
            ]
        },
        "type": "string"
        }
    ],
    "name": "string"
}


response = falcon.command("entities_slas_post_v1", body=body_payload)
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_slas_patch_v1
Update SLA

#### PEP8 method name
*update_sla*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/casemgmt/entities/slas/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The description of the SLA. |
| __goals__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The SLA goals. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the SLA to update. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The name of the SLA. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

goals = [
    {
        "duration_seconds": 0,
        "escalation_policy": {
            "steps": [
                {
                    "escalate_after_seconds": 0,
                    "notification_group_id": "string"
                }
            ]
        },
        "type": "string"
    }
]

response = falcon.update_sla(description="string",
                             goals=goals,
                             name="string"
                             )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

goals = [
    {
        "duration_seconds": 0,
        "escalation_policy": {
            "steps": [
                {
                    "escalate_after_seconds": 0,
                    "notification_group_id": "string"
                }
            ]
        },
        "type": "string"
    }
]

response = falcon.entities_slas_patch_v1(description="string",
                                         goals=goals,
                                         name="string"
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
    "description": "string",
    "goals": [
        {
        "duration_seconds": 0,
        "escalation_policy": {
            "steps": [
            {
                "escalate_after_seconds": 0,
                "notification_group_id": "string"
            }
            ]
        },
        "type": "string"
        }
    ],
    "name": "string"
}

response = falcon.command("entities_slas_patch_v1", body=body_payload)
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_slas_delete_v1
Delete SLAs

#### PEP8 method name
*delete_sla*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/casemgmt/entities/slas/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_sla(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_slas_delete_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_slas_delete_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_template_snapshots_get_v1
Get template snapshots

#### PEP8 method name
*get_template_snapshots*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/template-snapshots/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Snapshot IDs. |
| __template_ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Retrieves the latest snapshot for all Template IDs. |
| __versions__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ or _list of integers_ | Retrieve a specific version of the template from the parallel array template_ids. A value of zero will return the latest snapshot. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

snapshot_ids = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_template_snapshots(ids=snapshot_ids)
print(response)

template_ids = ['template1', 'template2']

response = falcon.get_template_snapshots(template_ids=template_ids)
print(response)

template_ids = ['template1', 'template2']
versions = [1, 0]

response = falcon.get_template_snapshots(template_ids=template_ids,
                                         versions=versions)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

snapshot_ids = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_template_snapshots_get_v1(ids=snapshot_ids)
print(response)

response = falcon.entities_template_snapshots_get_v1(template_ids=['template1', 'template2'])
print(response)

response = falcon.entities_template_snapshots_get_v1(template_ids=['template1', 'template2'],
                                                     versions=[1, 0])
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_template_snapshots_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )
print(response)

response = falcon.command("entities_template_snapshots_get_v1",
                          template_ids=["template1", "template2"]
                          )
print(response)

response = falcon.command("entities_template_snapshots_get_v1",
                          template_ids=["template1", "template2"],
                          versions=[1, 0]
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_templates_export_get_v1
Export templates to files in a zip archive

#### PEP8 method name
*export_templates*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/templates/export/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Template IDs. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __format__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Export file format. Valid values: `yaml`, `json`. Default: `yaml`. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

template_ids = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.export_templates(ids=template_ids, format="yaml")
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

template_ids = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_templates_export_get_v1(ids=template_ids, format="yaml")
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_templates_export_get_v1",
                          ids=["ID1", "ID2", "ID3"],
                          format="yaml"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_templates_import_post_v1
Import a template from a file

#### PEP8 method name
*import_template*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/entities/templates/import/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __file__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | formData | _file_ | Local file to import. |
| __dry_run__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | formData | _boolean_ | Run validation only. |
| __data__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | formData | _dictionary_ | Full formData payload as a dictionary. Not required when using other keywords. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.import_template(file=("template.yaml", open("template.yaml", "rb")),
                                  dry_run=False
                                  )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_templates_import_post_v1(file=("template.yaml", open("template.yaml", "rb")),
                                                    dry_run=False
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

response = falcon.command("entities_templates_import_post_v1",
                          file=("template.yaml", open("template.yaml", "rb")),
                          dry_run=False
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_templates_get_v1
Get templates by ID

#### PEP8 method name
*get_templates*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/entities/templates/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_templates(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_templates_get_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_templates_get_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_templates_post_v1
Create template

#### PEP8 method name
*create_template*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/casemgmt/entities/templates/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CfffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Template description. |
| __fields__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | Template fields configuration. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Template name. |
| __sla_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | SLA ID for the template. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

fields = [
    {
        "data_type": "string",
        "default_value": "string",
        "input_type": "string",
        "multivalued": True,
        "name": "string",
        "options": [
            {
                "value": "string"
            }
        ],
        "required": True
    }
]

response = falcon.create_template(description="string",
                                  fields=fields,
                                  name="string",
                                  sla_id="string"
                                  )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

fields = [
    {
        "data_type": "string",
        "default_value": "string",
        "input_type": "string",
        "multivalued": True,
        "name": "string",
        "options": [
            {
                "value": "string"
            }
        ],
        "required": True
    }
]

response = falcon.entities_templates_post_v1(description="string",
                                             fields=fields,
                                             name="string",
                                             sla_id="string"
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
    "description": "string",
    "fields": [
        {
        "data_type": "string",
        "default_value": "string",
        "input_type": "string",
        "multivalued": True,
        "name": "string",
        "options": [
            {
            "value": "string"
            }
        ],
        "required": True
        }
    ],
    "name": "string",
    "sla_id": "string"
}

response = falcon.command("entities_templates_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_templates_patch_v1
Update template

#### PEP8 method name
*update_template*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/casemgmt/entities/templates/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __fields__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The template fields configuration. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Template description. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the template to update. |
| __sla_id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The ID of the SLA. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | Template name. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

fields = [
    {
        "data_type": "string",
        "default_value": "string",
        "input_type": "string",
        "multivalued": True,
        "name": "string",
        "options": [
            {
                "value": "string"
            }
        ],
        "required": True
    }
]

response = falcon.update_template(description="string",
                                  fields=fields,
                                  id="string",
                                  name="string",
                                  sla_id="string"
                                  )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

fields = [
    {
        "data_type": "string",
        "default_value": "string",
        "input_type": "string",
        "multivalued": True,
        "name": "string",
        "options": [
            {
                "value": "string"
            }
        ],
        "required": True
    }
]

response = falcon.entities_templates_patch_v1(description="string",
                                              fields=fields,
                                              id="string",
                                              name="string",
                                              sla_id="string"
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
    "description": "string",
    "fields": [
        {
        "data_type": "string",
        "default_value": "string",
        "input_type": "string",
        "multivalued": True,
        "name": "string",
        "options": [
            {
            "value": "string"
            }
        ],
        "required": True
        }
    ],
    "id": "string",
    "name": "string",
    "sla_id": "string"
}
response = falcon.command("entities_templates_patch_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_templates_delete_v1
Delete templates

#### PEP8 method name
*delete_templates*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/casemgmt/entities/templates/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | Resource IDs. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_templates(ids=id_list)
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.entities_templates_delete_v1(ids=id_list)
print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

response = falcon.command("entities_templates_delete_v1",
                          ids=["ID1", "ID2", "ID3"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_access_tags_get_v1
Query access tags.

#### PEP8 method name
*query_access_tags*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/access-tags/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __after__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Pagination token. |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort expression. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_access_tags(filter="string",
                                    sort="string",
                                    limit=200,
                                    after="string"
                                    )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_access_tags_get_v1(filter="string",
                                             sort="string",
                                             limit=200,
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

response = falcon.command("queries_access_tags_get_v1",
                          filter="string",
                          sort="string",
                          limit=200,
                          after="string"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_fields_get_v1
Query fields

#### PEP8 method name
*query_fields*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/fields/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_fields(filter="string",
                               limit=200,
                               offset=0
                               )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_fields_get_v1(filter="string",
                                        limit=200,
                                        offset=0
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

response = falcon.command("queries_fields_get_v1",
                          filter="string",
                          limit=200,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_notification_groups_get_v1
Query notification groups

#### PEP8 method name
*query_notification_groups*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/notification-groups/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort expression. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_notification_groups(filter="string",
                                            sort="string",
                                            limit=200,
                                            offset=0
                                            )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_notification_groups_get_v1(filter="string",
                                                     sort="string",
                                                     limit=200,
                                                     offset=0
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

response = falcon.command("queries_notification_groups_get_v1",
                          filter="string",
                          sort="string",
                          limit=200,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_notification_groups_get_v2
Query notification groups

#### PEP8 method name
*query_notification_groups_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/notification-groups/v2`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort expression. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_notification_groups_v2(filter="string",
                                               sort="string",
                                               limit=200,
                                               offset=0
                                               )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_notification_groups_get_v2(filter="string",
                                                     sort="string",
                                                     limit=200,
                                                     offset=0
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

response = falcon.command("queries_notification_groups_get_v2",
                          filter="string",
                          sort="string",
                          limit=200,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_slas_get_v1
Query SLAs

#### PEP8 method name
*query_slas*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/slas/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort expression. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_slas(filter="string",
                             sort="string",
                             limit=200,
                             offset=0
                             )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_slas_get_v1(filter="string",
                                      sort="string",
                                      limit=200,
                                      offset=0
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

response = falcon.command("queries_slas_get_v1",
                          filter="string",
                          sort="string",
                          limit=200,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_template_snapshots_get_v1
Query template snapshots

#### PEP8 method name
*query_template_snapshots*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/template-snapshots/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_template_snapshots(filter="string",
                                           limit=200,
                                           offset=0
                                           )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_template_snapshots_get_v1(filter="string",
                                                    limit=200,
                                                    offset=0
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

response = falcon.command("queries_template_snapshots_get_v1",
                          filter="string",
                          limit=200,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_templates_get_v1
Query templates

#### PEP8 method name
*query_templates*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/casemgmt/queries/templates/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CfffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | FQL filter expression. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page size. Maximum value is 200. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | Page offset. |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort expression. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_templates(filter="string",
                                  sort="string",
                                  limit=200,
                                  offset=0
                                  )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_templates_get_v1(filter="string",
                                           sort="string",
                                           limit=200,
                                           offset=0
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

response = falcon.command("queries_templates_get_v1",
                          filter="string",
                          sort="string",
                          limit=200,
                          offset=0
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_alert_evidence_post_v1
Adds the given list of alert evidence to the specified case.

#### PEP8 method name
*add_case_alert_evidence*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cases/entities/alert-evidence/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __alerts__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The alert IDs. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The specified case ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.add_case_alert_evidence(alerts=[{"id": "string"}],
                                          id="string"
                                          )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_alert_evidence_post_v1(alerts=[{"id": "string"}],
                                                  id="string"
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
    "alerts": [
        {
        "id": "string"
        }
    ],
    "id": "string"
}

response = falcon.command("entities_alert_evidence_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_case_tags_post_v1
Adds the given list of tags to the specified case.

#### PEP8 method name
*add_case_tags*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cases/entities/case-tags/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _array of strings_ | The given list of tags. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The specified case ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.add_case_tags(id="string",
                                tags=["string"]
                                )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_case_tags_post_v1(id="string",
                                             tags=["string"]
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
    "id": "string",
    "tags": [
        "string"
    ]
}
response = falcon.command("entities_case_tags_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_case_tags_delete_v1
Removes the specified tags from the specified case.

#### PEP8 method name
*delete_case_tags*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/cases/entities/case-tags/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | The ID of the case to remove tags from. |
| __tag__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ or _list of strings_ | The tag to remove from the case. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.delete_case_tags(id="case_id_here",
                                   tag=["tag1", "tag2"]
                                   )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_case_tags_delete_v1(id="case_id_here",
                                               tag=["tag1", "tag2"]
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

response = falcon.command("entities_case_tags_delete_v1",
                          id="case_id_here",
                          tag=["tag1", "tag2"]
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_cases_put_v2
Creates the given Case

#### PEP8 method name
*create_case*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PUT](https://img.shields.io/badge/-PUT-orange) | `/cases/entities/cases/v2`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload as a dictionary. Not required if using other keywords. |
| __assigned_to_user_uuid__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | UUID of the user to assign the case to. |
| __description__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The description of the case. |
| __evidence__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | The case evidence info. |
| __name__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The name of the case. |
| __severity__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | The severity level of the case. |
| __status__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The current status of the case. |
| __tags__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of strings_ | The tags to be attached to the case. |
| __template__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | The template case to utilize. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

evidence = {
    "alerts": [
        {
            "id": "alert_id_123"
        }
    ],
    "events": [
        {
            "id": "event_id_456"
        }
    ],
    "leads": [
        {
            "id": "lead_id_789"
        }
    ]
}

response = falcon.create_case(assigned_to_user_uuid="12345678-1234-1234-1234-123456789012",
                              description="Detailed description of the case",
                              evidence=evidence,
                              name="New Security Case",
                              severity=3,
                              status="new",
                              tags=["security", "incident"],
                              template={"id": "template_id_abc"}
                              )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

evidence = {
    "alerts": [
        {
            "id": "alert_id_123"
        }
    ],
    "events": [
        {
            "id": "event_id_456"
        }
    ],
    "leads": [
        {
            "id": "lead_id_789"
        }
    ]
}

response = falcon.entities_cases_put_v2(assigned_to_user_uuid="12345678-1234-1234-1234-123456789012",
                                        description="Detailed description of the case",
                                        evidence=evidence,
                                        name="New Security Case",
                                        severity=3,
                                        status="new",
                                        tags=["security", "incident"],
                                        template={"id": "template_id_abc"}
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
    "assigned_to_user_uuid": "12345678-1234-1234-1234-123456789012",
    "description": "Detailed description of the case",
    "evidence": {
        "alerts": [
            {
                "id": "alert_id_123"
            }
        ],
        "events": [
            {
                "id": "event_id_456"
            }
        ],
        "leads": [
            {
                "id": "lead_id_789"
            }
        ]
    },
    "name": "New Security Case",
    "severity": 3,
    "status": "new",
    "tags": [
        "security",
        "incident"
    ],
    "template": {
        "id": "template_id_abc"
    }
}

response = falcon.command("entities_cases_put_v2", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_cases_post_v2
Retrieves all Cases given their IDs.

#### PEP8 method name
*get_cases*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cases/entities/cases/v2`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __ids__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string or list of strings_ | The case IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_cases(ids=["case_id_1", "case_id_2", "case_id_3"])
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_cases_post_v2(ids=["case_id_1", "case_id_2", "case_id_3"])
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
    "ids": ["case_id_1", "case_id_2", "case_id_3"]
}

response = falcon.command("entities_cases_post_v2", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_cases_patch_v2
Updates given fields on the specified case.

#### PEP8 method name
*update_case_fields*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/cases/entities/cases/v2`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload as a dictionary. Not required if using other keywords. |
| __expected_consistency_version__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | The consistency version. |
| __expected_version__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _integer_ | The version. |
| __fields__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _dictionary_ | The updated given fields for the specified case. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The specified case ID. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

fields = { 
    "assigned_to_user_uuid": "12345678-1234-1234-1234-123456789012",
    "custom_fields": [
        {
            "id": "custom_field_1",
            "values": [
                "custom_value_1",
                "custom_value_2"
            ]
        }
    ],
    "description": "Updated case description",
    "name": "Updated Case Name",
    "remove_user_assignment": false,
    "severity": 2,
    "slas_active": true,
    "status": "in_progress",
    "template": {
        "id": "template_id_abc"
    }
}

response = falcon.update_case_fields(expected_consistency_version=0,
                                     expected_version=1,
                                     fields=fields,
                                     id="case_id_here"
                                     )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

fields = { 
    "assigned_to_user_uuid": "12345678-1234-1234-1234-123456789012",
    "custom_fields": [
        {
            "id": "custom_field_1",
            "values": [
                "custom_value_1",
                "custom_value_2"
            ]
        }
    ],
    "description": "Updated case description",
    "name": "Updated Case Name",
    "remove_user_assignment": false,
    "severity": 2,
    "slas_active": true,
    "status": "in_progress",
    "template": {
        "id": "template_id_abc"
    }
}

response = falcon.entities_cases_patch_v2(expected_consistency_version=0,
                                          expected_version=1,
                                          fields=fields,
                                          id="case_id_here"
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
    "expected_consistency_version": 0,
    "expected_version": 1,
    "fields": {
        "assigned_to_user_uuid": "12345678-1234-1234-1234-123456789012",
        "custom_fields": [
            {
                "id": "custom_field_1",
                "values": [
                    "custom_value_1",
                    "custom_value_2"
                ]
            }
        ],
        "description": "Updated case description",
        "name": "Updated Case Name",
        "remove_user_assignment": false,
        "severity": 2,
        "slas_active": true,
        "status": "in_progress",
        "template": {
            "id": "template_id_abc"
        }
    },
    "id": "case_id_here"
}

response = falcon.command("entities_cases_patch_v2", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### entities_event_evidence_post_v1
Adds the given list of event evidence to the specified case.

#### PEP8 method name
*add_case_event_evidence*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/cases/entities/event-evidence/v1`|

#### Required Scope
![case-templates:write](https://img.shields.io/badge/Case_Templates-WRITE-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Required-red) | body | _dictionary_ | Full body payload in JSON format |
| __events__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _list of dictionaries_ | The event evidence field. |
| __id__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![No Uber Class Support](https://img.shields.io/badge/-No-inactive) | body | _string_ | The specified case id. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.add_case_event_evidence(events=[{"id": "string"}],
                                          id="string"
                                          )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.entities_event_evidence_post_v1(events=[{"id": "string"}],
                                                  id="string"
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
    "events": [
        {
        "id": "string"
        }
    ],
    "id": "string"
}

response = falcon.command("entities_event_evidence_post_v1", body=body_payload)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### queries_cases_get_v1
Retrieves all Cases IDs that match a given query.

#### PEP8 method name
*query_case_ids*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/cases/queries/cases/v1`|

#### Required Scope
![case-templates:read](https://img.shields.io/badge/Case_Templates-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCEB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Au2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CeffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Bukd8zzkXJbeUljIldFTstsmSHM6C81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service  |  Uber  | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Filter Cases using a query in Falcon Query Language (FQL). Filter fields can be any keyword field that is part of #domain.Case. An asterisk wildcard * includes all results. Empty value means to not filter on anything. Most commonly used filter fields that supports exact match: cid, id. Most commonly used filter fields that supports wildcard (*): assigned_to_name, assigned_to_uuid. Most commonly filter fields that supports range comparisons (>, <, >=, <=): created_timestamp, updated_timestamp. All filter fields and operations support negation (!). The full list of valid filter options is extensive. Review it in our documentation inside the Falcon console. |
| __limit__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | The maximum number of Cases to return in this response (default: 100; max: 10000). Use this parameter together with the offset parameter to manage pagination of the results. |
| __offset__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _integer_ | The first case to return, where 0 is the latest case. Use with the offset parameter to manage pagination of results. |
| __q__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Search all Case metadata for the provided string. |
| __sort__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _string_ | Sort parameter takes the form <field&#124;direction>. Direction can be either asc (ascending) or desc (descending) order. For example: status&#124;asc or status&#124;desc. The sorting fields can be any keyword field that is part of #domain.Case except for the text based fields. Most commonly used fields are status, cid, created_timestamp, updated_timestamp, assigned_to_name, assigned_to_userid, assigned_to_uuid, tags. If the fields are missing from the Cases, the service will fallback to its default ordering. |
| __parameters__ | ![Service Class Support](https://img.shields.io/badge/-Yes-green) | ![Uber Class Support](https://img.shields.io/badge/-Yes-green) | query | _dictionary_ | Full query string parameters payload in JSON format. Not required when using other keywords. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_case_ids(filter="status:'new'",
                                 limit=100,
                                 offset=0,
                                 sort="created_timestamp|desc",
                                 q="search_term"
                                 )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import CaseManagement

# Do not hardcode API credentials!
falcon = CaseManagement(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.queries_cases_get_v1(filter="status:'new'",
                                       limit=100,
                                       offset=0,
                                       sort="created_timestamp|desc",
                                       q="search_term"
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

response = falcon.command("queries_cases_get_v1",
                          filter="status:'new'",
                          limit=100,
                          offset=0,
                          sort="created_timestamp|desc",
                          q="search_term"
                          )

print(response)
```

> Back to [Table of Contents](#table-of-contents)