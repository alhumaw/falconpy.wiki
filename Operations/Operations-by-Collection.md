![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# All Operations by Service Collection

![Total Service Collections](https://img.shields.io/badge/collections-106-yellowgreen?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)
![Total Operations](https://img.shields.io/badge/operations-1364-yellowgreen?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)

# Table of Contents
| | | | |
| :--- | :--- | :--- | :--- |
| [Admission Control Policies](#admission-control-policies) | [Alerts](#alerts) | [API Integrations](#api-integrations) | [ASPM](#aspm) |
| [CAO Hunting](#cao-hunting) | [Case Management](#case-management) | [Certificate Based Exclusions](#certificate-based-exclusions) | [Cloud AWS Registration](#cloud-aws-registration) |
| [Cloud Azure Registration](#cloud-azure-registration) | [Cloud Connect AWS](#cloud-connect-aws)<BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | [Cloud GCP Registration](#cloud-gcp-registration) | [Cloud OCI Registration](#cloud-oci-registration) |
| [Cloud Policies](#cloud-policies) | [Cloud Security](#cloud-security) | [Cloud Security Assets](#cloud-security-assets) | [Cloud Security Compliance](#cloud-security-compliance) |
| [Cloud Security Detections](#cloud-security-detections) | [Cloud Snapshots](#cloud-snapshots) | [Configuration Assessment](#configuration-assessment) | [Configuration Assessment Evaluation Logic](#configuration-assessment-evaluation-logic) |
| [Container Alerts](#container-alerts) | [Container Detections](#container-detections) | [Container Image Compliance](#container-image-compliance) | [Container Images](#container-images) |
| [Container Packages](#container-packages) |
| [Container Vulnerabilities](#container-vulnerabilities) | [Content Update Policies](#content-update-policies) | [Correlation Rules](#correlation-rules) | [Correlation Rules Admin](#correlation-rules-admin) |
| [CSPM Registration](#cspm-registration) | [Custom IOA](#custom-ioa) | [Custom Storage](#custom-storage) | [D4C Registration](#d4c-registration)<BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) |
| [Data Protection Configuration](#data-protection-configuration) | [Data Scanner](#data-scanner)<BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | [Delivery Settings](#delivery-settings) | [Deployments](#deployments) |
| [Detects](#detects) | [Device Content](#device-content) | [Device Control Policies](#device-control-policies) | [Discover](#discover) |
| [Downloads](#downloads) | [Drift Indicators](#drift-indicators) | [Event Streams](#event-streams) | [Exposure Management](#exposure-management) |
| [FaaS Execution](#faas-execution) | [Falcon Complete Dashboard](#falcon-complete-dashboard) | [Falcon Container](#falcon-container) | [Falcon Intelligence Sandbox](#falcon-intelligence-sandbox) |
| [FDR](#fdr) | [FileVantage](#filevantage) | [Firewall Management](#firewall-management) | [Firewall Policies](#firewall-policies) |
| [Foundry LogScale](#foundry-logscale) | [Host Group](#host-group) | [Host Migration](#host-migration) | [Hosts](#hosts) |
| [Identity Protection](#identity-protection) | [Image Assessment Policies](#image-assessment-policies) | [Incidents](#incidents) | [Installation Tokens](#installation-tokens) |
| [Intel](#intel) | [Intelligence Feeds](#intelligence-feeds) | [Intelligence Indicator Graph](#intelligence-indicator-graph) | [IOA Exclusions](#ioa-exclusions) |
| [IOC](#ioc) | [IOCs](#iocs)<BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | [IT Automation](#it-automation) | [Kubernetes Container Compliance](#kubernetes-container-compliance) |
| [Kubernetes Protection](#kubernetes-protection) | [Maintenance Token](#maintenance-token) | [MalQuery](#malquery) | [Message Center](#message-center) |
| [ML Exclusions](#ml-exclusions) | [Mobile Enrollment](#mobile-enrollment) | [MSSP (Flight Control)](#mssp-flight-control) | [NGSIEM](#ngsiem) |
| [OAuth2](#oauth2) | [ODS (On Demand Scan)](#ods-on-demand-scan) | [Overwatch Dashboard](#overwatch-dashboard) | [Prevention Policies](#prevention-policies) |
| [Quarantine](#quarantine) | [Quick Scan](#quick-scan) | [Quick Scan Pro](#quick-scan-pro) | [Real Time Response](#real-time-response) |
| [Real Time Response Admin](#real-time-response-admin) | [Real Time Response Audit](#real-time-response-audit) | [Recon](#recon) | [Report Executions](#report-executions) |
| [Response Policies](#response-policies) | [SaaS Security](#saas-security) | [Sample Uploads](#sample-uploads) | [Scheduled Reports](#scheduled-reports) |
| [Sensor Download](#sensor-download) | [Sensor Update Policies](#sensor-update-policies) | [Sensor Usage](#sensor-usage) | [Sensor Visibility Exclusions](#sensor-visibility-exclusions) |
| [Serverless Exports](#serverless-exports) | (Serverless Vulnerabilities)(#serverless-vulnerabilities) |[Spotlight Evaluation Logic](#spotlight-evaluation-logic) | [Spotlight Vulnerabilities](#spotlight-vulnerabilities) | [Spotlight Vulnerability Metadata](#spotlight-vulnerability-metadata) |
| [Tailored Intelligence](#tailored-intelligence) | [ThreatGraph](#threatgraph) | [Unidentified Containers](#unidentified-containers) | [User Management](#user-management) |
| [Workflows](#workflows) | [Zero Trust Assessment](#zero-trust-assessment) |


## Alerts
| Operation ID | Description |
| :--- | :--- |
| <a href='Alerts#postaggregatesalertsv1' title='PostAggregatesAlertsV1'>PostAggregatesAlertsV1</a> | retrieves aggregate values for Alerts across all CIDs |
| <a href='Alerts#postaggregatesalertsv2' title='PostAggregatesAlertsV2'>PostAggregatesAlertsV2</a> | retrieves aggregate values for Alerts across all CIDs |
| <a href='Alerts#postcombinedalertsv1' title='PostCombinedAlertsV1'>PostCombinedAlertsV1</a> | Retrieves all Alerts that match a particular FQL filter. This API is intended for retrieval of large amounts of Alerts(>10k) using a pagination based on a `after` token. |
| <a href='Alerts#postentitiesalertsv1' title='PostEntitiesAlertsV1'>PostEntitiesAlertsV1</a> | retrieves all Alerts given their ids |
| <a href='Alerts#postentitiesalertsv2' title='PostEntitiesAlertsV2'>PostEntitiesAlertsV2</a> | retrieves all Alerts given their composite ids |
| <a href='Alerts#patchentitiesalertsv2' title='PatchEntitiesAlertsV2'>PatchEntitiesAlertsV2</a> | Perform actions on detections identified by detection ID(s) in request. Each action has a name and a description which describes what the action does. If a request adds and removes tag in a single request, the order of processing would be to remove tags before adding new ones in. |
| <a href='Alerts#patchentitiesalertsv3' title='PatchEntitiesAlertsV3'>PatchEntitiesAlertsV3</a> | Perform actions on detections identified by detection ID(s) in request. Each action has a name and a description which describes what the action does. If a request adds and removes tag in a single request, the order of processing would be to remove tags before adding new ones in. |
| <a href='Alerts#getqueriesalertsv1' title='GetQueriesAlertsV1'>GetQueriesAlertsV1</a> | retrieves all Alerts ids that match a given query |
| <a href='Alerts#getqueriesalertsv2' title='GetQueriesAlertsV2'>GetQueriesAlertsV2</a> | retrieves all Alerts ids that match a given query |

> Back to [Table of Contents](#table-of-contents)

## API Integrations
| Operation ID | Description |
| :--- | :--- |
| <a href='API-Integrations#getcombinedpluginconfigs' title='GetCombinedPluginConfigs'>GetCombinedPluginConfigs</a> | Queries for config resources and returns details |
| <a href='API-Integrations#executecommandproxy' title='ExecuteCommandProxy'>ExecuteCommandProxy</a> | Execute a command and proxy the response directly. |
| <a href='API-Integrations#executecommand' title='ExecuteCommand'>ExecuteCommand</a> | Execute a command. |

> Back to [Table of Contents](#table-of-contents)

## ASPM
| Operation ID | Description |
| :--- | :--- |
| <a href='ASPM#executefunctiondatacount' title='ExecuteFunctionDataCount'>ExecuteFunctionDataCount</a> | A selected list of queryLanguage count queries. |
| <a href='ASPM#executefunctionscount' title='ExecuteFunctionsCount'>ExecuteFunctionsCount</a> | A selected list of queryLanguage count queries. |
| <a href='ASPM#executefunctiondataquerycount' title='ExecuteFunctionDataQueryCount'>ExecuteFunctionDataQueryCount</a> | A selected list of queryLanguage count queries. |
| <a href='ASPM#executefunctionsquerycount' title='ExecuteFunctionsQueryCount'>ExecuteFunctionsQueryCount</a> | A selected list of queryLanguage count queries. |
| <a href='ASPM#executefunctiondata' title='ExecuteFunctionData'>ExecuteFunctionData</a> | A selected list of queryLanguage queries. |
| <a href='ASPM#executefunctionsovertime' title='ExecuteFunctionsOvertime'>ExecuteFunctionsOvertime</a> | A selected list of queryLanguage overtime queries. |
| <a href='ASPM#executefunctions' title='ExecuteFunctions'>ExecuteFunctions</a> | A selected list of queryLanguage services queries. |
| <a href='ASPM#executefunctiondataquery' title='ExecuteFunctionDataQuery'>ExecuteFunctionDataQuery</a> | A selected list of queryLanguage queries. |
| <a href='ASPM#executefunctionsqueryovertime' title='ExecuteFunctionsQueryOvertime'>ExecuteFunctionsQueryOvertime</a> | A selected list of queryLanguage overtime queries. |
| <a href='ASPM#executefunctionsquery' title='ExecuteFunctionsQuery'>ExecuteFunctionsQuery</a> | A selected list of queryLanguage services queries. |
| <a href='ASPM#getserviceartifacts' title='getServiceArtifacts'>getServiceArtifacts</a> | Retrieve service artifacts. |
| <a href='ASPM#upsertbusinessapplications' title='UpsertBusinessApplications'>UpsertBusinessApplications</a> | Create or Update Business Applications. |
| <a href='ASPM#getcloudsecurityintegrationstate' title='GetCloudSecurityIntegrationState'>GetCloudSecurityIntegrationState</a> | Get Cloud Security integration state. |
| <a href='ASPM#setcloudsecurityintegrationstate' title='SetCloudSecurityIntegrationState'>SetCloudSecurityIntegrationState</a> | Set Cloud Security integration state. |
| <a href='ASPM#getexecutornodes' title='GetExecutorNodes'>GetExecutorNodes</a> | Get all the relay nodes. |
| <a href='ASPM#updateexecutornode' title='UpdateExecutorNode'>UpdateExecutorNode</a> | Update an existing relay node. |
| <a href='ASPM#createexecutornode' title='CreateExecutorNode'>CreateExecutorNode</a> | Create a new relay node. |
| <a href='ASPM#getexecutornodesmetadata' title='GetExecutorNodesMetadata'>GetExecutorNodesMetadata</a> | Get metadata about all executor nodes. |
| <a href='ASPM#deleteexecutornode' title='DeleteExecutorNode'>DeleteExecutorNode</a> | Delete a relay node. |
| <a href='ASPM#retrieverelayinstances' title='RetrieveRelayInstances'>RetrieveRelayInstances</a> | Retrieve the relay instances in CSV format. |
| <a href='ASPM#getintegrationtasks' title='GetIntegrationTasks'>GetIntegrationTasks</a> | Get all the integration tasks. |
| <a href='ASPM#createintegrationtask' title='CreateIntegrationTask'>CreateIntegrationTask</a> | Create new integration task. |
| <a href='ASPM#getintegrationtasksmetadata' title='GetIntegrationTasksMetadata'>GetIntegrationTasksMetadata</a> | Get metadata about all integration tasks. |
| <a href='ASPM#getintegrationtasksv2' title='GetIntegrationTasksV2'>GetIntegrationTasksV2</a> | Get all the integration tasks. |
| <a href='ASPM#updateintegrationtask' title='UpdateIntegrationTask'>UpdateIntegrationTask</a> | Update an existing integration task by its ID. |
| <a href='ASPM#deleteintegrationtask' title='DeleteIntegrationTask'>DeleteIntegrationTask</a> | Delete an existing integration task by its ID. |
| <a href='ASPM#runintegrationtask' title='RunIntegrationTask'>RunIntegrationTask</a> | Run an integration task by its ID. |
| <a href='ASPM#runintegrationtaskadmin' title='RunIntegrationTaskAdmin'>RunIntegrationTaskAdmin</a> | Run an integration task by its ID with admin scope |
| <a href='ASPM#runintegrationtaskv2' title='RunIntegrationTaskV2'>RunIntegrationTaskV2</a> | Run an integration task by its ID |
| <a href='ASPM#getintegrationtypes' title='GetIntegrationTypes'>GetIntegrationTypes</a> | Get all the integration types. |
| <a href='ASPM#getintegrations' title='GetIntegrations'>GetIntegrations</a> | Get a list of all the integrations. |
| <a href='ASPM#createintegration' title='CreateIntegration'>CreateIntegration</a> | Create a new integration. |
| <a href='ASPM#getintegrationsv2' title='GetIntegrationsV2'>GetIntegrationsV2</a> | Get a list of all the integrations. |
| <a href='ASPM#updateintegration' title='UpdateIntegration'>UpdateIntegration</a> | Update an existing integration by its ID. |
| <a href='ASPM#deleteintegration' title='DeleteIntegration'>DeleteIntegration</a> | Delete an existing integration by its ID. |
| <a href='ASPM#executequery' title='ExecuteQuery'>ExecuteQuery</a> | Execute a query. The syntax used is identical to that of the query page. |
| <a href='ASPM#servicenowgetdeployments' title='ServiceNowGetDeployments'>ServiceNowGetDeployments</a> | Get ServiceNow deployments. |
| <a href='ASPM#servicenowgetservices' title='ServiceNowGetServices'>ServiceNowGetServices</a> | Get ServiceNow services. |
| <a href='ASPM#getservicescount' title='GetServicesCount'>GetServicesCount</a> | Get the total amount of existing services. |
| <a href='ASPM#getserviceviolationtypes' title='GetServiceViolationTypes'>GetServiceViolationTypes</a> | Get the different types of violation. |
| <a href='ASPM#gettags' title='GetTags'>GetTags</a> | Get all tags. |
| <a href='ASPM#upserttags' title='UpsertTags'>UpsertTags</a> | Create new or update existing tag. You can update unique tags table or regular tags table. |
| <a href='ASPM#deletetags' title='DeleteTags'>DeleteTags</a> | Remove existing tags. |
| <a href='ASPM#postgroupv2' title='PostGroupV2'>PostGroupV2</a> | Create group. |
| <a href='ASPM#deletegroup' title='DeleteGroup'>DeleteGroup</a> | Delete group. |
| <a href='ASPM#updatedefaultgroup' title='UpdateDefaultGroup'>UpdateDefaultGroup</a> | Update default group. |
| <a href='ASPM#getgroupv2' title='GetGroupV2'>GetGroupV2</a> | Get group details. |
| <a href='ASPM#updategroup' title='UpdateGroup'>UpdateGroup</a> | Update group. |
| <a href='ASPM#getgrouphierarchy' title='GetGroupHierarchy'>GetGroupHierarchy</a> | Get group hierarchy. |
| <a href='ASPM#getgroupsv2' title='GetGroupsV2'>GetGroupsV2</a> | Get groups V2. |
| <a href='ASPM#getusersv2' title='GetUsersV2'>GetUsersV2</a> | List users. |

> Back to [Table of Contents](#table-of-contents)

## Admission Control Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Admission-Control-Policies#admission_control_get_policies' title='admission_control_get_policies'>admission_control_get_policies</a> | Get admission control policies. |
| <a href='Admission-Control-Policies#admission_control_create_policy' title='admission_control_create_policy'>admission_control_create_policy</a> | Create an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_update_policy' title='admission_control_update_policy'>admission_control_update_policy</a> | Update an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_delete_policies' title='admission_control_delete_policies'>admission_control_delete_policies</a> | Delete an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_add_host_groups' title='admission_control_add_host_groups'>admission_control_add_host_groups</a> | Add one or more host groups to an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_remove_host_groups' title='admission_control_remove_host_groups'>admission_control_remove_host_groups</a> | Remove one or more host groups from an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_update_policy_precedence' title='admission_control_update_policy_precedence'>admission_control_update_policy_precedence</a> | Update admission control policy precedence. |
| <a href='Admission-Control-Policies#admission_control_add_rule_group_custom_rule' title='admission_control_add_rule_group_custom_rule'>admission_control_add_rule_group_custom_rule</a> | Add one or more custom Rego rules to a rule group in an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_remove_rule_group_custom_rule' title='admission_control_remove_rule_group_custom_rule'>admission_control_remove_rule_group_custom_rule</a> | Delete one or more custom Rego rules from all rule groups in an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_set_rule_group_precedence' title='admission_control_set_rule_group_precedence'>admission_control_set_rule_group_precedence</a> | Change precedence of rule groups within an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_replace_rule_group_selectors' title='admission_control_replace_rule_group_selectors'>admission_control_replace_rule_group_selectors</a> | Replace labels and/or namespaces of a rule group within an admission control policy. |
| <a href='Admission-Control-Policies#admission_control_create_rule_groups' title='admission_control_create_rule_groups'>admission_control_create_rule_groups</a> | Create one or more rule groups and add them to an existing admission control policy. |
| <a href='Admission-Control-Policies#admission_control_update_rule_groups' title='admission_control_update_rule_groups'>admission_control_update_rule_groups</a> | Update a rule group. |
| <a href='Admission-Control-Policies#admission_control_delete_rule_groups' title='admission_control_delete_rule_groups'>admission_control_delete_rule_groups</a> | Delete rule groups. |
| <a href='Admission-Control-Policies#admission_control_query_policies' title='admission_control_query_policies'>admission_control_query_policies</a> | Search admission control policies. |

> Back to [Table of Contents](#table-of-contents)

## CAO Hunting
| Operation ID | Description |
| :--- | :--- |
| <a href='CAO-Hunting#aggregatehuntingguides' title='AggregateHuntingGuides'>AggregateHuntingGuides</a> | Aggregate hunting guides. |
| <a href='CAO-Hunting#aggregateintelligencequeries' title='AggregateIntelligenceQueries'>AggregateIntelligenceQueries</a> | Aggregate intelligence queries. |
| <a href='CAO-Hunting#getarchiveexport' title='GetArchiveExport'>GetArchiveExport</a> | Creates an Archive Export. |
| <a href='CAO-Hunting#gethuntingguides' title='GetHuntingGuides'>GetHuntingGuides</a> | Retrieves a list of hunting guides. |
| <a href='CAO-Hunting#getintelligencequeries' title='GetIntelligenceQueries'>GetIntelligenceQueries</a> | Retrieves a list of Intelligence queries. |
| <a href='CAO-Hunting#searchhuntingguides' title='SearchHuntingGuides'>SearchHuntingGuides</a> | Search hunting guides that match the provided conditions. |
| <a href='CAO-Hunting#searchintelligencequeries' title='SearchIntelligenceQueries'>SearchIntelligenceQueries</a> | Search intelligence queries that match the provided conditions. |

> Back to [Table of Contents](#table-of-contents)

## Case Management
| Operation ID | Description |
| :--- | :--- |
| <a href='Case-Management#aggregates_file_details_post_v1' title='aggregates_file_details_post_v1'>aggregates_file_details_post_v1</a> | Get file details aggregates as specified via json in the request body. |
| <a href='Case-Management#combined_file_details_get_v1' title='combined_file_details_get_v1'>combined_file_details_get_v1</a> | Query file details. |
| <a href='Case-Management#entities_file_details_get_v1' title='entities_file_details_get_v1'>entities_file_details_get_v1</a> | Get file details by id. |
| <a href='Case-Management#entities_file_details_patch_v1' title='entities_file_details_patch_v1'>entities_file_details_patch_v1</a> | Update file details. |
| <a href='Case-Management#entities_files_bulk_download_post_v1' title='entities_files_bulk_download_post_v1'>entities_files_bulk_download_post_v1</a> | Download multiple existing file from case as a ZIP. |
| <a href='Case-Management#entities_files_download_get_v1' title='entities_files_download_get_v1'>entities_files_download_get_v1</a> | Download existing file from case. |
| <a href='Case-Management#entities_files_upload_post_v1' title='entities_files_upload_post_v1'>entities_files_upload_post_v1</a> | Upload file for case. |
| <a href='Case-Management#entities_files_delete_v1' title='entities_files_delete_v1'>entities_files_delete_v1</a> | Delete file details by id. |
| <a href='Case-Management#queries_file_details_get_v1' title='queries_file_details_get_v1'>queries_file_details_get_v1</a> | Query for ids of file details. |
| <a href='Case-Management#aggregates_notification_groups_post_v1' title='aggregates_notification_groups_post_v1'>aggregates_notification_groups_post_v1</a> | Get notification groups aggregations. |
| <a href='Case-Management#aggregates_notification_groups_post_v2' title='aggregates_notification_groups_post_v2'>aggregates_notification_groups_post_v2</a> | Get notification groups aggregations. |
| <a href='Case-Management#aggregates_slas_post_v1' title='aggregates_slas_post_v1'>aggregates_slas_post_v1</a> | Get SLA aggregations. |
| <a href='Case-Management#aggregates_templates_post_v1' title='aggregates_templates_post_v1'>aggregates_templates_post_v1</a> | Get templates aggregations. |
| <a href='Case-Management#entities_fields_get_v1' title='entities_fields_get_v1'>entities_fields_get_v1</a> | Get fields by ID. |
| <a href='Case-Management#entities_notification_groups_get_v1' title='entities_notification_groups_get_v1'>entities_notification_groups_get_v1</a> | Get notification groups by ID. |
| <a href='Case-Management#entities_notification_groups_post_v1' title='entities_notification_groups_post_v1'>entities_notification_groups_post_v1</a> | Create notification group. |
| <a href='Case-Management#entities_notification_groups_patch_v1' title='entities_notification_groups_patch_v1'>entities_notification_groups_patch_v1</a> | Update notification group. |
| <a href='Case-Management#entities_notification_groups_delete_v1' title='entities_notification_groups_delete_v1'>entities_notification_groups_delete_v1</a> | Delete notification groups by ID. |
| <a href='Case-Management#entities_notification_groups_get_v2' title='entities_notification_groups_get_v2'>entities_notification_groups_get_v2</a> | Get notification groups by ID. |
| <a href='Case-Management#entities_notification_groups_post_v2' title='entities_notification_groups_post_v2'>entities_notification_groups_post_v2</a> | Create notification group. |
| <a href='Case-Management#entities_notification_groups_patch_v2' title='entities_notification_groups_patch_v2'>entities_notification_groups_patch_v2</a> | Update notification group. |
| <a href='Case-Management#entities_notification_groups_delete_v2' title='entities_notification_groups_delete_v2'>entities_notification_groups_delete_v2</a> | Delete notification groups by ID. |
| <a href='Case-Management#entities_slas_get_v1' title='entities_slas_get_v1'>entities_slas_get_v1</a> | Get SLAs by ID. |
| <a href='Case-Management#entities_slas_post_v1' title='entities_slas_post_v1'>entities_slas_post_v1</a> | Create SLA. |
| <a href='Case-Management#entities_slas_patch_v1' title='entities_slas_patch_v1'>entities_slas_patch_v1</a> | Update SLA. |
| <a href='Case-Management#entities_slas_delete_v1' title='entities_slas_delete_v1'>entities_slas_delete_v1</a> | Delete SLAs. |
| <a href='Case-Management#entities_template_snapshots_get_v1' title='entities_template_snapshots_get_v1'>entities_template_snapshots_get_v1</a> | Get template snapshots. |
| <a href='Case-Management#entities_templates_export_get_v1' title='entities_templates_export_get_v1'>entities_templates_export_get_v1</a> | Export templates to files in a zip archive. |
| <a href='Case-Management#entities_templates_import_post_v1' title='entities_templates_import_post_v1'>entities_templates_import_post_v1</a> | Import a template from a file. |
| <a href='Case-Management#entities_templates_get_v1' title='entities_templates_get_v1'>entities_templates_get_v1</a> | Get templates by ID. |
| <a href='Case-Management#entities_templates_post_v1' title='entities_templates_post_v1'>entities_templates_post_v1</a> | Create template. |
| <a href='Case-Management#entities_templates_patch_v1' title='entities_templates_patch_v1'>entities_templates_patch_v1</a> | Update template. |
| <a href='Case-Management#entities_templates_delete_v1' title='entities_templates_delete_v1'>entities_templates_delete_v1</a> | Delete templates. |
| <a href='Case-Management#queries_fields_get_v1' title='queries_fields_get_v1'>queries_fields_get_v1</a> | Query fields. |
| <a href='Case-Management#queries_notification_groups_get_v1' title='queries_notification_groups_get_v1'>queries_notification_groups_get_v1</a> | Query notification groups. |
| <a href='Case-Management#queries_notification_groups_get_v2' title='queries_notification_groups_get_v2'>queries_notification_groups_get_v2</a> | Query notification groups. |
| <a href='Case-Management#queries_slas_get_v1' title='queries_slas_get_v1'>queries_slas_get_v1</a> | Query SLAs. |
| <a href='Case-Management#queries_template_snapshots_get_v1' title='queries_template_snapshots_get_v1'>queries_template_snapshots_get_v1</a> | Query template snapshots. |
| <a href='Case-Management#queries_templates_get_v1' title='queries_templates_get_v1'>queries_templates_get_v1</a> | Query templates. |
| <a href='Case-Management#entities_alert_evidence_post_v1' title='entities_alert_evidence_post_v1'>entities_alert_evidence_post_v1</a> | Adds the given list of alert evidence to the specified case. |
| <a href='Case-Management#entities_case_tags_post_v1' title='entities_case_tags_post_v1'>entities_case_tags_post_v1</a> | Adds the given list of tags to the specified case. |
| <a href='Case-Management#entities_case_tags_delete_v1' title='entities_case_tags_delete_v1'>entities_case_tags_delete_v1</a> | Removes the specified tags from the specified case. |
| <a href='Case-Management#entities_cases_put_v2' title='entities_cases_put_v2'>entities_cases_put_v2</a> | Creates the given Case. |
| <a href='Case-Management#entities_cases_post_v2' title='entities_cases_post_v2'>entities_cases_post_v2</a> | Retrieves all Cases given their IDs. |
| <a href='Case-Management#entities_cases_patch_v2' title='entities_cases_patch_v2'>entities_cases_patch_v2</a> | Updates given fields on the specified case. |
| <a href='Case-Management#entities_event_evidence_post_v1' title='entities_event_evidence_post_v1'>entities_event_evidence_post_v1</a> | Adds the given list of event evidence to the specified case. |
| <a href='Case-Management#queries_cases_get_v1' title='queries_cases_get_v1'>queries_cases_get_v1</a> | Retrieves all Cases IDs that match a given query. |
| <a href='Case-Management#aggregates_access_tags_post_v1' title='aggregates_access_tags_post_v1'>aggregates_access_tags_post_v1</a> | Get access tag aggregates. |
| <a href='Case-Management#entities_access_tags_get_v1' title='entities_access_tags_get_v1'>entities_access_tags_get_v1</a> | Get access tags. |
| <a href='Case-Management#queries_access_tags_get_v1' title='queries_access_tags_get_v1'>queries_access_tags_get_v1</a> | Query access tags. |
| <a href='Case-Management#entities_get_rtr_file_metadata_post_v1' title='entities_get_rtr_file_metadata_post_v1'>entities_get_rtr_file_metadata_post_v1</a> | Get metadata for a file via RTR without retrieving it. |
| <a href='Case-Management#entities_retrieve_rtr_file_post_v1' title='entities_retrieve_rtr_file_post_v1'>entities_retrieve_rtr_file_post_v1</a> | Retrieve a file from host using RTR and add it to a case. |
| <a href='Case-Management#entities_retrieve_rtr_recent_file_post_v1' title='entities_retrieve_rtr_recent_file_post_v1'>entities_retrieve_rtr_recent_file_post_v1</a> | Retrieve a recently fetched RTR file and add it to a case. |

> Back to [Table of Contents](#table-of-contents)

## Certificate Based Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='Certificate-Based-Exclusions#cb_exclusions_get_v1' title='cb_exclusions_get_v1'>cb_exclusions_get_v1</a> | Find all exclusion IDs matching the query with filter |
| <a href='Certificate-Based-Exclusions#cb_exclusions_create_v1' title='cb_exclusions_create_v1'>cb_exclusions_create_v1</a> | Create new Certificate Based Exclusions. |
| <a href='Certificate-Based-Exclusions#cb_exclusions_delete_v1' title='cb_exclusions_delete_v1'>cb_exclusions_delete_v1</a> | Delete the exclusions by id |
| <a href='Certificate-Based-Exclusions#cb_exclusions_update_v1' title='cb_exclusions_update_v1'>cb_exclusions_update_v1</a> | Updates existing Certificate Based Exclusions |
| <a href='Certificate-Based-Exclusions#certificates_get_v1' title='certificates_get_v1'>certificates_get_v1</a> | Retrieves certificate signing information for a file |
| <a href='Certificate-Based-Exclusions#cb_exclusions_query_v1' title='cb_exclusions_query_v1'>cb_exclusions_query_v1</a> | Search for cert-based exclusions. |

> Back to [Table of Contents](#table-of-contents)

## Cloud AWS Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_get_accounts' title='cloud_registration_aws_get_accounts'>cloud_registration_aws_get_accounts</a> | Retrieve existing AWS accounts by account IDs. |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_create_account' title='cloud_registration_aws_create_account'>cloud_registration_aws_create_account</a> | Creates a new account in our system for a customer. |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_delete_account' title='cloud_registration_aws_delete_account'>cloud_registration_aws_delete_account</a> | Deletes an existing AWS account or organization in our system. |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_update_account' title='cloud_registration_aws_update_account'>cloud_registration_aws_update_account</a> | Patches a existing account in our system for a customer. |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_query_accounts' title='cloud_registration_aws_query_accounts'>cloud_registration_aws_query_accounts</a> | Retrieve existing AWS accounts by account IDs. |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_trigger_health_check' title='cloud_registration_aws_trigger_health_check'>cloud_registration_aws_trigger_health_check</a> | Trigger a health check for AWS accounts. |
| <a href='Cloud-AWS-Registration#cloud_registration_aws_validate_accounts' title='cloud_registration_aws_validate_accounts'>cloud_registration_aws_validate_accounts</a> | Validate AWS account configuration. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Azure Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_get_registration' title='cloud_registration_azure_get_registration'>cloud_registration_azure_get_registration</a> | Retrieve existing Azure registration for a tenant. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_create_registration' title='cloud_registration_azure_create_registration'>cloud_registration_azure_create_registration</a> | Create an Azure registration for a tenant. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_update_registration' title='cloud_registration_azure_update_registration'>cloud_registration_azure_update_registration</a> | Update an existing Azure registration for a tenant. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_delete_registration' title='cloud_registration_azure_delete_registration'>cloud_registration_azure_delete_registration</a> | Deletes existing Azure registrations. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_download_azure_script' title='cloud_registration_azure_download_azure_script'>cloud_registration_azure_download_azure_script</a> | Download Azure deployment script. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_download_script' title='cloud_registration_azure_download_script'>cloud_registration_azure_download_script</a> | Retrieve script to create resources. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_trigger_health_check' title='cloud_registration_azure_trigger_health_check'>cloud_registration_azure_trigger_health_check</a> | Trigger a health check for Azure accounts. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_delete_legacy_subscription' title='cloud_registration_azure_delete_legacy_subscription'>cloud_registration_azure_delete_legacy_subscription</a> | Delete legacy Azure subscriptions. |
| <a href='Cloud-Azure-Registration#cloud_registration_azure_validate_registration' title='cloud_registration_azure_validate_registration'>cloud_registration_azure_validate_registration</a> | Validate Azure registration configuration. |

> Back to [Table of Contents](#table-of-contents)

## Cloud GCP Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_get_registration' title='cloud_registration_gcp_get_registration'>cloud_registration_gcp_get_registration</a> | Retrieve existing GCP registration for a project. |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_create_registration' title='cloud_registration_gcp_create_registration'>cloud_registration_gcp_create_registration</a> | Create a GCP registration for a project. |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_put_registration' title='cloud_registration_gcp_put_registration'>cloud_registration_gcp_put_registration</a> | Replace an existing GCP registration for a project. |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_update_registration' title='cloud_registration_gcp_update_registration'>cloud_registration_gcp_update_registration</a> | Update an existing GCP registration for a project. |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_delete_registration' title='cloud_registration_gcp_delete_registration'>cloud_registration_gcp_delete_registration</a> | Delete existing GCP registrations. |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_trigger_health_check' title='cloud_registration_gcp_trigger_health_check'>cloud_registration_gcp_trigger_health_check</a> | Trigger a health check for GCP accounts. |
| <a href='Cloud-GCP-Registration#cloud_registration_gcp_get_entities' title='cloud_registration_gcp_get_entities'>cloud_registration_gcp_get_entities</a> | Retrieve all GCP entities grouped by type with support for FQL filtering, sorting, and pagination. |

> Back to [Table of Contents](#table-of-contents)

## Cloud OCI Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_get_account' title='cloud_security_registration_oci_get_account'>cloud_security_registration_oci_get_account</a> | Retrieve a list of OCI tenancies with support for FQL filtering, sorting, and pagination. |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_rotate_key' title='cloud_security_registration_oci_rotate_key'>cloud_security_registration_oci_rotate_key</a> | Refresh key for the OCI Tenancy. |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_validate_tenancy' title='cloud_security_registration_oci_validate_tenancy'>cloud_security_registration_oci_validate_tenancy</a> | Validate the OCI account in CSPM for a provided CID. For internal clients only. |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_create_account' title='cloud_security_registration_oci_create_account'>cloud_security_registration_oci_create_account</a> | Create OCI tenancy account in CSPM. |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_delete_account' title='cloud_security_registration_oci_delete_account'>cloud_security_registration_oci_delete_account</a> | Delete an existing OCI tenancy in CSPM. |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_update_account' title='cloud_security_registration_oci_update_account'>cloud_security_registration_oci_update_account</a> | Update an existing OCI account. |
| <a href='Cloud-OCI-Registration#cloud_security_registration_oci_download_script' title='cloud_security_registration_oci_download_script'>cloud_security_registration_oci_download_script</a> | Retrieve script to create resources in tenancy OCID. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Policies#replacecontrolrules' title='ReplaceControlRules'>ReplaceControlRules</a> | Assign rules to a compliance control (full replace). |
| <a href='Cloud-Policies#getcompliancecontrols' title='GetComplianceControls'>GetComplianceControls</a> | Get compliance controls by ID. |
| <a href='Cloud-Policies#createcompliancecontrol' title='CreateComplianceControl'>CreateComplianceControl</a> | Create a new custom compliance control. |
| <a href='Cloud-Policies#updatecompliancecontrol' title='UpdateComplianceControl'>UpdateComplianceControl</a> | Update a custom compliance control. |
| <a href='Cloud-Policies#deletecompliancecontrol' title='DeleteComplianceControl'>DeleteComplianceControl</a> | Delete custom compliance controls. |
| <a href='Cloud-Policies#renamesectioncomplianceframework' title='RenameSectionComplianceFramework'>RenameSectionComplianceFramework</a> | Rename a section in a custom compliance framework. |
| <a href='Cloud-Policies#getcomplianceframeworks' title='GetComplianceFrameworks'>GetComplianceFrameworks</a> | Get compliance frameworks by ID. |
| <a href='Cloud-Policies#createcomplianceframework' title='CreateComplianceFramework'>CreateComplianceFramework</a> | Create a new custom compliance framework. |
| <a href='Cloud-Policies#updatecomplianceframework' title='UpdateComplianceFramework'>UpdateComplianceFramework</a> | Update a custom compliance framework. |
| <a href='Cloud-Policies#deletecomplianceframework' title='DeleteComplianceFramework'>DeleteComplianceFramework</a> | Delete a custom compliance framework and all associated controls and rule assignments. |
| <a href='Cloud-Policies#getevaluationresult' title='GetEvaluationResult'>GetEvaluationResult</a> | Get evaluation results based on the provided rule. |
| <a href='Cloud-Policies#getruleoverride' title='GetRuleOverride'>GetRuleOverride</a> | Get a rule override. |
| <a href='Cloud-Policies#createruleoverride' title='CreateRuleOverride'>CreateRuleOverride</a> | Create a new rule override. |
| <a href='Cloud-Policies#updateruleoverride' title='UpdateRuleOverride'>UpdateRuleOverride</a> | Update a rule override. |
| <a href='Cloud-Policies#deleteruleoverride' title='DeleteRuleOverride'>DeleteRuleOverride</a> | Delete a rule override. |
| <a href='Cloud-Policies#getrule' title='GetRule'>GetRule</a> | Get a rule by id. |
| <a href='Cloud-Policies#createrule' title='CreateRule'>CreateRule</a> | Create a new rule. |
| <a href='Cloud-Policies#updaterule' title='UpdateRule'>UpdateRule</a> | Update a rule. |
| <a href='Cloud-Policies#deleterulemixin0' title='DeleteRuleMixin0'>DeleteRuleMixin0</a> | Delete a rule. |
| <a href='Cloud-Policies#querycompliancecontrols' title='QueryComplianceControls'>QueryComplianceControls</a> | Query for compliance controls by various parameters. |
| <a href='Cloud-Policies#querycomplianceframeworks' title='QueryComplianceFrameworks'>QueryComplianceFrameworks</a> | Query for compliance frameworks by various parameters. |
| <a href='Cloud-Policies#queryrule' title='QueryRule'>QueryRule</a> | Query for rules by various parameters. |
| <a href='Cloud-Policies#getruleinputschema' title='GetRuleInputSchema'>GetRuleInputSchema</a> | Get rule input schema for given resource type. |
| <a href='Cloud-Policies#getenrichedasset' title='GetEnrichedAsset'>GetEnrichedAsset</a> | Get enriched assets that combine a primary resource with all its related resources. |
| <a href='Cloud-Policies#getsuppressionrules' title='GetSuppressionRules'>GetSuppressionRules</a> | Get Suppression Rules by ID. |
| <a href='Cloud-Policies#createsuppressionrule' title='CreateSuppressionRule'>CreateSuppressionRule</a> | Create a new suppression rule. |
| <a href='Cloud-Policies#updatesuppressionrule' title='UpdateSuppressionRule'>UpdateSuppressionRule</a> | Update a suppression rule. |
| <a href='Cloud-Policies#deletesuppressionrules' title='DeleteSuppressionRules'>DeleteSuppressionRules</a> | Delete Suppression Rules by ID. |
| <a href='Cloud-Policies#querysuppressionrules' title='QuerySuppressionRules'>QuerySuppressionRules</a> | Query suppression rules with filtering, sorting and pagination. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Connect AWS
> ![Deprecated](https://img.shields.io/badge/-deprecated-red)
> This service collection has been deprecated.

| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Connect-AWS#queryawsaccounts' title='QueryAWSAccounts'>QueryAWSAccounts</a> | Search for provisioned AWS Accounts by providing a FQL filter and paging details. Returns a set of AWS accounts which match the filter criteria |
| <a href='Cloud-Connect-AWS#getawssettings' title='GetAWSSettings'>GetAWSSettings</a> | Retrieve a set of Global Settings which are applicable to all provisioned AWS accounts |
| <a href='Cloud-Connect-AWS#getawsaccounts' title='GetAWSAccounts'>GetAWSAccounts</a> | Retrieve a set of AWS Accounts by specifying their IDs |
| <a href='Cloud-Connect-AWS#provisionawsaccounts' title='ProvisionAWSAccounts'>ProvisionAWSAccounts</a> | Provision AWS Accounts by specifying details about the accounts to provision |
| <a href='Cloud-Connect-AWS#deleteawsaccounts' title='DeleteAWSAccounts'>DeleteAWSAccounts</a> | Delete a set of AWS Accounts by specifying their IDs |
| <a href='Cloud-Connect-AWS#updateawsaccounts' title='UpdateAWSAccounts'>UpdateAWSAccounts</a> | Update AWS Accounts by specifying the ID of the account and details to update |
| <a href='Cloud-Connect-AWS#createorupdateawssettings' title='CreateOrUpdateAWSSettings'>CreateOrUpdateAWSSettings</a> | Create or update Global Settings which are applicable to all provisioned AWS accounts |
| <a href='Cloud-Connect-AWS#verifyawsaccountaccess' title='VerifyAWSAccountAccess'>VerifyAWSAccountAccess</a> | Performs an Access Verification check on the specified AWS Account IDs |
| <a href='Cloud-Connect-AWS#queryawsaccountsforids' title='QueryAWSAccountsForIDs'>QueryAWSAccountsForIDs</a> | Search for provisioned AWS Accounts by providing a FQL filter and paging details. Returns a set of AWS account IDs which match the filter criteria |

> Back to [Table of Contents](#table-of-contents)

## Cloud Security
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Security#combined_cloud_risks' title='combined_cloud_risks'>combined_cloud_risks</a> | Get cloud risks with full details based on filters and sort criteria. |
| <a href='Cloud-Security#listcloudgroupsexternal' title='ListCloudGroupsExternal'>ListCloudGroupsExternal</a> | Query Cloud Groups and return entities with full details. |
| <a href='Cloud-Security#listcloudgroupsbyidexternal' title='ListCloudGroupsByIDExternal'>ListCloudGroupsByIDExternal</a> | Retrieve Cloud Groups by their UUIDs. |
| <a href='Cloud-Security#createcloudgroupexternal' title='CreateCloudGroupExternal'>CreateCloudGroupExternal</a> | Create a new Cloud Group with specified properties and selectors. |
| <a href='Cloud-Security#updatecloudgroupexternal' title='UpdateCloudGroupExternal'>UpdateCloudGroupExternal</a> | Update an existing Cloud Group's properties. |
| <a href='Cloud-Security#deletecloudgroupsexternal' title='DeleteCloudGroupsExternal'>DeleteCloudGroupsExternal</a> | Delete Cloud Groups in batch by their UUIDs. |
| <a href='Cloud-Security#listcloudgroupidsexternal' title='ListCloudGroupIDsExternal'>ListCloudGroupIDsExternal</a> | Query Cloud Groups and return only their IDs. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Security Assets
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Security-Assets#cloud_security_assets_combined_application_findings' title='cloud_security_assets_combined_application_findings'>cloud_security_assets_combined_application_findings</a> | Get findings for an application resource with pagination. |
| <a href='Cloud-Security-Assets#cloud_security_assets_combined_compliance_by_account' title='cloud_security_assets_combined_compliance_by_account'>cloud_security_assets_combined_compliance_by_account</a> | Gets combined compliance data aggregated by account and region. Results can be filtered and sorted. |
| <a href='#cloud_security_assets_entities_get' title='cloud_security_assets_entities_get'>cloud_security_assets_entities_get</a> | Gets raw resources based on the provided IDs param.  Maximum of 100 resources can be requested with this method.  Use POST method with same path if more are required. |
| <a href='#cloud_security_assets_queries' title='cloud_security_assets_queries'>cloud_security_assets_queries</a> | Gets a list of resource IDs for the given parameters, filters and sort criteria. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Security Compliance
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Security-Compliance#cloud_compliance_framework_posture_summaries' title='cloud_compliance_framework_posture_summaries'>cloud_compliance_framework_posture_summaries</a> | Get cloud compliance framework posture summaries. |
| <a href='Cloud-Security-Compliance#cloud_compliance_rule_posture_summaries' title='cloud_compliance_rule_posture_summaries'>cloud_compliance_rule_posture_summaries</a> | Get cloud compliance rule posture summaries. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Security Detections
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Security-Detections#cspm_evaluations_iom_entities' title='cspm_evaluations_iom_entities'>cspm_evaluations_iom_entities</a> | Get CSPM evaluation IOM entities. |
| <a href='Cloud-Security-Detections#cspm_evaluations_iom_queries' title='cspm_evaluations_iom_queries'>cspm_evaluations_iom_queries</a> | Query CSPM evaluation IOMs. |
| <a href='Cloud-Security-Detections#cspm_evaluations_combined_iom_by_rule' title='cspm_evaluations_combined_iom_by_rule'>cspm_evaluations_combined_iom_by_rule</a> | Return IOMs grouped by rule. |

> Back to [Table of Contents](#table-of-contents)

## Cloud Snapshots
| Operation ID | Description |
| :--- | :--- |
| <a href='Cloud-Snapshots#combineddetections' title='CombinedDetections'>CombinedDetections</a> | Search IaC Detections using a query in Falcon Query Language. |
| <a href='Cloud-Snapshots#getcredentials' title='GetCredentials'>GetCredentials</a> | Retrieve the registry credentials. |
| <a href='Cloud-Snapshots#getcredentialsiac' title='GetCredentialsIAC'>GetCredentialsIAC</a> | Retrieve the registry credentials (external endpoint). |
| <a href='Cloud-Snapshots#createdeploymententity' title='CreateDeploymentEntity'>CreateDeploymentEntity</a> | Launch a snapshot scan for a given cloud asset. |
| <a href='Cloud-Snapshots#readdeploymentscombined' title='ReadDeploymentsCombined'>ReadDeploymentsCombined</a> | Search for snapshot jobs identified by the provided filter. |
| <a href='Cloud-Snapshots#readdeploymentsentities' title='ReadDeploymentsEntities'>ReadDeploymentsEntities</a> | Retrieve snapshot jobs identified by the provided IDs. |
| <a href='Cloud-Snapshots#registercspmsnapshotaccount' title='RegisterCspmSnapshotAccount'>RegisterCspmSnapshotAccount</a> | Register an account for snapshot scanning. |
| <a href='Cloud-Snapshots#getscanreport' title='GetScanReport'>GetScanReport</a> | Retrieve the scan report for an instance. |

> Back to [Table of Contents](#table-of-contents)

## Configuration Assessment
| Operation ID | Description |
| :--- | :--- |
| <a href='Configuration-Assessment#getcombinedassessmentsquery' title='getCombinedAssessmentsQuery'>getCombinedAssessmentsQuery</a> | Search for assessments in your environment by providing an FQL filter and paging details. Returns a set of HostFinding entities which match the filter criteria |
| <a href='Configuration-Assessment#getruledetails' title='getRuleDetails'>getRuleDetails</a> | Get rules details for provided one or more rule IDs |

> Back to [Table of Contents](#table-of-contents)

## Configuration Assessment Evaluation Logic
| Operation ID | Description |
| :--- | :--- |
| <a href='Configuration-Assessment-Evaluation-Logic#getevaluationlogicmixin0' title='getEvaluationLogicMixin0'>getEvaluationLogicMixin0</a> | Get details on evaluation logic items by providing one or more finding IDs. |

> Back to [Table of Contents](#table-of-contents)

## Container Alerts
| Operation ID | Description |
| :--- | :--- |
| <a href='Container-Alerts#readcontaineralertscountbyseverity' title='ReadContainerAlertsCountBySeverity'>ReadContainerAlertsCountBySeverity</a> | Get Container Alerts by severity |
| <a href='Container-Alerts#readcontaineralertscount' title='ReadContainerAlertsCount'>ReadContainerAlertsCount</a> | Search Container Alerts by the provided search criteria |
| <a href='Container-Alerts#searchandreadcontaineralerts' title='SearchAndReadContainerAlerts'>SearchAndReadContainerAlerts</a> | Search Container Alerts by the provided search criteria |

> Back to [Table of Contents](#table-of-contents)

## Container Detections
| Operation ID | Description |
| :--- | :--- |
| <a href='Container-Detections#getruntimedetectionscombinedv2' title='GetRuntimeDetectionsCombinedV2'>GetRuntimeDetectionsCombinedV2</a> | Retrieve image assessment detections identified by the provided filter criteria. |
| <a href='Container-Detections#readdetectionscountbyseverity' title='ReadDetectionsCountBySeverity'>ReadDetectionsCountBySeverity</a> | Aggregate counts of detections by severity |
| <a href='Container-Detections#readdetectionscountbytype' title='ReadDetectionsCountByType'>ReadDetectionsCountByType</a> | Aggregate counts of detections by detection type |
| <a href='Container-Detections#readdetectionscount' title='ReadDetectionsCount'>ReadDetectionsCount</a> | Aggregate count of detections |
| <a href='Container-Detections#readcombineddetections' title='ReadCombinedDetections'>ReadCombinedDetections</a> | Retrieve image assessment detections identified by the provided filter criteria |
| <a href='Container-Detections#readdetections' title='ReadDetections'>ReadDetections</a> | Retrieve image assessment detection entities identified by the provided filter criteria |
| <a href='Container-Detections#searchdetections' title='SearchDetections'>SearchDetections</a> | Retrieve image assessment detection entities identified by the provided filter criteria |

> Back to [Table of Contents](#table-of-contents)

## Container Image Compliance
| Operation ID | Description |
| :-- | :-- |
| <a href='Container-Image-Compliance#extaggregateclusterassessments' title='extAggregateClusterAssessments'>extAggregateClusterAssessments</a> | Get the assessments for each cluster. |
| <a href='Container-Image-Compliance#extaggregateimageassessments' title='extAggregateImageAssessments'>extAggregateImageAssessments</a> | Get the assessments for each image. |
| <a href='Container-Image-Compliance#extaggregaterulesassessments' title='extAggregateRulesAssessments'>extAggregateRulesAssessments</a> | Get the assessments for each rule. |
| <a href='Container-Image-Compliance#extaggregatefailedcontainersbyrulespath' title='extAggregateFailedContainersByRulesPath'>extAggregateFailedContainersByRulesPath</a> | Get the containers grouped into rules on which they failed. |
| <a href='Container-Image-Compliance#extaggregatefailedcontainerscountbyseverity' title='extAggregateFailedContainersCountBySeverity'>extAggregateFailedContainersCountBySeverity</a> | Get the failed containers count grouped into severity levels. |
| <a href='Container-Image-Compliance#extaggregatefailedimagesbyrulespath' title='extAggregateFailedImagesByRulesPath'>extAggregateFailedImagesByRulesPath</a> | Get the images grouped into rules on which they failed. |
| <a href='Container-Image-Compliance#extaggregatefailedimagescountbyseverity' title='extAggregateFailedImagesCountBySeverity'>extAggregateFailedImagesCountBySeverity</a> | Get the failed images count grouped into severity levels. |
| <a href='Container-Image-Compliance#extaggregatefailedrulesbyclusters' title='extAggregateFailedRulesByClusters'>extAggregateFailedRulesByClusters</a> | Get the failed rules for each cluster grouped into severity levels. |
| <a href='Container-Image-Compliance#extaggregatefailedrulesbyimages' title='extAggregateFailedRulesByImages'>extAggregateFailedRulesByImages</a> | Get images with failed rules, rule count grouped by severity for each image. |
| <a href='Container-Image-Compliance#extaggregatefailedrulescountbyseverity' title='extAggregateFailedRulesCountBySeverity'>extAggregateFailedRulesCountBySeverity</a> | Get the failed rules count grouped into severity levels. |
| <a href='Container-Image-Compliance#extaggregaterulesbystatus' title='extAggregateRulesByStatus'>extAggregateRulesByStatus</a> | Get the rules grouped by their statuses. |

> Back to [Table of Contents](#table-of-contents)

## Container Images
| Operation ID | Description |
| :--- | :--- |
| <a href='Container-Images#aggregateimageassessmenthistory' title='AggregateImageAssessmentHistory'>AggregateImageAssessmentHistory</a> | Image assessment history |
| <a href='Container-Images#aggregateimagecountbybaseos' title='AggregateImageCountByBaseOS'>AggregateImageCountByBaseOS</a> | Aggregate count of images grouped by Base OS distribution |
| <a href='Container-Images#aggregateimagecountbystate' title='AggregateImageCountByState'>AggregateImageCountByState</a> | Aggregate count of images grouped by state |
| <a href='Container-Images#aggregateimagecount' title='AggregateImageCount'>AggregateImageCount</a> | Aggregate count of images |
| <a href='Container-Images#combinedbaseimages' title='CombinedBaseImages'>CombinedBaseImages</a> | Retrieve base images identified by the provided filter criteria |
| <a href='Container-Images#getcombinedimages' title='GetCombinedImages'>GetCombinedImages</a> | Get image assessment results by providing an FQL filter and paging details |
| <a href='Container-Images#combinedimagebyvulnerabilitycount' title='CombinedImageByVulnerabilityCount'>CombinedImageByVulnerabilityCount</a> | Retrieve top x images with the most vulnerabilities |
| <a href='Container-Images#combinedimagedetail' title='CombinedImageDetail'>CombinedImageDetail</a> | Retrieve image entities identified by the provided filter criteria |
| <a href='Container-Images#readcombinedimagesexport' title='ReadCombinedImagesExport'>ReadCombinedImagesExport</a> | Retrieve images with an option to expand aggregated vulnerabilities/detections |
| <a href='Container-Images#combinedimageissuessummary' title='CombinedImageIssuesSummary'>CombinedImageIssuesSummary</a> | Retrieve image issues summary such as Image detections, Runtime detections, Policies, vulnerabilities |
| <a href='Container-Images#combinedimagevulnerabilitysummary' title='CombinedImageVulnerabilitySummary'>CombinedImageVulnerabilitySummary</a> | aggregates information about vulnerabilities for an image |
| <a href='Container-Images#createbaseimagesentities' title='CreateBaseImagesEntities'>CreateBaseImagesEntities</a> | Creates base images using the provided details |
| <a href='Container-Images#deletebaseimages' title='DeleteBaseImages'>DeleteBaseImages</a> | Deletes base images by base image UUID |

> Back to [Table of Contents](#table-of-contents)

## Container Packages
| Operation ID | Description |
| :--- | :--- |
| <a href='Container-Packages#readpackagesbyimagecount' title='ReadPackagesByImageCount'>ReadPackagesByImageCount</a> | Retrieves the N most frequently used packages across images. |
| <a href='Container-Packages#readpackagescountbyzeroday' title='ReadPackagesCountByZeroDay'>ReadPackagesCountByZeroDay</a> | Retrieve packages count affected by zero day vulnerabilities. |
| <a href='Container-Packages#readpackagesbyfixablevulncount' title='ReadPackagesByFixableVulnCount'>ReadPackagesByFixableVulnCount</a> | Retrieve top x app packages with the most fixable vulnerabilities. |
| <a href='Container-Packages#readpackagesbyvulncount' title='ReadPackagesByVulnCount'>ReadPackagesByVulnCount</a> | Retrieve top x packages with the most vulnerabilities. |
| <a href='Container-Packages#readpackagescombinedexport' title='ReadPackagesCombinedExport'>ReadPackagesCombinedExport</a> | Retrieve packages identified by the provided filter criteria for the purpose of export. |
| <a href='Container-Packages#readpackagescombined' title='ReadPackagesCombined'>ReadPackagesCombined</a> | Retrieve packages identified by the provided filter criteria. |
| <a href='Container-Packages#readpackagescombinedv2' title='ReadPackagesCombinedV2'>ReadPackagesCombinedV2</a> | Retrieve packages identified by the provided filter criteria. |

> Back to [Table of Contents](#table-of-contents)

## Container Vulnerabilities
| Operation ID | Description |
| :--- | :--- |
| <a href='Container-Vulnerabilities#readvulnerabilitycountbyactivelyexploited' title='ReadVulnerabilityCountByActivelyExploited'>ReadVulnerabilityCountByActivelyExploited</a> | Aggregate count of vulnerabilities grouped by actively exploited |
| <a href='Container-Vulnerabilities#readvulnerabilitycountbycpsrating' title='ReadVulnerabilityCountByCPSRating'>ReadVulnerabilityCountByCPSRating</a> | Aggregate count of vulnerabilities grouped by csp_rating |
| <a href='Container-Vulnerabilities#readvulnerabilitycountbycvssscore' title='ReadVulnerabilityCountByCVSSScore'>ReadVulnerabilityCountByCVSSScore</a> | Aggregate count of vulnerabilities grouped by cvss score |
| <a href='Container-Vulnerabilities#readvulnerabilitycountbyseverity' title='ReadVulnerabilityCountBySeverity'>ReadVulnerabilityCountBySeverity</a> | Aggregate count of vulnerabilities grouped by severity |
| <a href='Container-Vulnerabilities#readvulnerabilitycount' title='ReadVulnerabilityCount'>ReadVulnerabilityCount</a> | Aggregate count of vulnerabilities |
| <a href='Container-Vulnerabilities#readvulnerabilitiesbyimagecount' title='ReadVulnerabilitiesByImageCount'>ReadVulnerabilitiesByImageCount</a> | Retrieve top x vulnerabilities with the most impacted images |
| <a href='Container-Vulnerabilities#readvulnerabilitiespublicationdate' title='ReadVulnerabilitiesPublicationDate'>ReadVulnerabilitiesPublicationDate</a> | Retrieve top x vulnerabilities with the most recent publication date |
| <a href='Container-Vulnerabilities#readcombinedvulnerabilitiesdetails' title='ReadCombinedVulnerabilitiesDetails'>ReadCombinedVulnerabilitiesDetails</a> | Retrieve vulnerability details related to an image |
| <a href='Container-Vulnerabilities#readcombinedvulnerabilitiesinfo' title='ReadCombinedVulnerabilitiesInfo'>ReadCombinedVulnerabilitiesInfo</a> | Retrieve vulnerability and package related info for this customer |
| <a href='Container-Vulnerabilities#readcombinedvulnerabilities' title='ReadCombinedVulnerabilities'>ReadCombinedVulnerabilities</a> | Retrieve vulnerability and aggregate data filtered by the provided FQL |

> Back to [Table of Contents](#table-of-contents)

## Content Update Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Content-Update-Policies#querycombinedcontentupdatepolicymembers' title='queryCombinedContentUpdatePolicyMembers'>queryCombinedContentUpdatePolicyMembers</a> | Search for members of a Content Update Policy in your environment by providing an FQL filter and paging details. Returns a set of host details which match the filter criteria. |
| <a href='Content-Update-Policies#querycombinedcontentupdatepolicies' title='queryCombinedContentUpdatePolicies'>queryCombinedContentUpdatePolicies</a> | Search for Content Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Content Update Policies which match the filter criteria. |
| <a href='Content-Update-Policies#performcontentupdatepoliciesaction' title='performContentUpdatePoliciesAction'>performContentUpdatePoliciesAction</a> | Perform the specified action on the Content Update Policies specified in the request. |
| <a href='Content-Update-Policies#setcontentupdatepoliciesprecedence' title='setContentUpdatePoliciesPrecedence'>setContentUpdatePoliciesPrecedence</a> | Sets the precedence of Content Update Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies when updating precedence. |
| <a href='Content-Update-Policies#getcontentupdatepolicies' title='getContentUpdatePolicies'>getContentUpdatePolicies</a> | Retrieve a set of Content Update Policies by specifying their IDs. |
| <a href='Content-Update-Policies#createcontentupdatepolicies' title='createContentUpdatePolicies'>createContentUpdatePolicies</a> | Create Content Update Policies by specifying details about the policy to create. |
| <a href='Content-Update-Policies#deletecontentupdatepolicies' title='deleteContentUpdatePolicies'>deleteContentUpdatePolicies</a> | Delete a set of Content Update Policies by specifying their IDs. |
| <a href='Content-Update-Policies#updatecontentupdatepolicies' title='updateContentUpdatePolicies'>updateContentUpdatePolicies</a> | Update Content Update Policies by specifying the ID of the policy and details to update. |
| <a href='Content-Update-Policies#querycontentupdatepolicymembers' title='queryContentUpdatePolicyMembers'>queryContentUpdatePolicyMembers</a> | Search for members of a Content Update Policy in your environment by providing an FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria. |
| <a href='Content-Update-Policies#querypinnablecontentversions' title='queryPinnableContentVersions'>queryPinnableContentVersions</a> | Search for content versions available for pinning given the category. |
| <a href='Content-Update-Policies#querycontentupdatepolicies' title='queryContentUpdatePolicies'>queryContentUpdatePolicies</a> | Search for Content Update Policies in your environment by providing an FQL filter and paging details. Returns a set of Content Update Policy IDs which match the filter criteria. |

> Back to [Table of Contents](#table-of-contents)

## Correlation Rules
| Operation ID | Description |
| :--- | :--- |
| <a href='Correlation-Rules#aggregates_rule_versions_post_v1' title='aggregates_rule_versions_post_v1'>aggregates_rule_versions_post_v1</a> | Get rules aggregates as specified via json in the request body. |
| <a href='Correlation-Rules#combined_rules_get_v1' title='combined_rules_get_v1'>combined_rules_get_v1</a> | Find all rules matching the query and filter. |
| <a href='Correlation-Rules#combined_rules_get_v2' title='combined_rules_get_v2'>combined_rules_get_v2</a> | Find all rules matching the query and filter. |
| <a href='Correlation-Rules#entities_latest_rules_get_v1' title='entities_latest_rules_get_v1'>entities_latest_rules_get_v1</a> | Retrieve latest rule versions by rule IDs. |
| <a href='Correlation-Rules#entities_rule_versions_export_post_v1' title='entities_rule_versions_export_post_v1'>entities_rule_versions_export_post_v1</a> | Export rule versions. |
| <a href='Correlation-Rules#entities_rule_versions_import_post_v1' title='entities_rule_versions_import_post_v1'>entities_rule_versions_import_post_v1</a> | Import rule versions. |
| <a href='Correlation-Rules#entities_rule_versions_publish_patch_v1' title='entities_rule_versions_publish_patch_v1'>entities_rule_versions_publish_patch_v1</a> | Publish existing rule version. |
| <a href='Correlation-Rules#entities_rule_versions_delete_v1' title='entities_rule_versions_delete_v1'>entities_rule_versions_delete_v1</a> | Delete versions by IDs. |
| <a href='Correlation-Rules#entities_rules_get_v1' title='entities_rules_get_v1'>entities_rules_get_v1</a> | Retrieve rules by IDs. |
| <a href='Correlation-Rules#entities_rules_post_v1' title='entities_rules_post_v1'>entities_rules_post_v1</a> | Create a correlation rule. |
| <a href='Correlation-Rules#entities_rules_delete_v1' title='entities_rules_delete_v1'>entities_rules_delete_v1</a> | Delete rules by IDs. |
| <a href='Correlation-Rules#entities_rules_patch_v1' title='entities_rules_patch_v1'>entities_rules_patch_v1</a> | Update a correlation rule. |
| <a href='Correlation-Rules#entities_rules_get_v2' title='entities_rules_get_v2'>entities_rules_get_v2</a> | Retrieve rule versions by IDs. |
| <a href='Correlation-Rules#queries_rules_get_v1' title='queries_rules_get_v1'>queries_rules_get_v1</a> | Find all rule IDs matching the query and filter. |
| <a href='Correlation-Rules#queries_rules_get_v2' title='queries_rules_get_v2'>queries_rules_get_v2</a> | Find all rule version IDs matching the query and filter. |
| <a href='Correlation-Rules#entities_templates_rules_post_v1' title='entities_templates_rules_post_v1'>entities_templates_rules_post_v1</a> | Create rule from template. |
| <a href='Correlation-Rules#entities_templates_get_v1mixin0' title='entities_templates_get_v1Mixin0'>entities_templates_get_v1Mixin0</a> | Retrieve rule templates by IDs. |
| <a href='Correlation-Rules#queries_templates_get_v1mixin0' title='queries_templates_get_v1Mixin0'>queries_templates_get_v1Mixin0</a> | Search rule template IDs matching the filter. |

> Back to [Table of Contents](#table-of-contents)

## Correlation Rules Admin
| Operation ID | Description |
| :--- | :--- |
| <a href='Correlation-Rules-Admin#entities_rules_ownership_put_v1' title='entities_rules_ownership_put_v1'>entities_rules_ownership_put_v1</a> | Change the owner of an existing Correlation Rule. |

> Back to [Table of Contents](#table-of-contents)

## CSPM Registration
| Operation ID | Description |
| :--- | :--- |
| <a href='CSPM-Registration#getcloudeventids' title='GetCloudEventIds'>GetCloudEventIds</a> | Get cloud event IDs. |
| <a href='CSPM-Registration#getcspmawsaccount' title='GetCSPMAwsAccount'>GetCSPMAwsAccount</a> | Returns information about the current status of an AWS account. |
| <a href='CSPM-Registration#createcspmawsaccount' title='CreateCSPMAwsAccount'>CreateCSPMAwsAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access. |
| <a href='CSPM-Registration#deletecspmawsaccount' title='DeleteCSPMAwsAccount'>DeleteCSPMAwsAccount</a> | Deletes an existing AWS account or organization in our system. |
| <a href='CSPM-Registration#patchcspmawsaccount' title='PatchCSPMAwsAccount'>PatchCSPMAwsAccount</a> | Patches a existing account in our system for a customer. |
| <a href='CSPM-Registration#getcspmawsconsolesetupurls' title='GetCSPMAwsConsoleSetupURLs'>GetCSPMAwsConsoleSetupURLs</a> | Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment. |
| <a href='CSPM-Registration#getcspmawsaccountscriptsattachment' title='GetCSPMAwsAccountScriptsAttachment'>GetCSPMAwsAccountScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment. |
| <a href='CSPM-Registration#azurerefreshcertificate' title='AzureRefreshCertificate'>AzureRefreshCertificate</a> | Refresh certificate and returns JSON object(s) that contain the base64 encoded certificate for a service principal. |
| <a href='CSPM-Registration#getcspmazureaccount' title='GetCSPMAzureAccount'>GetCSPMAzureAccount</a> | Return information about Azure account registration |
| <a href='CSPM-Registration#createcspmazureaccount' title='CreateCSPMAzureAccount'>CreateCSPMAzureAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <a href='CSPM-Registration#deletecspmazureaccount' title='DeleteCSPMAzureAccount'>DeleteCSPMAzureAccount</a> | Deletes an Azure subscription from the system. |
| <a href='CSPM-Registration#updatecspmazureaccountclientid' title='UpdateCSPMAzureAccountClientID'>UpdateCSPMAzureAccountClientID</a> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <a href='CSPM-Registration#updatecspmazuretenantdefaultsubscriptionid' title='UpdateCSPMAzureTenantDefaultSubscriptionID'>UpdateCSPMAzureTenantDefaultSubscriptionID</a> | Update an Azure default subscription_id in our system for given `tenant_id`. |
| <a href='CSPM-Registration#azuredownloadcertificate' title='AzureDownloadCertificate'>AzureDownloadCertificate</a> | Returns JSON object(s) that contain the base64 encoded certificate for a service principal. |
| <a href='CSPM-Registration#getcspmazureuserscriptsattachment' title='GetCSPMAzureUserScriptsAttachment'>GetCSPMAzureUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <a href='CSPM-Registration#getbehaviordetections' title='GetBehaviorDetections'>GetBehaviorDetections</a> | Get list of detected behaviors |
| <a href='CSPM-Registration#getconfigurationdetections' title='GetConfigurationDetections'>GetConfigurationDetections</a> | Get list of active misconfigurations |
| <a href='CSPM-Registration#getconfigurationdetectionentities' title='GetConfigurationDetectionEntities'>GetConfigurationDetectionEntities</a> | Get misconfigurations based on the ID - including custom policy detections in addition to default policy detections. |
| <a href='CSPM-Registration#getconfigurationdetectionidsv2' title='GetConfigurationDetectionIDsV2'>GetConfigurationDetectionIDsV2</a> | Get list of active misconfiguration ids - including custom policy detections in addition to default policy detections. |
| <a href='CSPM-Registration#getioaevents' title='GetIOAEvents'>GetIOAEvents</a> | For CSPM IOA events, gets list of IOA events. |
| <a href='CSPM-Registration#getioausers' title='GetIOAUsers'>GetIOAUsers</a> | For CSPM IOA users, gets list of IOA users. |
| <a href='CSPM-Registration#getcspmpolicy' title='GetCSPMPolicy'>GetCSPMPolicy</a> | Given a policy ID, returns detailed policy information. |
| <a href='CSPM-Registration#getcspmpoliciesdetails' title='GetCSPMPoliciesDetails'>GetCSPMPoliciesDetails</a> | Given an array of policy IDs, returns detailed policies information. |
| <a href='CSPM-Registration#getcspmpolicysettings' title='GetCSPMPolicySettings'>GetCSPMPolicySettings</a> | Returns information about current policy settings. |
| <a href='CSPM-Registration#updatecspmpolicysettings' title='UpdateCSPMPolicySettings'>UpdateCSPMPolicySettings</a> | Updates a policy setting - can be used to override policy severity or to disable a policy entirely. |
| <a href='CSPM-Registration#getcspmscanschedule' title='GetCSPMScanSchedule'>GetCSPMScanSchedule</a> | Returns scan schedule configuration for one or more cloud platforms. |
| <a href='CSPM-Registration#updatecspmscanschedule' title='UpdateCSPMScanSchedule'>UpdateCSPMScanSchedule</a> | Updates scan schedule configuration for one or more cloud platforms. |
| <a href='CSPM-Registration#getcspmazuremanagementgroup' title='GetCSPMAzureManagementGroup'>GetCSPMAzureManagementGroup</a> | Return information about Azure management group registration |
| <a href='CSPM-Registration#deletecspmazuremanagementgroup' title='DeleteCSPMAzureManagementGroup'>DeleteCSPMAzureManagementGroup</a> | Deletes Azure management groups from the system. |
| <a href='CSPM-Registration#createcspmazuremanagementgroup' title='CreateCSPMAzureManagementGroup'>CreateCSPMAzureManagementGroup</a> | Creates a new management group in our system for a customer. |
| <a href='CSPM-Registration#getcspmcgpaccount' title='GetCSPMCGPAccount'>GetCSPMCGPAccount</a> | Returns information about the current status of an GCP account. |
| <a href='CSPM-Registration#createcspmgcpaccount' title='CreateCSPMGCPAccount'>CreateCSPMGCPAccount</a> | Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access. |
| <a href='CSPM-Registration#deletecspmgcpaccount' title='DeleteCSPMGCPAccount'>DeleteCSPMGCPAccount</a> | Deletes a GCP account from the system. |
| <a href='CSPM-Registration#updatecspmgcpaccount' title='UpdateCSPMGCPAccount'>UpdateCSPMGCPAccount</a> | Patches a existing account in our system for a customer. |
| <a href='CSPM-Registration#connectcspmgcpaccount' title='ConnectCSPMGCPAccount'>ConnectCSPMGCPAccount</a> | Creates a new GCP account with newly-uploaded service account or connects with existing service account with only the following fields: parent_id, parent_type and service_account_id |
| <a href='CSPM-Registration#getcspmgcpserviceaccountsext' title='GetCSPMGCPServiceAccountsExt'>GetCSPMGCPServiceAccountsExt</a> | Returns the service account id and client email for external clients. |
| <a href='CSPM-Registration#updatecspmgcpserviceaccountsext' title='UpdateCSPMGCPServiceAccountsExt'>UpdateCSPMGCPServiceAccountsExt</a> | Updates an existing GCP service account. |
| <a href='CSPM-Registration#getcspmgcpuserscriptsattachment' title='GetCSPMGCPUserScriptsAttachment'>GetCSPMGCPUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment |
| <a href='CSPM-Registration#getcspmgcpvalidateaccountsext' title='GetCSPMGCPValidateAccountsExt'>GetCSPMGCPValidateAccountsExt</a> | Run a synchronous health check. |
| <a href='CSPM-Registration#validatecspmgcpserviceaccountext' title='ValidateCSPMGCPServiceAccountExt'>ValidateCSPMGCPServiceAccountExt</a> | Validates credentials for a service account |


> Back to [Table of Contents](#table-of-contents)

## Custom IOA
| Operation ID | Description |
| :--- | :--- |
| <a href='Custom-IOA#get_patterns' title='get_patterns'>get_patterns</a> | Get pattern severities by ID. |
| <a href='Custom-IOA#get_platformsmixin0' title='get_platformsMixin0'>get_platformsMixin0</a> | Get platforms by ID. |
| <a href='Custom-IOA#get_rule_groupsmixin0' title='get_rule_groupsMixin0'>get_rule_groupsMixin0</a> | Get rule groups by ID. |
| <a href='Custom-IOA#create_rule_groupmixin0' title='create_rule_groupMixin0'>create_rule_groupMixin0</a> | Create a rule group for a platform with a name and an optional description. Returns the rule group. |
| <a href='Custom-IOA#delete_rule_groupsmixin0' title='delete_rule_groupsMixin0'>delete_rule_groupsMixin0</a> | Delete rule groups by ID. |
| <a href='Custom-IOA#update_rule_groupmixin0' title='update_rule_groupMixin0'>update_rule_groupMixin0</a> | Update a rule group. The following properties can be modified: name, description, enabled. |
| <a href='Custom-IOA#get_rule_types' title='get_rule_types'>get_rule_types</a> | Get rule types by ID. |
| <a href='Custom-IOA#get_rules_get' title='get_rules_get'>get_rules_get</a> | Get rules by ID and optionally with cid and/or version in the following format: `[cid:]ID[:version]`. |
| <a href='Custom-IOA#get_rulesmixin0' title='get_rulesMixin0'>get_rulesMixin0</a> | Get rules by ID and optionally with cid and/or version in the following format: `[cid:]ID[:version]`. The max number of IDs is constrained by URL size. |
| <a href='Custom-IOA#create_rule' title='create_rule'>create_rule</a> | Create a rule within a rule group. Returns the rule. |
| <a href='Custom-IOA#delete_rules' title='delete_rules'>delete_rules</a> | Delete rules from a rule group by ID. |
| <a href='Custom-IOA#update_rules' title='update_rules'>update_rules</a> | Update rules within a rule group. Return the updated rules. |
| <a href='Custom-IOA#update_rules_v2' title='update_rules_v2'>update_rules_v2</a> | Update name, description, enabled or field_values for individual rules within a rule group. The v1 flavor of this call requires the caller to specify the complete state for all the rules in the rule group, instead the v2 flavor will accept the subset of rules in the rule group and apply the attribute updates to the subset of rules in the rule group. Returns the updated rules. |
| <a href='Custom-IOA#validate' title='validate'>validate</a> | Validates field values and checks for matches if a test string is provided. |
| <a href='Custom-IOA#query_patterns' title='query_patterns'>query_patterns</a> | Get all pattern severity IDs. |
| <a href='Custom-IOA#query_platformsmixin0' title='query_platformsMixin0'>query_platformsMixin0</a> | Get all platform IDs. |
| <a href='Custom-IOA#query_rule_groups_full' title='query_rule_groups_full'>query_rule_groups_full</a> | Find all rule groups matching the query with optional filter. |
| <a href='Custom-IOA#query_rule_groupsmixin0' title='query_rule_groupsMixin0'>query_rule_groupsMixin0</a> | Finds all rule group IDs matching the query with optional filter. |
| <a href='Custom-IOA#query_rule_types' title='query_rule_types'>query_rule_types</a> | Get all rule type IDs. |
| <a href='Custom-IOA#query_rulesmixin0' title='query_rulesMixin0'>query_rulesMixin0</a> | Finds all rule IDs matching the query with optional filter. |

> Back to [Table of Contents](#table-of-contents)

## Custom Storage
| Operation ID | Description |
| :--- | :--- |
| <a href="Custom-Storage#listcollections" title="ListCollections">ListCollections</a> | List available collection names in alphabetical order. |
| <a href="Custom-Storage#describecollections" title="DescribeCollections">DescribeCollections</a> | Fetch metadata about one or more existing collections. |
| <a href="Custom-Storage#describecollection" title="DescribeCollection">DescribeCollection</a> | Fetch metadata about an existing collection. |
| <a href="Custom-Storage#listobjects" title="ListObjects">ListObjects</a> | List the object keys in the specified collection in alphabetical order. |
| <a href="Custom-Storage#searchobjects" title="SearchObjects">SearchObjects</a> | Search for objects that match the specified filter criteria (returns metadata, not actual objects). |
| <a href="Custom-Storage#getobject" title="GetObject">GetObject</a> | Get the bytes for the specified object. |
| <a href="Custom-Storage#putobject" title="PutObject">PutObject</a> | Put the specified new object at the given key or overwrite an existing object at the given key. |
| <a href="Custom-Storage#deleteobject" title="DeleteObject">DeleteObject</a> | Delete the specified object. |
| <a href="Custom-Storage#getobjectmetadata" title="GetObjectMetadata">GetObjectMetadata</a> | Get the metadata for the specified object. |
| <a href="Custom-Storage#listschemas" title="ListSchemas">ListSchemas</a> | Get the list of schemas for the requested collection in reverse version order (latest first). |
| <a href="Custom-Storage#getschema" title="GetSchema">GetSchema</a> | Get the bytes of the specified schema of the requested collection. |
| <a href="Custom-Storage#getschemametadata" title="GetSchemaMetadata">GetSchemaMetadata</a> | Get the metadata for the specified schema of the requested collection. |
| <a href="Custom-Storage#listobjectsbyversion" title="ListObjectsByVersion">ListObjectsByVersion</a> | List the object keys in the specified collection in alphabetical order. |
| <a href="Custom-Storage#searchobjectsbyversion" title="SearchObjectsByVersion">SearchObjectsByVersion</a> | Search for objects that match the specified filter criteria (returns metadata, not actual objects). |
| <a href="Custom-Storage#getversionedobject" title="GetVersionedObject">GetVersionedObject</a> | Get the bytes for the specified object. |
| <a href="Custom-Storage#putobjectbyversion" title="PutObjectByVersion">PutObjectByVersion</a> | Put the specified new object at the given key or overwrite an existing object at the given key. |
| <a href="Custom-Storage#deleteversionedobject" title="DeleteVersionedObject">DeleteVersionedObject</a> | Delete the specified versioned object. |
| <a href="Custom-Storage#getversionedobjectmetadata" title="GetVersionedObjectMetadata">GetVersionedObjectMetadata</a> | Get the metadata for the specified object. |

> Back to [Table of Contents](#table-of-contents)

## D4C Registration
> ![Deprecated](https://img.shields.io/badge/-deprecated-red)
> This service collection has been deprecated.

| Operation ID | Description |
| :--- | :--- |
| <a href='D4C-Registration#getd4cawsaccount' title='GetD4CAwsAccount'>GetD4CAwsAccount</a> | Returns information about the current status of an AWS account. |
| <a href='D4C-Registration#created4cawsaccount' title='CreateD4CAwsAccount'>CreateD4CAwsAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their AWS cloud environment to grant us access. |
| <a href='D4C-Registration#deleted4cawsaccount' title='DeleteD4CAwsAccount'>DeleteD4CAwsAccount</a> | Deletes an existing AWS account or organization in our system. |
| <a href='D4C-Registration#getd4cawsconsolesetupurls' title='GetD4CAwsConsoleSetupURLs'>GetD4CAwsConsoleSetupURLs</a> | Return a URL for customer to visit in their cloud environment to grant us access to their AWS environment. |
| <a href='D4C-Registration#getd4cawsaccountscriptsattachment' title='GetD4CAWSAccountScriptsAttachment'>GetD4CAWSAccountScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their AWS environment as a downloadable attachment. |
| <a href='D4C-Registration#getdiscovercloudazureaccount' title='GetDiscoverCloudAzureAccount'>GetDiscoverCloudAzureAccount</a> | Return information about Azure account registration |
| <a href='D4C-Registration#getdiscovercloudazuretenantids' title='GetDiscoverCloudAzureTenantIDs'>GetDiscoverCloudAzureTenantIDs</a> | Return available tenant IDs for Discover for Cloud. |
| <a href='D4C-Registration#creatediscovercloudazureaccount' title='CreateDiscoverCloudAzureAccount'>CreateDiscoverCloudAzureAccount</a> | Creates a new account in our system for a customer and generates a script for them to run in their cloud environment to grant us access. |
| <a href='D4C-Registration#updatediscovercloudazureaccountclientid' title='UpdateDiscoverCloudAzureAccountClientID'>UpdateDiscoverCloudAzureAccountClientID</a> | Update an Azure service account in our system by with the user-created client_id created with the public key we've provided |
| <a href='D4C-Registration#getdiscovercloudazureuserscriptsattachment' title='GetDiscoverCloudAzureUserScriptsAttachment'>GetDiscoverCloudAzureUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment as a downloadable attachment |
| <a href='D4C-Registration#getdiscovercloudazureuserscripts' title='GetDiscoverCloudAzureUserScripts'>GetDiscoverCloudAzureUserScripts</a> | Return a script for customer to run in their cloud environment to grant us access to their Azure environment |
| <a href='D4C-Registration#getdiscovercloudcgpaccount' title='GetDiscoverCloudCGPAccount'>GetDiscoverCloudCGPAccount</a> | Returns information about the current status of an GCP account. |
| <a href='D4C-Registration#creatediscovercloudgcpaccount' title='CreateDiscoverCloudGCPAccount'>CreateDiscoverCloudGCPAccount</a> | Creates a new account in our system for a customer and generates a new service account for them to add access to in their GCP environment to grant us access. |
| <a href='D4c-Registration#discovercloudazuredownloadcertificate' title='DiscoverCloudAzureDownloadCertificate'>DiscoverCloudAzureDownloadCertificate</a> | Returns JSON object(s) that contain the base64 encoded certificate for a service principal. |
| <a href='D4C-Registration#getdiscovercloudgcpuserscriptsattachment' title='GetDiscoverCloudGCPUserScriptsAttachment'>GetDiscoverCloudGCPUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment |
| <a href='D4C-Registration#getdiscovercloudgcpuserscripts' title='GetDiscoverCloudGCPUserScripts'>GetDiscoverCloudGCPUserScripts</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment |
| <a href='D4C-Registration#deleted4cgcpaccount' title='DeleteD4CGCPAccount'>DeleteD4CGCPAccount</a> | Deletes a GCP account from the system. |
| <a href='D4C-Registration#connectd4cgcpaccount' title='ConnectD4CGCPAccount'>ConnectD4CGCPAccount</a> | Creates a new GCP account with newly-uploaded service account or connects with existing service account with only the following fields: parent_id, parent_type and service_account_id |
| <a href='D4C-Registration#getd4cgcpserviceaccountsext' title='GetD4CGCPServiceAccountsExt'>GetD4CGCPServiceAccountsExt</a> | Returns the service account id and client email for external clients. |
| <a href='D4C-Registration#updated4cgcpserviceaccountsext' title='UpdateD4CCPServiceAccountsExt'>UpdateD4CCPServiceAccountsExt</a> | Updates an existing GCP service account. |
| <a href='D4C-Registration#getd4cgcpuserscriptsattachment' title='GetD4CGCPUserScriptsAttachment'>GetD4CGCPUserScriptsAttachment</a> | Return a script for customer to run in their cloud environment to grant us access to their GCP environment as a downloadable attachment |

> Back to [Table of Contents](#table-of-contents)

## Data Protection Configuration
| Operation ID | Description |
| :--- | :--- |
| <a href='Data-Protection-Configuration#entities_classification_get_v2' title='entities_classification_get_v2'>entities_classification_get_v2</a> | Get the classifications that match the provided ids. |
| <a href='Data-Protection-Configuration#entities_classification_post_v2' title='entities_classification_post_v2'>entities_classification_post_v2</a> | Create classifications. |
| <a href='Data-Protection-Configuration#entities_classification_patch_v2' title='entities_classification_patch_v2'>entities_classification_patch_v2</a> | Update classifications. |
| <a href='Data-Protection-Configuration#entities_classification_delete_v2' title='entities_classification_delete_v2'>entities_classification_delete_v2</a> | Delete classifications that match the provided ids. |
| <a href='Data-Protection-Configuration#entities_cloud_application_get' title='entities_cloud_application_get'>entities_cloud_application_get</a> | Get a particular cloud-application. |
| <a href='Data-Protection-Configuration#entities_cloud_application_create' title='entities_cloud_application_create'>entities_cloud_application_create</a> | Persist the given cloud application for the provided entity instance. |
| <a href='Data-Protection-Configuration#entities_cloud_application_patch' title='entities_cloud_application_patch'>entities_cloud_application_patch</a> | Update a cloud application. |
| <a href='Data-Protection-Configuration#entities_cloud_application_delete' title='entities_cloud_application_delete'>entities_cloud_application_delete</a> | Delete cloud application. |
| <a href='Data-Protection-Configuration#entities_content_pattern_get' title='entities_content_pattern_get'>entities_content_pattern_get</a> | Get a particular content-pattern(s). |
| <a href='Data-Protection-Configuration#entities_content_pattern_create' title='entities_content_pattern_create'>entities_content_pattern_create</a> | Persist the given content pattern for the provided entity instance. |
| <a href='Data-Protection-Configuration#entities_content_pattern_patch' title='entities_content_pattern_patch'>entities_content_pattern_patch</a> | Update a content pattern. |
| <a href='Data-Protection-Configuration#entities_content_pattern_delete' title='entities_content_pattern_delete'>entities_content_pattern_delete</a> | Delete content pattern. |
| <a href='Data-Protection-Configuration#entities_enterprise_account_get' title='entities_enterprise_account_get'>entities_enterprise_account_get</a> | Get a particular enterprise-account(s). |
| <a href='Data-Protection-Configuration#entities_enterprise_account_create' title='entities_enterprise_account_create'>entities_enterprise_account_create</a> | Persist the given enterprise account for the provided entity instance. |
| <a href='Data-Protection-Configuration#entities_enterprise_account_patch' title='entities_enterprise_account_patch'>entities_enterprise_account_patch</a> | Update a enterprise account. |
| <a href='Data-Protection-Configuration#entities_enterprise_account_delete' title='entities_enterprise_account_delete'>entities_enterprise_account_delete</a> | Delete enterprise account. |
| <a href='Data-Protection-Configuration#entities_file_type_get' title='entities_file_type_get'>entities_file_type_get</a> | Get a particular file-type. |
| <a href='Data-Protection-Configuration#entities_sensitivity_label_get_v2' title='entities_sensitivity_label_get_v2'>entities_sensitivity_label_get_v2</a> | Get sensitivity label matching the IDs (V2). |
| <a href='Data-Protection-Configuration#entities_sensitivity_label_create_v2' title='entities_sensitivity_label_create_v2'>entities_sensitivity_label_create_v2</a> | Create new sensitivity label (V2). |
| <a href='Data-Protection-Configuration#entities_sensitivity_label_delete_v2' title='entities_sensitivity_label_delete_v2'>entities_sensitivity_label_delete_v2</a> | Delete sensitivity labels matching the IDs (V2). |
| <a href='Data-Protection-Configuration#entities_local_application_group_get' title='entities_local_application_group_get'>entities_local_application_group_get</a> | Get a local application group. |
| <a href='Data-Protection-Configuration#entities_local_application_group_create' title='entities_local_application_group_create'>entities_local_application_group_create</a> | Create a local application group. |
| <a href='Data-Protection-Configuration#entities_local_application_group_patch' title='entities_local_application_group_patch'>entities_local_application_group_patch</a> | Update a local application group. |
| <a href='Data-Protection-Configuration#entities_local_application_group_delete' title='entities_local_application_group_delete'>entities_local_application_group_delete</a> | Delete a local application group. |
| <a href='Data-Protection-Configuration#entities_local_application_get' title='entities_local_application_get'>entities_local_application_get</a> | Get a local application. |
| <a href='Data-Protection-Configuration#entities_local_application_create' title='entities_local_application_create'>entities_local_application_create</a> | Create a local application. |
| <a href='Data-Protection-Configuration#entities_local_application_patch' title='entities_local_application_patch'>entities_local_application_patch</a> | Update a local application. |
| <a href='Data-Protection-Configuration#entities_local_application_delete' title='entities_local_application_delete'>entities_local_application_delete</a> | Delete a local application. |
| <a href='Data-Protection-Configuration#entities_policy_get_v2' title='entities_policy_get_v2'>entities_policy_get_v2</a> | Get policies that match the provided ids. |
| <a href='Data-Protection-Configuration#entities_policy_post_v2' title='entities_policy_post_v2'>entities_policy_post_v2</a> | Create policies. |
| <a href='Data-Protection-Configuration#entities_policy_patch_v2' title='entities_policy_patch_v2'>entities_policy_patch_v2</a> | Update policies. |
| <a href='Data-Protection-Configuration#entities_policy_delete_v2' title='entities_policy_delete_v2'>entities_policy_delete_v2</a> | Delete policies that match the provided ids. |
| <a href='Data-Protection-Configuration#entities_policy_precedence_post_v1' title='entities_policy_precedence_post_v1'>entities_policy_precedence_post_v1</a> | Update Policy Precedence. |
| <a href='Data-Protection-Configuration#entities_web_location_get_v2' title='entities_web_location_get_v2'>entities_web_location_get_v2</a> | Get web-location entities matching the provided ID(s). |
| <a href='Data-Protection-Configuration#entities_web_location_create_v2' title='entities_web_location_create_v2'>entities_web_location_create_v2</a> | Persist the given web-locations. |
| <a href='Data-Protection-Configuration#entities_web_location_patch_v2' title='entities_web_location_patch_v2'>entities_web_location_patch_v2</a> | Update a web-location. |
| <a href='Data-Protection-Configuration#entities_web_location_delete_v2' title='entities_web_location_delete_v2'>entities_web_location_delete_v2</a> | Delete web-location. |
| <a href='Data-Protection-Configuration#queries_classification_get_v2' title='queries_classification_get_v2'>queries_classification_get_v2</a> | Search for classifications that match the provided criteria. |
| <a href='Data-Protection-Configuration#queries_cloud_application_get_v2' title='queries_cloud_application_get_v2'>queries_cloud_application_get_v2</a> | Get all cloud-application IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_content_pattern_get_v2' title='queries_content_pattern_get_v2'>queries_content_pattern_get_v2</a> | Get all content-pattern IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_enterprise_account_get_v2' title='queries_enterprise_account_get_v2'>queries_enterprise_account_get_v2</a> | Get all enterprise-account IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_file_type_get_v2' title='queries_file_type_get_v2'>queries_file_type_get_v2</a> | Get all file-type IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_sensitivity_label_get_v2' title='queries_sensitivity_label_get_v2'>queries_sensitivity_label_get_v2</a> | Get all sensitivity label IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_local_application_group_get' title='queries_local_application_group_get'>queries_local_application_group_get</a> | Get all local application group IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_local_application_get' title='queries_local_application_get'>queries_local_application_get</a> | Get all local application IDs matching the query with filter. |
| <a href='Data-Protection-Configuration#queries_policy_get_v2' title='queries_policy_get_v2'>queries_policy_get_v2</a> | Search for policies that match the provided criteria. |
| <a href='Data-Protection-Configuration#queries_web_location_get_v2' title='queries_web_location_get_v2'>queries_web_location_get_v2</a> | Get web-location IDs matching the query with filter. |

> Back to [Table of Contents](#table-of-contents)

## Data Scanner
> ![Deprecated](https://img.shields.io/badge/-deprecated-red)
> This service collection has been deprecated.

| Operation ID | Description |
| :--- | :--- |
| <a href='DataScanner#get_image_registry_credentials' title='get_image_registry_credentials'>get_image_registry_credentials</a> | Retrieves image registry credentials. |
| <a href='DataScanner#get_data_scanner_tasks' title='get_data_scanner_tasks'>get_data_scanner_tasks</a> | Retrieve pending tasks. |
| <a href='DataScanner#update_data_scanner_tasks' title='update_data_scanner_tasks'>update_data_scanner_tasks</a> | Reports back on task status. |
| <a href='DataScanner#handle' title='handle'>handle</a> | Produces the input message into the corresponding Kafka topic. |

> Back to [Table of Contents](#table-of-contents)

## Delivery Settings
| Operation ID | Description |
| :--- | :--- |
| <a href='Delivery-Settings#getdeliverysettings' title='GetDeliverySettings'>GetDeliverySettings</a> | Get Delivery Settings. |
| <a href='Delivery-Settings#postdeliverysettings' title='PostDeliverySettings'>PostDeliverySettings</a> | Create Delivery Settings. |

> Back to [Table of Contents](#table-of-contents)

## Deployments
| Operation ID | Description |
| :--- | :--- |
| <a href='Deployments#getentityidsbyquerypostv2' title='GetEntityIDsByQueryPOSTV2'>GetEntityIDsByQueryPOSTV2</a> | Get entity IDs by query (v2). |
| <a href='Deployments#combinedreleasenotesv1' title='CombinedReleaseNotesV1'>CombinedReleaseNotesV1</a> | Queries for releases resources and returns details. |
| <a href='Deployments#combinedreleasesv1mixin0' title='CombinedReleasesV1Mixin0'>CombinedReleasesV1Mixin0</a> | Queries for releases resources and returns details. |
| <a href='Deployments#getdeploymentsexternalv1' title='GetDeploymentsExternalV1'>GetDeploymentsExternalV1</a> | Get deployment resources by IDs. |
| <a href='Deployments#getentityidsbyquerypost' title='GetEntityIDsByQueryPOST'>GetEntityIDsByQueryPOST</a> | returns the release notes for the IDs in the request. |
| <a href='Deployments#queryreleasenotesv1' title='QueryReleaseNotesV1'>QueryReleaseNotesV1</a> | Queries for release-notes resources and returns IDs. |

> Back to [Table of Contents](#table-of-contents)

## Detects
| Operation ID | Description |
| :--- | :--- |
| <a href='Detects#getaggregatedetects' title='GetAggregateDetects'>GetAggregateDetects</a></BR>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Get detect aggregates as specified via json in request body. |
| <a href='Detects#updatedetectsbyidsv2' title='UpdateDetectsByIdsV2'>UpdateDetectsByIdsV2</a></BR>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Modify the state, assignee, and visibility of detections |
| <a href='Detects#getdetectsummaries' title='GetDetectSummaries'>GetDetectSummaries</a></BR>![Deprecated](https://img.shields.io/badge/-deprecated-red) | View information about detections |
| <a href='Detects#querydetects' title='QueryDetects'>QueryDetects</a></BR>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Search for detection IDs that match a given query |

> Back to [Table of Contents](#table-of-contents)

## Device Content
| Operation ID | Description |
| :--- | :--- |
| <a href='Device-Content#entities_states_v1' title='entities_states_v1'>entities_states_v1</a> | Retrieve the host content state for a number of ids between 1 and 100. |
| <a href='Device-Content#queries_states_v1' title='queries_states_v1'>queries_states_v1</a> | Query for the content state of the host. |

> Back to [Table of Contents](#table-of-contents)

## Device Control Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Device-Control-Policies#querycombineddevicecontrolpolicymembers' title='queryCombinedDeviceControlPolicyMembers'>queryCombinedDeviceControlPolicyMembers</a> | Search for members of a Device Control Policy in your environment by providing a FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='Device-Control-Policies#querycombineddevicecontrolpolicies' title='queryCombinedDeviceControlPolicies'>queryCombinedDeviceControlPolicies</a> | Search for Device Control Policies in your environment by providing a FQL filter and paging details. Returns a set of Device Control Policies which match the filter criteria |
| <a href='Device-Control-Policies#getdefaultdevicecontrolpolicies' title='getDefaultDeviceControlPolicies'>getDefaultDeviceControlPolicies</a> | Retrieve the configuration for the Default Device Control Policy. |
| <a href='Device-Control-Policies#updatedefaultdevicecontrolpolicies' title='updateDefaultDeviceControlPolicies'>updateDefaultDeviceControlPolicies</a> | Update the configuration for the Default Device Control Policy. |
| <a href='Device-Control-Policies#performdevicecontrolpoliciesaction' title='performDeviceControlPoliciesAction'>performDeviceControlPoliciesAction</a> | Perform the specified action on the Device Control Policies specified in the request |
| <a href='Device-Control-Policies#setdevicecontrolpoliciesprecedence' title='setDeviceControlPoliciesPrecedence'>setDeviceControlPoliciesPrecedence</a> | Sets the precedence of Device Control Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='Device-Control-Policies#getdevicecontrolpolicies' title='getDeviceControlPolicies'>getDeviceControlPolicies</a> | Retrieve a set of Device Control Policies by specifying their IDs |
| <a href='Device-Control-Policies#createdevicecontrolpolicies' title='createDeviceControlPolicies'>createDeviceControlPolicies</a> | Create Device Control Policies by specifying details about the policy to create |
| <a href='Device-Control-Policies#deletedevicecontrolpolicies' title='deleteDeviceControlPolicies'>deleteDeviceControlPolicies</a> | Delete a set of Device Control Policies by specifying their IDs |
| <a href='Device-Control-Policies#updatedevicecontrolpolicies' title='updateDeviceControlPolicies'>updateDeviceControlPolicies</a> | Update Device Control Policies by specifying the ID of the policy and details to update |
| <a href='Device-Control-Policies#querydevicecontrolpolicymembers' title='queryDeviceControlPolicyMembers'>queryDeviceControlPolicyMembers</a> | Search for members of a Device Control Policy in your environment by providing a FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='Device-Control-Policies#querydevicecontrolpolicies' title='queryDeviceControlPolicies'>queryDeviceControlPolicies</a> | Search for Device Control Policies in your environment by providing a FQL filter and paging details. Returns a set of Device Control Policy IDs which match the filter criteria |
| <a href='Device-Control-Policies#getdefaultdevicecontrolsettings' title='getDefaultDeviceControlSettings'>getDefaultDeviceControlSettings</a> | Get default device control settings (USB and Bluetooth). |
| <a href='Device-Control-Policies#updatedefaultdevicecontrolsettings' title='updateDefaultDeviceControlSettings'>updateDefaultDeviceControlSettings</a> | Update the configuration for Default Device Control Settings. |
| <a href='Device-Control-Policies#getdevicecontrolpoliciesv2' title='getDeviceControlPoliciesV2'>getDeviceControlPoliciesV2</a> | Get device control policies for the given filter criteria. Supports USB and Bluetooth. |
| <a href='Device-Control-Policies#patchdevicecontrolpoliciesclassesv1' title='patchDeviceControlPoliciesClassesV1'>patchDeviceControlPoliciesClassesV1</a> | Update device control policy's classes (USB and Bluetooth). |
| <a href='Device-Control-Policies#patchdevicecontrolpoliciesv2' title='patchDeviceControlPoliciesV2'>patchDeviceControlPoliciesV2</a> | Update Device Control Policies by specifying the ID of the policy and details to update |
| <a href='Device-Control-Policies#postdevicecontrolpoliciesv2' title='postDeviceControlPoliciesV2'>postDeviceControlPoliciesV2</a> | Create Device Control Policies by specifying details about the policy to create. |

> Back to [Table of Contents](#table-of-contents)

## Discover
| Operation ID | Description |
| :--- | :--- |
| <a href='Discover#combined_applications' title='combined_applications'>combined_applications</a> | Search for applications in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns details on applications which match the filter criteria. |
| <a href='Discover#combined_hosts' title='combined_hosts'>combined_hosts</a> | Search for assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns details on assets which match the filter criteria. |
| <a href='Discover#get_accounts' title='get_accounts'>get_accounts</a> | Get details on accounts by providing one or more IDs. |
| <a href='Discover#get_applications' title='get_applications'>get_applications</a> | Get details on applications by providing one or more IDs. |
| <a href='Discover#get_hosts' title='get_hosts'>get_hosts</a> | Get details on assets by providing one or more IDs. |
| <a href='Discover#get_iot_hosts' title='get_iot_hosts'>get_iot_hosts</a> | Get details on IoT assets by providing one or more IDs. |
| <a href='Discover#get_logins' title='get_logins'>get_logins</a> | Get details on logins by providing one or more IDs. |
| <a href='Discover#query_accounts' title='query_accounts'>query_accounts</a> | Search for accounts in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <a href='Discover#query_applications' title='query_applications'>query_applications</a> | Search for applications in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of applications IDs which match the filter criteria. |
| <a href='Discover#query_hosts' title='query_hosts'>query_hosts</a> | Search for assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <a href='Discover#query_iot_hosts' title='query_iot_hosts'>query_iot_hosts</a> | Search for IoT assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <a href='Discover#query_iot_hosts_v2' title='query_iot_hosts_v2'>query_iot_hosts_v2</a> | Search for IoT assets in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |
| <a href='Discover#query_logins' title='query_logins'>query_logins</a> | Search for logins in your environment by providing a [FQL](Falcon-Query-Language) (Falcon Query Language) filter and paging details. Returns a set of asset IDs which match the filter criteria. |

> Back to [Table of Contents](#table-of-contents)

## Downloads
| Operation ID | Description |
| :--- | :--- |
| <a href='Downloads#downloadfile' title='DownloadFile'>DownloadFile</a><BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Retrieve a pre-signed URL for the requested file. |
| <a href='Downloads#enumeratefile' title='EnumerateFile'>EnumerateFile</a><BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Enumerate a list of files available for CID. |
| <a href='Downloads#fetchfilesdownloadinfo' title='FetchFilesDownloadInfo'>FetchFilesDownloadInfo</a> | Get files info and pre-signed download URLs. |
| <a href='Downloads#fetchfilesdownloadinfov2' title='FetchFilesDownloadInfoV2'>FetchFilesDownloadInfoV2</a> | Get cloud security tools info and pre-signed download URLs. |

> Back to [Table of Contents](#table-of-contents)

## Drift Indicators
| Operation ID | Description |
| :--- | :--- |
| <a href='Drift-Indicators#getdriftindicatorsvaluesbydate' title='GetDriftIndicatorsValuesByDate'>GetDriftIndicatorsValuesByDate</a> | Returns the count of Drift Indicators by the date. by default it's for 7 days. |
| <a href='Drift-Indicators#readdriftindicatorscount' title='ReadDriftIndicatorsCount'>ReadDriftIndicatorsCount</a> | Returns the total count of Drift indicators over a time period |
| <a href='Drift-Indicators#searchandreaddriftindicatorentities' title='SearchAndReadDriftIndicatorEntities'>SearchAndReadDriftIndicatorEntities</a> | Retrieve Drift Indicators by the provided search criteria |
| <a href='Drift-Indicators#readdriftindicatorentities' title='ReadDriftIndicatorEntities'>ReadDriftIndicatorEntities</a> | Retrieve Drift Indicator entities identified by the provided IDs |
| <a href='Drift-Indicators#searchdriftindicators' title='SearchDriftIndicators'>SearchDriftIndicators</a> | Retrieve all drift indicators that match the given query |

> Back to [Table of Contents](#table-of-contents)

## Event Streams
| Operation ID | Description |
| :--- | :--- |
| <a href='Event-Streams#refreshactivestreamsession' title='refreshActiveStreamSession'>refreshActiveStreamSession</a> | Refresh an active event stream. Use the URL shown in a GET /sensors/entities/datafeed/v2 response. |
| <a href='Event-Streams#listavailablestreamsoauth2' title='listAvailableStreamsOAuth2'>listAvailableStreamsOAuth2</a> | Discover all event streams in your environment |

> Back to [Table of Contents](#table-of-contents)

## Exposure Management
| Operation ID | Description |
| :--- | :--- |
| <a href='Exposure-Management#query_external_assets_v2' title='query_external_assets_v2'>query_external_assets_V2</a> | Query external assets (v2). |
| <a href='Exposure-Management#aggregate_external_assets' title='aggregate_external_assets'>aggregate_external_assets</a> | Returns external assets aggregates. |
| <a href='Exposure-Management#blob_download_external_assets' title='blob_download_external_assets'>blob_download_external_assets</a> | Download the entire contents of the blob. The relative link to this endpoint is returned in the <a href='Exposure-Management#get_external_assets' title='get_external_assets'>get_external_assets</a> request. |
| <a href='Exposure-Management#blob_preview_external_assets' title='blob_preview_external_assets'>blob_preview_external_assets</a> | Download a preview of the blob. The relative link to this endpoint is returned in the <a href='Exposure-Management#get_external_assets' title='get_external_assets'>get_external_assets</a> request. |
| <a href='Exposure-Management#get_external_assets' title='get_external_assets'>get_external_assets</a> | Get details on external assets by providing one or more IDs. |
| <a href='Exposure-Management#delete_external_assets' title='delete_external_assets'>delete_external_assets</a> | Delete multiple external assets. |
| <a href='Exposure-Management#patch_external_assets' title='patch_external_assets'>patch_external_assets</a> | Update the details of external assets. |
| <a href='Exposure-Management#query_external_assets' title='query_external_assets'>query_external_assets</a> | Get a list of external asset IDs that match the provided filter conditions. Use these IDs with the <a href='Exposure-Management#blob_download_external_assets' title='blob_download_external_assets'>blob_download_external_assets</a>, <a href='Exposure-Management#blob_preview_external_assets' title='blob_preview_external_assets'>blob_preview_external_assets</a> and <a href='Exposure-Management#get_external_assets' title='get_external_assets'>get_external_assets</a> endpoints |
| <a href='Exposure-Management#combined_ecosystem_subsidiaries' title='combined_ecosystem_subsidiaries'>combined_ecosystem_subsidiaries</a> | Retrieves a list of ecosystem subsidiaries with their detailed information. |
| <a href='Exposure-Management#get_ecosystem_subsidiaries' title='get_ecosystem_subsidiaries'>get_ecosystem_subsidiaries</a> | Retrieves detailed information about ecosystem subsidiaries by ID. |
| <a href='Exposure-Management#post_external_assets_inventory_v1' title='post_external_assets_inventory_v1'>post_external_assets_inventory_v1</a> | Add external assets for external asset scanning. |
| <a href='Exposure-Management#query_ecosystem_subsidiaries' title='query_ecosystem_subsidiaries'>query_ecosystem_subsidiaries</a> | Retrieves a list of IDs for ecosystem subsidiaries. |

> Back to [Table of Contents](#table-of-contents)

## FaaS Execution
| Operation ID | Description |
| :--- | :--- |
| <a href="FaaS-Execution#readrequestbody" title="ReadRequestBody">ReadRequestBody</a> | Retrieve a large request body, such as a file, that has spilled into object storage. |

> Back to [Table of Contents](#table-of-contents)

## Falcon Container
| Operation ID | Description |
| :--- | :--- |
| <a href='Falcon-Container#headimagescaninventory' title='HeadImageScanInventory'>HeadImageScanInventory</a> | Get headers for POST request for image scan inventory |
| <a href='Falcon-Container#policychecks' title='PolicyChecks'>PolicyChecks</a> | Check if an image matches policy requirements. |
| <a href='Falcon-Container#postimagescaninventory' title='PostImageScanInventory'>PostImageScanInventory</a> | Post image scan inventory |
| <a href='Falcon-Container#downloadexportfile' title='DownloadExportFile'>DownloadExportFile</a> | Download an export file. |
| <a href='Falcon-Container#readexportjobs' title='ReadExportJobs'>ReadExportJobs</a> | Read export jobs entities. |
| <a href='Falcon-Container#launchexportjob' title='LaunchExportJob'>LaunchExportJob</a> | Launch an export job of a Container Security resource. Maximum of 1 job in progress per resource. |
| <a href='Falcon-Container#queryexportjobs' title='QueryExportJobs'>QueryExportJobs</a> | Query export jobs entities. |
| <a href='Falcon-Container#getcombinedimages' title='GetCombinedImages'>GetCombinedImages</a> | Gets image assessment results by providing a FQL filter and paging details. |
| <a href='Falcon-Container#getcredentials' title='GetCredentials'>GetCredentials</a> | Gets the registry credentials. |
| <a href='Falcon-Container#readimagevulnerabilities' title='ReadImageVulnerabilities'>ReadImageVulnerabilities</a> | Retrieve vulnerabilities for a specified image. |
| <a href='Falcon-Container#getimageassessmentreport' title='GetImageAssessmentReport'>GetImageAssessmentReport</a> | Retrieve an assessment report for an image by specifying repository and tag. |
| <a href='Falcon-Container#getreportbyreference' title='GetReportByReference'>GetReportByReference</a> | Get a report by reference ID. |
| <a href='Falcon-Container#getreportbyscanid' title='GetReportByScanID'>GetReportByScanID</a> | Get a report by scan ID. |
| <a href='Falcon-Container#deleteimagedetails' title='DeleteImageDetails'>DeleteImageDetails</a> | Delete image details from the CrowdStrike registry. |
| <a href='Falcon-Container#imagematchespolicy' title='ImageMatchesPolicy'>ImageMatchesPolicy</a> | Check if an image matches a policy by specifying repository and tag. |
| <a href='Falcon-Container#readregistryentities' title='ReadRegistryEntities'>ReadRegistryEntities</a> | Retrieve registry entities associated with the client ID. |
| <a href='Falcon-Container#readregistryentitiesbyuuid' title='ReadRegistryEntitiesByUUID'>ReadRegistryEntitiesByUUID</a> | Retrieve registry entities associated with a specific registry entity UUID. |
| <a href='Falcon-Container#deleteregistryentities' title='DeleteRegistryEntities'>DeleteRegistryEntities</a> | Delete registry entities by UUID. |
| <a href='Falcon-Container#createregistryentities' title='CreateRegistryEntities'>CreateRegistryEntities</a> | Create registry entities using the provided detail. |
| <a href='Falcon-Container#updateregistryentities' title='UpdateRegistryEntities'>UpdateRegistryEntities</a> | Update the registry entity, as identified by the entity UUID, using the provided details. |

> Back to [Table of Contents](#table-of-contents)

## Falcon Complete Dashboard
| Operation ID | Description |
| :--- | :--- |
| <a href='Falcon-Complete-Dashboard#queryalertidsbyfilterv2' title='QueryAlertIdsByFilterV2'>QueryAlertIdsByFilterV2</a> | Retrieve Alert IDs that match the provided FQL filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#aggregatealerts' title='AggregateAlerts'>AggregateAlerts</a> | Retrieve aggregate alerts values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregateallowlist' title='AggregateAllowList'>AggregateAllowList</a> | Retrieve aggregate allowlist ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregateblocklist' title='AggregateBlockList'>AggregateBlockList</a> | Retrieve aggregate blocklist ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregatedetections' title='AggregateDetections'>AggregateDetections</a> | Retrieve aggregate detection values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregatedevicecountcollection' title='AggregateDeviceCountCollection'>AggregateDeviceCountCollection</a> | Retrieve aggregate host/devices count based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregateescalations' title='AggregateEscalations'>AggregateEscalations</a> | Retrieve aggregate escalation ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregatefcincidents' title='AggregateFCIncidents'>AggregateFCIncidents</a> | Retrieve aggregate incident values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregateremediations' title='AggregateRemediations'>AggregateRemediations</a> | Retrieve aggregate remediation ticket values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregatepreventionpolicy' title='AggregatePreventionPolicy'>AggregatePreventionPolicy</a> | Retrieve aggregate prevention policy values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregatesensorupdatepolicy' title='AggregateSensorUpdatePolicy'>AggregateSensorUpdatePolicy</a> | Retrieve aggregate sensor update policy values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#aggregatesupportissues' title='AggregateSupportIssues'>AggregateSupport Issues</a> | Retrieve aggregate support issue values based on the matched filter |
| <a href='Falcon-Complete-Dashboard#queryalertidsbyfilter' title='QueryAlertIdsByFilter'>QueryAlertIdsByFilter</a> | Retrieve alert IDs that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#queryallowlistfilter' title='QueryAllowListFilter'>QueryAllowListFilter</a> | Retrieve allowlist tickets that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#queryblocklistfilter' title='QueryBlockListFilter'>QueryBlockListFilter</a> | Retrieve block listtickets that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#querydetectionidsbyfilter' title='QueryDetectionIdsByFilter'>QueryDetectionIdsByFilter</a> | Retrieve DetectionsIds that match the provided FQL filter, criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#getdevicecountcollectionqueriesbyfilter' title='GetDeviceCountCollectionQueriesByFilter'>GetDeviceCountCollectionQueriesByFilter</a> | Retrieve device count collection Ids that match the provided FQL filter, criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#queryescalationsfilter' title='QueryEscalationsFilter'>QueryEscalationsFilter</a> | Retrieve escalation tickets that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#queryincidentidsbyfilter' title='QueryIncidentIdsByFilter'>QueryIncidentIdsByFilter</a> | Retrieve incidents that match the provided filter criteria with scrolling enabled |
| <a href='Falcon-Complete-Dashboard#queryremediationsfilter' title='QueryRemediationsFilter'>QueryRemediationsFilter</a> | Retrieve remediation tickets that match the provided filter criteria with scrolling enabled |

> Back to [Table of Contents](#table-of-contents)

## Falcon Intelligence Sandbox
| Operation ID | Description |
| :--- | :--- |
| <a href='Falconx-Sandbox#getartifacts' title='GetArtifacts'>GetArtifacts</a> | Download IOC packs, PCAP files, and other analysis artifacts. |
| <a href='Falconx-Sandbox#getmemorydumpextractedstrings' title='GetMemoryDumpExtractedStrings'>GetMemoryDumpExtractedStrings</a> | Get extracted strings from a memory dump. |
| <a href='Falconx-Sandbox#getmemorydumphexdump' title='GetMemoryDumpHexDump'>GetMemoryDumpHexDump</a> | Get the hex view of a memory dump. |
| <a href='Falconx-Sandbox#getmemorydump' title='GetMemoryDump'>GetMemoryDump</a> | Get memory dump content, as a binary. |
| <a href='Falconx-Sandbox#getsummaryreports' title='GetSummaryReports'>GetSummaryReports</a> | Get a short summary version of a sandbox report. |
| <a href='Falconx-Sandbox#getreports' title='GetReports'>GetReports</a> | Get a full sandbox report. |
| <a href='Falconx-Sandbox#deletereport' title='DeleteReport'>DeleteReport</a> | Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint. |
| <a href='Falconx-Sandbox#getsubmissions' title='GetSubmissions'>GetSubmissions</a> | Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <a href='Falconx-Sandbox#submit' title='Submit'>Submit</a> | Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <a href='Falconx-Sandbox#queryreports' title='QueryReports'>QueryReports</a> | Find sandbox reports by providing a FQL filter and paging details. Returns a set of report IDs that match your criteria. |
| <a href='Falconx-Sandbox#querysubmissions' title='QuerySubmissions'>QuerySubmissions</a> | Find submission IDs for uploaded files by providing a FQL filter and paging details. Returns a set of submission IDs that match your criteria. |
| <a href='Falconx-Sandbox#getsamplev2' title='GetSampleV2'>GetSampleV2</a> | Retrieves the file associated with the given ID (SHA256) |
| <a href='Falconx-Sandbox#uploadsamplev2' title='UploadSampleV2'>UploadSampleV2</a> | Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file. |
| <a href='Falconx-Sandbox#deletesamplev2' title='DeleteSampleV2'>DeleteSampleV2</a> | Removes a sample, including file, meta and submissions from the collection |
| <a href='Falconx-Sandbox#querysamplev1' title='QuerySampleV1'>QuerySampleV1</a> | Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200 |

> Back to [Table of Contents](#table-of-contents)

## FDR
| Operation ID | Description |
| :--- | :--- |
| <a href='FDR#fdrschema_combined_event_get' title='fdrschema_combined_event_get'>fdrschema_combined_event_get</a> | Fetches the combined schema. |
| <a href='FDR#fdrschema_entities_event_get' title='fdrschema_entities_event_get'>fdrschema_entities_event_get</a> | Fetch event schema by ID. |
| <a href='FDR#fdrschema_queries_event_get' title='fdrschema_queries_event_get'>fdrschema_queries_event_get</a> | Get list of event IDs given a particular query. |
| <a href='FDR#fdrschema_entities_field_get' title='fdrschema_entities_field_get'>fdrschema_entities_field_get</a> | Fetch field schema by ID. |
| <a href='FDR#fdrschema_queries_field_get' title='fdrschema_queries_field_get'>fdrschema_queries_field_get</a> | Get list of field IDs given a particular query. |

> Back to [Table of Contents](#table-of-contents)

## FileVantage
| Operation ID | Description |
| :--- | :--- |
| <a href='FileVantage#getactionsmixin0' title='getActionsMixin0'>getActionsMixin0</a> | Retrieve the processing results for one or more actions. |
| <a href='FileVantage#startactions' title='startActions'>startActions</a> | Initiates the specified action on the provided change IDs. |
| <a href='FileVantage#getcontents' title='getContents'>getContents</a> | Retrieves the content captured for the provided change ID. |
| <a href='FileVantage#getchanges' title='getChanges'>getChanges</a> | Retrieve information on changes. |
| <a href='FileVantage#querychanges' title='queryChanges'>queryChanges</a> | Returns one or more change IDs. |
| <a href='FileVantage#updatepolicyhostgroups' title='updatePolicyHostGroups'>updatePolicyHostGroups</a> | Manage host groups assigned to a policy. |
| <a href='FileVantage#updatepolicyrulegroups' title='updatePolicyRuleGroups'>updatePolicyRuleGroups</a> | Manage the rule groups assigned to the policy or set the rule group precedence for all rule groups within the policy. |
| <a href='FileVantage#updatepolicyprecedence' title='updatePolicyPrecedence'>updatePolicyPrecedence</a> | Updates the policy precedence for all policies of a specific type. |
| <a href='FileVantage#getpolicies' title='getPolicies'>getPolicies</a> | Retrieves the configuration for one or more policies. |
| <a href='FileVantage#createpolicies' title='createPolicies'>createPolicies</a> | Creates a new policy of the specified type. New policies are always added at the end of the precedence list for the provided policy type. |
| <a href='FileVantage#deletepolicies' title='deletePolicies'>deletePolicies</a> | Deletes one or more policies. |
| <a href='FileVantage#updatepolicies' title='updatePolicies'>updatePolicies</a> | Updates the general information of the provided policy. |
| <a href='FileVantage#getscheduledexclusions' title='getScheduledExclusions'>getScheduledExclusions</a> | Retrieves the configuration for one or more scheduled exclusions from the provided policy ID. |
| <a href='FileVantage#createscheduledexclusions' title='createScheduledExclusions'>createScheduledExclusions</a> | Creates a new scheduled exclusion configuration for the provided policy ID. |
| <a href='FileVantage#deletescheduledexclusions' title='deleteScheduledExclusions'>deleteScheduledExclusions</a> | Deletes one or more scheduled exclusions from the provided policy ID. |
| <a href='FileVantage#updatescheduledexclusions' title='updateScheduledExclusions'>updateScheduledExclusions</a> | Updates the provided scheduled exclusion configuration within the provided polciy. |
| <a href='FileVantage#updaterulegroupprecedence' title='updateRuleGroupPrecedence'>updateRuleGroupPrecedence</a> | Updates the rule precedence for all ruels in the identified rule group. |
| <a href='FileVantage#getrules' title='getRules'>getRules</a> | Retrieves the configuration for one or more rules. |
| <a href='FileVantage#createrules' title='createRules'>createRules</a> | Creates a new rule configuration within the specified rule group. |
| <a href='FileVantage#deleterules' title='deleteRules'>deleteRules</a> | Deletes one or more rules from the specified rule group. |
| <a href='FileVantage#updaterules' title='updateRules'>updateRules</a> | Updates the provided rule configuration within the specified rule group. |
| <a href='FileVantage#getrulegroups' title='getRuleGroups'>getRuleGroups</a> | Retrieves the rule group details for one or more rule groups. |
| <a href='FileVantage#createrulegroups' title='createRuleGroups'>createRuleGroups</a> | Creates a new rule group of the specified type. |
| <a href='FileVantage#deleterulegroups' title='deleteRuleGroups'>deleteRuleGroups</a> | Deletes one or more rule groups |
| <a href='FileVantage#updaterulegroups' title='updateRuleGroups'>updateRuleGroups</a> | Updates the provided rule group. |
| <a href='FileVantage#signalchangesexternal' title='signalChangesExternal'>signalChangesExternal</a> | Initiates workflows for the provided change IDs. |
| <a href='FileVantage#highvolumequerychanges' title='highVolumeQueryChanges'>highVolumeQueryChanges</a> | Returns a list of Falcon FileVantage change IDs filtered, sorted and limited by the query parameters provided. It can retrieve an unlimited number of results using multiple requests. |
| <a href='FileVantage#queryactionsmixin0' title='queryActionsMixin0'>queryActionsMixin0</a> | Returns one or more action IDs. |
| <a href='FileVantage#queryrulegroups' title='queryRulesGroups'>queryRulesGroups</a> | Retrieve the IDs of all rule groups that are of the provided rule group type. |
| <a href='FileVantage#queryscheduledexclusions' title='queryScheduledExclusions'>queryScheduledExclusions</a> | Retrieve the IDs of all scheduled exclusions contained within the provided policy ID. |
| <a href='FileVantage#querypolicies' title='queryPolicies'>queryPolicies</a> | Retrieve the ids of all policies that are assigned the provided policy type. |

> Back to [Table of Contents](#table-of-contents)

## Firewall Management
| Operation ID | Description |
| :--- | :--- |
| <a href='Firewall-Management#aggregate_events' title='aggregate_events'>aggregate_events</a> | Aggregate events for customer |
| <a href='Firewall-Management#aggregate_policy_rules' title='aggregate_policy_rules'>aggregate_policy_rules</a> | Aggregate rules within a policy for customer |
| <a href='Firewall-Management#aggregate_rule_groups' title='aggregate_rule_groups'>aggregate_rule_groups</a> | Aggregate rule groups for customer |
| <a href='Firewall-Management#aggregate_rules' title='aggregate_rules'>aggregate_rules</a> | Aggregate rules for customer |
| <a href='Firewall-Management#get_events' title='get_events'>get_events</a> | Get events entities by ID and optionally version |
| <a href='Firewall-Management#get_firewall_fields' title='get_firewall_fields'>get_firewall_fields</a> | Get the firewall field specifications by ID |
| <a href='Firewall-Management#get_network_locations_details' title='get_network_locations_details'>get_network_locations_details</a> | Get network locations entities by ID |
| <a href='Firewall-Management#update_network_locations_metadata' title='update_network_locations_metadata'>update_network_locations_metadata</a> | Updates the network locations metadata such as polling_intervals for the cid |
| <a href='Firewall-Management#update_network_locations_precedence' title='update_network_locations_precedence'>update_network_locations_precedence</a> | Updates the network locations precedence according to the list of ids provided. |
| <a href='Firewall-Management#get_network_locations' title='get_network_locations'>get_network_locations</a> | Get a summary of network locations entities by ID |
| <a href='Firewall-Management#upsert_network_locations' title='upsert_network_locations'>upsert_network_locations</a> | Updates the network locations provided, and return the ID. |
| <a href='Firewall-Management#create_network_locations' title='create_network_locations'>create_network_locations</a> | Create new network locations provided, and return the ID. |
| <a href='Firewall-Management#delete_network_locations' title='delete_network_locations'>delete_network_locations</a> | Delete network location entities by ID. |
| <a href='Firewall-Management#update_network_locations' title='update_network_locations'>update_network_locations</a> | Updates the network locations provided, and return the ID. |
| <a href='Firewall-Management#get_platforms' title='get_platforms'>get_platforms</a> | Get platforms by ID, e.g., windows or mac or droid |
| <a href='Firewall-Management#get_policy_containers' title='get_policy_containers'>get_policy_containers</a> | Get policy container entities by policy ID |
| <a href='Firewall-Management#update_policy_container_v1' title='update_policy_container_v1'>update_policy_container_v1</a> | Update an identified policy container. WARNING: This endpoint is deprecated in favor of v2, using this endpoint could disable your local logging setting. |
| <a href='Firewall-Management#update_policy_container' title='update_policy_container'>update_policy_container</a> | Update an identified policy container, including local logging functionality. |
| <a href='Firewall-Management#get_rule_groups' title='get_rule_groups'>get_rule_groups</a> | Get rule group entities by ID. These groups do not contain their rule entites, just the rule IDs in precedence order. |
| <a href='Firewall-Management#create_rule_group' title='create_rule_group'>create_rule_group</a> | Create new rule group on a platform for a customer with a name and description, and return the ID |
| <a href='Firewall-Management#delete_rule_groups' title='delete_rule_groups'>delete_rule_groups</a> | Delete rule group entities by ID |
| <a href='Firewall-Management#update_rule_group' title='update_rule_group'>update_rule_group</a> | Update name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules |
| <a href='Firewall-Management#create_rule_group_validation' title='create_rule_group_validation'>create_rule_group_validation</a> | Validates the request of creating a new rule group on a platform for a customer with a name and description |
| <a href='Firewall-Management#update_rule_group_validation' title='update_rule_group_validation'>update_rule_group_validation</a> | Validates the request of updating name, description, or enabled status of a rule group, or create, edit, delete, or reorder rules |
| <a href='Firewall-Management#get_rules' title='get_rules'>get_rules</a> | Get rule entities by ID (64-bit unsigned int as decimal string) or Family ID (32-character hexadecimal string) |
| <a href='Firewall-Management#validate_filepath_pattern' title='validate_filepath_pattern'>validate_filepath_pattern</a> | Validates that the test pattern matches the executable filepath glob pattern. |
| <a href='Firewall-Management#query_events' title='query_events'>query_events</a> | Find all event IDs matching the query with filter |
| <a href='Firewall-Management#query_firewall_fields' title='query_firewall_fields'>query_firewall_fields</a> | Get the firewall field specification IDs for the provided platform |
| <a href='Firewall-Management#query_network_locations' title='query_network_locations'>query_network_locations</a> | Get a list of network location IDs |
| <a href='Firewall-Management#query_platforms' title='query_platforms'>query_platforms</a> | Get the list of platform names |
| <a href='Firewall-Management#query_policy_rules' title='query_policy_rules'>query_policy_rules</a> | Find all firewall rule IDs matching the query with filter, and return them in precedence order |
| <a href='Firewall-Management#query_rule_groups' title='query_rule_groups'>query_rule_groups</a> | Find all rule group IDs matching the query with filter |
| <a href='Firewall-Management#query_rules' title='query_rules'>query_rules</a> | Find all rule IDs matching the query with filter |

> Back to [Table of Contents](#table-of-contents)

## Firewall Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Firewall-Policies#querycombinedfirewallpolicymembers' title='queryCombinedFirewallPolicyMembers'>queryCombinedFirewallPolicyMembers</a> | Search for members of a Firewall Policy in your environment by providing a FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='Firewall-Policies#querycombinedfirewallpolicies' title='queryCombinedFirewallPolicies'>queryCombinedFirewallPolicies</a> | Search for Firewall Policies in your environment by providing a FQL filter and paging details. Returns a set of Firewall Policies which match the filter criteria |
| <a href='Firewall-Policies#performfirewallpoliciesaction' title='performFirewallPoliciesAction'>performFirewallPoliciesAction</a> | Perform the specified action on the Firewall Policies specified in the request |
| <a href='Firewall-Policies#setfirewallpoliciesprecedence' title='setFirewallPoliciesPrecedence'>setFirewallPoliciesPrecedence</a> | Sets the precedence of Firewall Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='Firewall-Policies#getfirewallpolicies' title='getFirewallPolicies'>getFirewallPolicies</a> | Retrieve a set of Firewall Policies by specifying their IDs |
| <a href='Firewall-Policies#createfirewallpolicies' title='createFirewallPolicies'>createFirewallPolicies</a> | Create Firewall Policies by specifying details about the policy to create |
| <a href='Firewall-Policies#deletefirewallpolicies' title='deleteFirewallPolicies'>deleteFirewallPolicies</a> | Delete a set of Firewall Policies by specifying their IDs |
| <a href='Firewall-Policies#updatefirewallpolicies' title='updateFirewallPolicies'>updateFirewallPolicies</a> | Update Firewall Policies by specifying the ID of the policy and details to update |
| <a href='Firewall-Policies#queryfirewallpolicymembers' title='queryFirewallPolicyMembers'>queryFirewallPolicyMembers</a> | Search for members of a Firewall Policy in your environment by providing a FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='Firewall-Policies#queryfirewallpolicies' title='queryFirewallPolicies'>queryFirewallPolicies</a> | Search for Firewall Policies in your environment by providing a FQL filter and paging details. Returns a set of Firewall Policy IDs which match the filter criteria |

> Back to [Table of Contents](#table-of-contents)


## Foundry LogScale
| Operation ID | Description |
| :--- | :--- |
| <a href="Foundry-LogScale#listreposv1" title="ListReposV1">ListReposV1</a> | Lists available repositories and views. |
| <a href="Foundry-LogScale#ingestdatav1" title="IngestDataV1">IngestDataV1</a> | Ingest data into the application repository. |
| <a href="Foundry-LogScale#ingestdataasyncv1" title="IngestDataAsyncV1">IngestDataAsyncV1</a> | Ingest data into the application repository asynchronously. |
| <a href="Foundry-LogScale#createfilev1" title="CreateFileV1">CreateFileV1</a> | Creates a lookup file. |
| <a href="Foundry-LogScale#updatefilev1" title="UpdateFileV1">UpdateFileV1</a> | Updates a lookup file. |
| <a href="Foundry-LogScale#createsavedsearchesdynamicexecutev1" title="CreateSavedSearchesDynamicExecuteV1">CreateSavedSearchesDynamicExecuteV1</a> | Execute a dynamic saved search. |
| <a href="Foundry-LogScale#getsavedsearchesexecutev1" title="GetSavedSearchesExecuteV1">GetSavedSearchesExecuteV1</a> | Get the results of a saved search. |
| <a href="Foundry-LogScale#createsavedsearchesexecutev1" title="CreateSavedSearchesExecuteV1">CreateSavedSearchesExecuteV1</a> | Execute a saved search. |
| <a href="Foundry-LogScale#createsavedsearchesingestv1" title="CreateSavedSearchesIngestV1">CreateSavedSearchesIngestV1</a> | Populate a saved search. |
| <a href="Foundry-LogScale#getsavedsearchesjobresultsdownloadv1" title="GetSavedSearchesJobResultsDownloadV1">GetSavedSearchesJobResultsDownloadV1</a> | Get the results of a saved search as a file. |
| <a href="Foundry-LogScale#listviewv1" title="ListViewV1">ListViewV1</a> | List views. |

> Back to [Table of Contents](#table-of-contents)


## Host Group
| Operation ID | Description |
| :--- | :--- |
| <a href='Host-Group#querycombinedgroupmembers' title='queryCombinedGroupMembers'>queryCombinedGroupMembers</a> | Search for members of a Host Group in your environment by providing a FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='Host-Group#querycombinedhostgroups' title='queryCombinedHostGroups'>queryCombinedHostGroups</a> | Search for Host Groups in your environment by providing a FQL filter and paging details. Returns a set of Host Groups which match the filter criteria |
| <a href='Host-Group#performgroupaction' title='performGroupAction'>performGroupAction</a> | Perform the specified action on the Host Groups specified in the request |
| <a href='Host-Group#gethostgroups' title='getHostGroups'>getHostGroups</a> | Retrieve a set of Host Groups by specifying their IDs |
| <a href='Host-Group#createhostgroups' title='createHostGroups'>createHostGroups</a> | Create Host Groups by specifying details about the group to create |
| <a href='Host-Group#deletehostgroups' title='deleteHostGroups'>deleteHostGroups</a> | Delete a set of Host Groups by specifying their IDs |
| <a href='Host-Group#updatehostgroups' title='updateHostGroups'>updateHostGroups</a> | Update Host Groups by specifying the ID of the group and details to update |
| <a href='Host-Group#querygroupmembers' title='queryGroupMembers'>queryGroupMembers</a> | Search for members of a Host Group in your environment by providing a FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='Host-Group#queryhostgroups' title='queryHostGroups'>queryHostGroups</a> | Search for Host Groups in your environment by providing a FQL filter and paging details. Returns a set of Host Group IDs which match the filter criteria |

> Back to [Table of Contents](#table-of-contents)

## Host Migration
| Operation ID | Description |
| :--- | :--- |
| <a href='Host-Migration#hostmigrationaggregatesv1' title='HostMigrationAggregatesV1'>HostMigrationAggregatesV1</a> | Get host migration aggregates as specified via json in request body. |
| <a href='Host-Migration#migrationaggregatesv1' title='MigrationAggregatesV1'>MigrationAggregatesV1</a> | Get migration aggregates as specified via json in request body. |
| <a href='Host-Migration#hostmigrationsactionsv1' title='HostMigrationsActionsV1'>HostMigrationsActionsV1</a> | Perform an action on host migrations. |
| <a href='Host-Migration#gethostmigrationsv1' title='GetHostMigrationsV1'>GetHostMigrationsV1</a> | Get host migration details. |
| <a href='Host-Migration#getmigrationdestinationsv1' title='GetMigrationDestinationsV1'>GetMigrationDestinationsV1</a> | Get destinations for a migration. |
| <a href='Host-Migration#migrationsactionsv1' title='MigrationsActionsV1'>MigrationsActionsV1</a> | Perform an action on a migration job. |
| <a href='Host-Migration#getmigrationsv1' title='GetMigrationsV1'>GetMigrationsV1</a> | Get migration job details. |
| <a href='Host-Migration#createmigrationv1' title='CreateMigrationV1'>CreateMigrationV1</a> | Create a device migration job. |
| <a href='Host-Migration#gethostmigrationidsv1' title='GetHostMigrationIDsV1'>GetHostMigrationIDsV1</a> | Query host migration IDs. |
| <a href='Host-Migration#getmigrationidsv1' title='GetMigrationIDsV1'>GetMigrationIDsV1</a> | Query migration jobs. |

> Back to [Table of Contents](#table-of-contents)

## Hosts
| Operation ID | Description |
| :--- | :--- |
| <a href='Hosts#combinedhiddendevicesbyfilter' title='CombinedHiddenDevicesByFilter'>CombinedHiddenDevicesByFilter</a> | Search for hidden hosts in your environment by platform, hostname, IP, and other criteria. Returns full device records. |
| <a href='Hosts#combineddevicesbyfilter' title='CombinedDevicesByFilter'>CombinedDevicesByFilter</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria. Returns full device records. |
| <a href='Hosts#querydeviceloginhistory' title='QueryDeviceLoginHistory'>QueryDeviceLoginHistory</a> | Retrieve details about recent login sessions for a set of devices. |
| <a href='Hosts#querydeviceloginhistoryv2' title='QueryDeviceLoginHistoryV2'>QueryDeviceLoginHistoryV2</a> | Retrieve details about recent interactive login sessions for a set of devices powered by the Host Timeline. A max of 10 device ids can be specified |
| <a href='Hosts#querygetnetworkaddresshistoryv1' title='QueryGetNetworkAddressHistoryV1'>QueryGetNetworkAddressHistoryV1</a> | Retrieve history of IP and MAC addresses of devices. |
| <a href='Hosts#performactionv2' title='PerformActionV2'>PerformActionV2</a> | Take various actions on the hosts in your environment. Contain or lift containment on a host. Delete or restore a host. |
| <a href='Hosts#updatedevicetags' title='UpdateDeviceTags'>UpdateDeviceTags</a> | Append or remove one or more Falcon Grouping Tags on one or more hosts. |
| <a href='Hosts#getdevicedetails' title='GetDeviceDetails'>GetDeviceDetails</a> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API |
| <a href='Hosts#getdevicedetailsv1' title='GetDeviceDetailsV1'>GetDeviceDetailsV1</a><BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API. (Max: __500__) |
| <a href='Hosts#getdevicedetailsv2' title='GetDeviceDetailsV2'>GetDeviceDetailsV2</a> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API. (Max: __100__) |
| <a href='Hosts#postdevicedetailsv2' title='PostDeviceDetailsV2'>PostDeviceDetailsV2</a> | Get details on one or more hosts by providing agent IDs (AID). You can get a host's agent IDs (AIDs) from the /devices/queries/devices/v1 endpoint, the Falcon console or the Streaming API. (Max: __5000__) |
| <a href='Hosts#entities_perform_action' title='entities_perform_action'>entities_perform_action</a> | Performs the specified action on the provided prevention policy IDs. |
| <a href='Hosts#getonlinestate_v1' title='GetOnlineState_V1'>GetOnlineState_V1</a> | Get the online status for one or more hosts by specifying each host’s unique ID. |
| <a href='Hosts#queryhiddendevices' title='QueryHiddenDevices'>QueryHiddenDevices</a> | Retrieve hidden hosts that match the provided filter criteria. |
| <a href='Hosts#querydevicesbyfilterscroll' title='QueryDevicesByFilterScroll'>QueryDevicesByFilterScroll</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria with continuous pagination capability (based on offset pointer which expires after 2 minutes with no maximum limit) |
| <a href='Hosts#querydevicesbyfilter' title='QueryDevicesByFilter'>QueryDevicesByFilter</a> | Search for hosts in your environment by platform, hostname, IP, and other criteria. |

> Back to [Table of Contents](#table-of-contents)

## Identity Protection
| Operation ID | Description |
| :--- | :--- |
| <a href='Identity-Protection#getsensoraggregates' title='GetSensorAggregates'>GetSensorAggregates</a> | Get sensor aggregates as specified via json in request body. |
| <a href='Identity-Protection#getsensordetails' title='GetSensorDetails'>GetSensorDetails</a> | Get details on one or more sensors by provdiing device IDs in a POST body. Supports up to a maximum of 5000 IDs. |
| <a href='Identity-Protection#querysensorsbyfilter' title='QuerySensorsByFilter'>QuerySensorsByFilter</a> | Search for sensors in your environment by hostname, IP, or other criteria. |
| <a href='Identity-Protection#api_preempt_proxy_post_graphql' title='api_preempt_proxy_post_graphql'>api_preempt_proxy_post_graphql</a> | Identity Protection GraphQL API. Allows to retrieve entities, timeline activities, identity-based incidents and security assessment. Allows to perform actions on entities and identity-based incidents. |
| <a href='Identity-Protection#get_policy_rules' title='get_policy_rules'>get_policy_rules</a> | Get policy rules. |
| <a href='Identity-Protection#post_policy_rules' title='post_policy_rules'>post_policy_rules</a> | Create policy rules. |
| <a href='Identity-Protection#delete_policy_rules' title='delete_policy_rules'>delete_policy_rules</a> | Delete policy rules. |
| <a href='Identity-Protection#get_policy_rules_query' title='get_policy_rules_query'>get_policy_rules_query</a> | Query policy rule IDs. |

> Back to [Table of Contents](#table-of-contents)

## Image Assessment Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Image-Assessment-Policies#readpolicies' title='ReadPolicies'>ReadPolicies</a> | Get all Image Assessment policies |
| <a href='Image-Assessment-Policies#createpolicies' title='CreatePolicies'>CreatePolicies</a> | Create Image Assessment policies |
| <a href='Image-Assessment-Policies#deletepolicy' title='DeletePolicy'>DeletePolicy</a> | Delete Image Assessment Policy by policy UUID |
| <a href='Image-Assessment-Policies#updatepolicies' title='UpdatePolicies'>UpdatePolicies</a> | Update Image Assessment Policy entities |
| <a href='Image-Assessment-Policies#readpolicyexclusions' title='ReadPolicyExclusions'>ReadPolicyExclusions</a> | Retrieve Image Assessment Policy Exclusion entities |
| <a href='Image-Assessment-Policies#updatepolicyexclusions' title='UpdatePolicyExclusions'>UpdatePolicyExclusions</a> | Update Image Assessment Policy Exclusion entities |
| <a href='Image-Assessment-Policies#readpolicygroups' title='ReadPolicyGroups'>ReadPolicyGroups</a> | Retrieve Image Assessment Policy Group entities |
| <a href='Image-Assessment-Policies#createpolicygroups' title='CreatePolicyGroups'>CreatePolicyGroups</a> | Create Image Assessment Policy Group entities |
| <a href='Image-Assessment-Policies#deletepolicygroup' title='DeletePolicyGroup'>DeletePolicyGroup</a> | Delete Image Assessment Policy Group entities |
| <a href='Image-Assessment-Policies#updatepolicygroups' title='UpdatePolicyGroups'>UpdatePolicyGroups</a> | Update Image Assessment Policy Group entities |
| <a href='Image-Assessment-Policies#updatepolicyprecedence' title='UpdatePolicyPrecedence'>UpdatePolicyPrecedence</a> | Update Image Assessment Policy precedence |

> Back to [Table of Contents](#table-of-contents)

## Incidents
| Operation ID | Description |
| :--- | :--- |
| <a href='Incidents#crowdscore' title='CrowdScore'>CrowdScore</a> | Query environment wide CrowdScore and return the entity data |
| <a href='Incidents#getbehaviors' title='GetBehaviors'>GetBehaviors</a> | Get details on behaviors by providing behavior IDs |
| <a href='Incidents#performincidentaction' title='PerformIncidentAction'>PerformIncidentAction</a> | Perform a set of actions on one or more incidents, such as adding tags or comments or updating the incident name or description |
| <a href='Incidents#getincidents' title='GetIncidents'>GetIncidents</a> | Get details on incidents by providing incident IDs |
| <a href='Incidents#querybehaviors' title='QueryBehaviors'>QueryBehaviors</a> | Search for behaviors by providing a FQL filter, sorting, and paging details |
| <a href='Incidents#queryincidents' title='QueryIncidents'>QueryIncidents</a> | Search for incidents by providing a FQL filter, sorting, and paging details |

> Back to [Table of Contents](#table-of-contents)

## Installation Tokens
| Operation ID | Description |
| :--- | :--- |
| <a href='Installation-Tokens#audit_events_read' title='audit_events_read'>audit_events_read</a> | Gets the details of one or more audit events by id. |
| <a href='Installation-Tokens#customer_settings_read' title='customer_settings_read'>customer_settings_read</a> | Check current installation token settings. |
| <a href='Installation-Tokens-Settings#customer_settings_update' title='customer_settings_update'>customer_settings_update</a> | Update installation token settings. |
| <a href='Installation-Tokens#tokens_read' title='tokens_read'>tokens_read</a> | Gets the details of one or more tokens by id. |
| <a href='Installation-Tokens#tokens_create' title='tokens_create'>tokens_create</a> | Creates a token. |
| <a href='Installation-Tokens#tokens_delete' title='tokens_delete'>tokens_delete</a> | Deletes a token immediately. To revoke a token, use PATCH /installation-tokens/entities/tokens/v1 instead. |
| <a href='Installation-Tokens#tokens_update' title='tokens_update'>tokens_update</a> | Updates one or more tokens. Use this endpoint to edit labels, change expiration, revoke, or restore. |
| <a href='Installation-Tokens#audit_events_query' title='audit_events_query'>audit_events_query</a> | Search for audit events by providing a FQL filter and paging details. |
| <a href='Installation-Tokens#tokens_query' title='tokens_query'>tokens_query</a> | Search for tokens by providing a FQL filter and paging details. |

> Back to [Table of Contents](#table-of-contents)

## Intel
| Operation ID | Description |
| :--- | :--- |
| <a href='Intel#querymalwareentities' title='QueryMalwareEntities'>QueryMalwareEntities</a> | Get malware entities that match provided FQL filters. |
| <a href='Intel#queryintelactorentities' title='QueryIntelActorEntities'>QueryIntelActorEntities</a> | Get info about actors that match provided FQL filters. |
| <a href='Intel#queryintelindicatorentities' title='QueryIntelIndicatorEntities'>QueryIntelIndicatorEntities</a> | Get info about indicators that match provided FQL filters. |
| <a href='Intel#queryintelreportentities' title='QueryIntelReportEntities'>QueryIntelReportEntities</a> | Get info about reports that match provided FQL filters. |
| <a href='Intel#getmalwaremitrereport' title='GetMalwareMitreReport'>GetMalwareMitreReport</a> | Export Mitre ATT&CK information for a given malware family. |
| <a href='Intel#getintelactorentities' title='GetIntelActorEntities'>GetIntelActorEntities</a> | Retrieve specific actors using their actor IDs. |
| <a href='Intel#getintelindicatorentities' title='GetIntelIndicatorEntities'>GetIntelIndicatorEntities</a> | Retrieve specific indicators using their indicator IDs. |
| <a href='Intel#getmalwareentities' title='GetMalwareEntities'>GetMalwareEntities</a> | Get malware entities for specified IDs. |
| <a href='Intel#getmitrereport' title='GetMitreReport'>GetMitreReport</a> | Export Mitre ATT&CK information for a given actor. |
| <a href='Intel#postmitreattacks' title='PostMitreAttacks'>PostMitreAttacks</a> | Retrieves report and observable IDs associated with the given actor and attacks. |
| <a href='Intel#getintelreportpdf' title='GetIntelReportPDF'>GetIntelReportPDF</a> | Return a Report PDF attachment |
| <a href='Intel#getintelreportentities' title='GetIntelReportEntities'>GetIntelReportEntities</a> | Retrieve specific reports using their report IDs. |
| <a href='Intel#getintelrulefile' title='GetIntelRuleFile'>GetIntelRuleFile</a> | Download earlier rule sets. |
| <a href='Intel#getlatestintelrulefile' title='GetLatestIntelRuleFile'>GetLatestIntelRuleFile</a> | Download the latest rule set. |
| <a href='Intel#getintelruleentities' title='GetIntelRuleEntities'>GetIntelRuleEntities</a> | Retrieve details for rule sets for the specified ids. |
| <a href='Intel#getvulnerabilities' title='GetVulnerabilities'>GetVulnerabilities</a> | Get vulnerabilities |
| <a href='Intel#queryintelactorids' title='QueryIntelActorIds'>QueryIntelActorIds</a> | Get actor IDs that match provided FQL filters. |
| <a href='Intel#querymalware' title='QueryMalware'>QueryMalware</a> | Get malware family names that match provided FQL filters. |
| <a href='Intel#querymitreattacksformalware' title='QueryMitreAttacksForMalware'>QueryMitreAttacksForMalware</a> | Gets MITRE tactics and techniques for the given malware. |
| <a href='Intel#querymitreattacks' title='QueryMitreAttacks'>QueryMitreAttacks</a> | Gets MITRE tactics and techniques for the given actor. |
| <a href='Intel#queryintelindicatorids' title='QueryIntelIndicatorIds'>QueryIntelIndicatorIds</a> | Get indicators IDs that match provided FQL filters. |
| <a href='Intel#queryintelreportids' title='QueryIntelReportIds'>QueryIntelReportIds</a> | Get report IDs that match provided FQL filters. |
| <a href='Intel#queryintelruleids' title='QueryIntelRuleIds'>QueryIntelRuleIds</a> | Search for rule IDs that match provided filter criteria. |
| <a href='Intel#queryvulnerabilities' title='QueryVulnerabilities'>QueryVulnerabilities</a> | Get vulnerabilities IDs |

> Back to [Table of Contents](#table-of-contents)

## Intelligence Feeds
| Operation ID | Description |
| :--- | :--- |
| <a href='Intelligence-Feeds#downloadfeedarchive' title='DownloadFeedArchive'>DownloadFeedArchive</a> | Downloads feed file contents as a zip archive. |
| <a href='Intelligence-Feeds#listfeedtypes' title='ListFeedTypes'>ListFeedTypes</a> | Lists the accessible feeds for a given customer. |
| <a href='Intelligence-Feeds#queryfeedarchives' title='QueryFeedArchives'>QueryFeedArchives</a> | Queries the accessible feeds for a customer. Returns a list of feed IDs which can be later downloaded. |

> Back to [Table of Contents](#table-of-contents)

## Intelligence Indicator Graph
| Operation ID | Description |
| :--- | :--- |
| <a href='Intelligence-Indicator-Graph#lookupindicators' title='LookupIndicators'>LookupIndicators</a> | Get indicators based on their value. |
| <a href='Intelligence-Indicator-Graph#getindicatoraggregates' title='GetIndicatorAggregates'>GetIndicatorAggregates</a> | Get indicator aggregates as specified via json in request body. |
| <a href='Intelligence-Indicator-Graph#searchindicators' title='SearchIndicators'>SearchIndicators</a> | Search indicators based on FQL filter. |

> Back to [Table of Contents](#table-of-contents)

## IOA Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='IOA-Exclusions#getioaexclusionsv1' title='getIOAExclusionsV1'>getIOAExclusionsV1</a> | Get a set of IOA Exclusions by specifying their IDs |
| <a href='IOA-Exclusions#createioaexclusionsv1' title='createIOAExclusionsV1'>createIOAExclusionsV1</a> | Create the IOA exclusions |
| <a href='IOA-Exclusions#deleteioaexclusionsv1' title='deleteIOAExclusionsV1'>deleteIOAExclusionsV1</a> | Delete the IOA exclusions by id |
| <a href='IOA-Exclusions#updateioaexclusionsv1' title='updateIOAExclusionsV1'>updateIOAExclusionsV1</a> | Update the IOA exclusions |
| <a href='IOA-Exclusions#queryioaexclusionsv1' title='queryIOAExclusionsV1'>queryIOAExclusionsV1</a> | Search for IOA exclusions. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_aggregates_v2' title='ss_ioa_exclusions_aggregates_v2'>ss_ioa_exclusions_aggregates_v2</a> | Get Self Service IOA Exclusion aggregates as specified via json in the request body. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_get_reports_v2' title='ss_ioa_exclusions_get_reports_v2'>ss_ioa_exclusions_get_reports_v2</a> | Create a report of Self Service IOA Exclusions scoped by the given filters. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_get_v2' title='ss_ioa_exclusions_get_v2'>ss_ioa_exclusions_get_v2</a> | Get the Self Service IOA Exclusions rules by id. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_create_v2' title='ss_ioa_exclusions_create_v2'>ss_ioa_exclusions_create_v2</a> | Create new Self Service IOA Exclusions. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_update_v2' title='ss_ioa_exclusions_update_v2'>ss_ioa_exclusions_update_v2</a> | Update the Self Service IOA Exclusions rule by id. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_delete_v2' title='ss_ioa_exclusions_delete_v2'>ss_ioa_exclusions_delete_v2</a> | Delete the Self Service IOA Exclusions rule by id. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_matched_rule_v2' title='ss_ioa_exclusions_matched_rule_v2'>ss_ioa_exclusions_matched_rule_v2</a> | Get Self Service IOA Exclusions rules for matched IFN/CLI for child, parent and grandparent. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_new_rules_v2' title='ss_ioa_exclusions_new_rules_v2'>ss_ioa_exclusions_new_rules_v2</a> | Get defaults for Self Service IOA Exclusions based on provided IFN/CLI for child, parent and grandparent. |
| <a href='IOA-Exclusions#ss_ioa_exclusions_search_v2' title='ss_ioa_exclusions_search_v2'>ss_ioa_exclusions_search_v2</a> | Search for Self Service IOA Exclusions. |

> Back to [Table of Contents](#table-of-contents)

## IOC
| Operation ID | Description |
| :--- | :--- |
| <a href='IOC#indicator_get_device_count_v1' title='indicator_get_device_count_v1'>indicator_get_device_count_v1</a> | Get the number of devices the indicator has run on |
| <a href='IOC#indicator_aggregate_v1' title='indicator_aggregate_v1'>indicator_aggregate_v1</a> | Get Indicators aggregates as specified via json in the request body. |
| <a href='IOC#indicator_combined_v1' title='indicator_combined_v1'>indicator_combined_v1</a> | Get Combined for Indicators. |
| <a href='IOC#action_get_v1' title='action_get_v1'>action_get_v1</a> | Get Actions by ids. |
| <a href='IOC#getindicatorsreport' title='GetIndicatorsReport'>GetIndicatorsReport</a> | Launch an indicators report creation job |
| <a href='IOC#indicator_get_v1' title='indicator_get_v1'>indicator_get_v1</a> | Get Indicators by ids. |
| <a href='IOC#indicator_create_v1' title='indicator_create_v1'>indicator_create_v1</a> | Create Indicators. |
| <a href='IOC#indicator_delete_v1' title='indicator_delete_v1'>indicator_delete_v1</a> | Delete Indicators by ids. |
| <a href='IOC#indicator_update_v1' title='indicator_update_v1'>indicator_update_v1</a> | Update Indicators. |
| <a href='IOC#action_query_v1' title='action_query_v1'>action_query_v1</a> | Query Actions. |
| <a href='IOC#indicator_get_devices_ran_on_v1' title='indicator_get_devices_ran_on_v1'>indicator_get_devices_ran_on_v1</a> | Get the IDs of devices the indicator has run on |
| <a href='IOC#indicator_get_processes_ran_on_v1' title='indicator_get_processes_ran_on_v1'>indicator_get_processes_ran_on_v1</a> | Get the number of processes the indicator has run on |
| <a href='IOC#indicator_search_v1' title='indicator_search_v1'>indicator_search_v1</a> | Search for Indicators. |
| <a href='IOCs#devicescount' title='DevicesCount'>DevicesCount</a> | Number of hosts in your customer account that have observed a given custom IOC |
| <a href='IOCs#devicesranon' title='DevicesRanOn'>DevicesRanOn</a> | Find hosts that have observed a given custom IOC. For details about those hosts, use [GetDeviceDetails](#hosts) |
| <a href='IOCs#processesranon' title='ProcessesRanOn'>ProcessesRanOn</a> | Search for processes associated with a custom IOC |
| <a href='IOCs#entities_processes' title='entities_processes'>entities_processes</a> | For the provided ProcessID retrieve the process details |
| <a href='IOC#ioc_type_query_v1' title='ioc_type_query_v1'>ioc_type_query_v1</a> | Query IOC Types. |
| <a href='IOC#platform_query_v1' title='platform_query_v1'>platform_query_v1</a> | Query Platforms. |
| <a href='IOC#severity_query_v1' title='severity_query_v1'>severity_query_v1</a> | Query Severities. |


> Back to [Table of Contents](#table-of-contents)

## IOCs
> ![Deprecated](https://img.shields.io/badge/-deprecated-red)
> This service collection has been deprecated.

| Operation ID | Description |
| :--- | :--- |
| <a href='IOCs#devicescount' title='DevicesCount'>DevicesCount</a> | Number of hosts in your customer account that have observed a given custom IOC |
| <a href='IOCs#getioc' title='GetIOC'>GetIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_get_v1](IOC#indicator_get_v1) operation and is no longer used. |
| <a href='IOCs#createioc' title='CreateIOC'>CreateIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_create_v1](IOC#indicator_create_v1) operation and is no longer used. |
| <a href='IOCs#deleteioc' title='DeleteIOC'>DeleteIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_delete_v1](IOC#indicator_delete_v1) operation and is no longer used. |
| <a href='IOCs#updateioc' title='UpdateIOC'>UpdateIOC</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_update_v1](IOC#indicator_update_v1) operation and is no longer used. |
| <a href='IOCs#devicesranon' title='DevicesRanOn'>DevicesRanOn</a> | Find hosts that have observed a given custom IOC. For details about those hosts, use [GetDeviceDetails](#hosts) |
| <a href='IOCs#queryiocs' title='QueryIOCs'>QueryIOCs</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | This operation has been superseded by the [IOC.indicator_search_v1](IOC#indicator_search_v1) operation and is no longer used. |
| <a href='IOCs#processesranon' title='ProcessesRanOn'>ProcessesRanOn</a> | Search for processes associated with a custom IOC |
| <a href='IOCs#entities_processes' title='entities_processes'>entities_processes</a> | For the provided ProcessID retrieve the process details |

> Back to [Table of Contents](#table-of-contents)

## IT Automation
| Operation ID | Description |
| :--- | :--- |
| <a href='IT-Automation#itautomationcombinedscheduledtasks' title='ITAutomationCombinedScheduledTasks'>ITAutomationCombinedScheduledTasks</a> | Returns full details of scheduled tasks matching the filter query parameter |
| <a href='IT-Automation#itautomationcanceltaskexecution' title='ITAutomationCancelTaskExecution'>ITAutomationCancelTaskExecution</a> | Cancel a task execution |
| <a href='IT-Automation#itautomationcreatepolicy' title='ITAutomationCreatePolicy'>ITAutomationCreatePolicy</a> | Create a policy |
| <a href='IT-Automation#itautomationcreatescheduledtask' title='ITAutomationCreateScheduledTask'>ITAutomationCreateScheduledTask</a> | Create a scheduled task |
| <a href='IT-Automation#itautomationcreatetask' title='ITAutomationCreateTask'>ITAutomationCreateTask</a> | Create a task |
| <a href='IT-Automation#itautomationcreatetaskgroup' title='ITAutomationCreateTaskGroup'>ITAutomationCreateTaskGroup</a> | Create a task group |
| <a href='IT-Automation#itautomationcreateusergroup' title='ITAutomationCreateUserGroup'>ITAutomationCreateUserGroup</a> | Create a user group |
| <a href='IT-Automation#itautomationdeletepolicy' title='ITAutomationDeletePolicy'>ITAutomationDeletePolicy</a> | Delete a policy |
| <a href='IT-Automation#itautomationdeletescheduledtasks' title='ITAutomationDeleteScheduledTasks'>ITAutomationDeleteScheduledTasks</a> | Delete scheduled tasks |
| <a href='IT-Automation#itautomationdeletetask' title='ITAutomationDeleteTask'>ITAutomationDeleteTask</a> | Delete a task |
| <a href='IT-Automation#itautomationdeletetaskgroups' title='ITAutomationDeleteTaskGroups'>ITAutomationDeleteTaskGroups</a> | Delete task groups |
| <a href='IT-Automation#itautomationdeleteusergroup' title='ITAutomationDeleteUserGroup'>ITAutomationDeleteUserGroup</a> | Delete a user group |
| <a href='IT-Automation#itautomationgetassociatedtasks' title='ITAutomationGetAssociatedTasks'>ITAutomationGetAssociatedTasks</a> | Retrieve tasks associated with the provided file ID |
| <a href='IT-Automation#itautomationgetexecutionresults' title='ITAutomationGetExecutionResults'>ITAutomationGetExecutionResults</a> | Retrieve execution results |
| <a href='IT-Automation#itautomationgetexecutionresultssearchstatus' title='ITAutomationGetExecutionResultsSearchStatus'>ITAutomationGetExecutionResultsSearchStatus</a> | Retrieve execution results search status |
| <a href='IT-Automation#itautomationgetpolicies' title='ITAutomationGetPolicies'>ITAutomationGetPolicies</a> | Retrieve policies |
| <a href='IT-Automation#itautomationgetscheduledtasks' title='ITAutomationGetScheduledTasks'>ITAutomationGetScheduledTasks</a> | Retrieve scheduled tasks |
| <a href='IT-Automation#itautomationgettaskexecution' title='ITAutomationGetTaskExecution'>ITAutomationGetTaskExecution</a> | Retrieve a task execution |
| <a href='IT-Automation#itautomationgettaskexecutionhoststatus' title='ITAutomationGetTaskExecutionHostStatus'>ITAutomationGetTaskExecutionHostStatus</a> | Retrieve task execution host status |
| <a href='IT-Automation#itautomationgettaskexecutionsbyquery' title='ITAutomationGetTaskExecutionsByQuery'>ITAutomationGetTaskExecutionsByQuery</a> | Retrieve task executions by query |
| <a href='IT-Automation#itautomationgettaskgroups' title='ITAutomationGetTaskGroups'>ITAutomationGetTaskGroups</a> | Retrieve task groups |
| <a href='IT-Automation#itautomationgettaskgroupsbyquery' title='ITAutomationGetTaskGroupsByQuery'>ITAutomationGetTaskGroupsByQuery</a> | Retrieve task groups by query |
| <a href='IT-Automation#itautomationgettasks' title='ITAutomationGetTasks'>ITAutomationGetTasks</a> | Retrieve tasks |
| <a href='IT-Automation#itautomationgettasksbyquery' title='ITAutomationGetTasksByQuery'>ITAutomationGetTasksByQuery</a> | Retrieve tasks by query |
| <a href='IT-Automation#itautomationgetusergroup' title='ITAutomationGetUserGroup'>ITAutomationGetUserGroup</a> | Retrieve a user group |
| <a href='IT-Automation#itautomationquerypolicies' title='ITAutomationQueryPolicies'>ITAutomationQueryPolicies</a> | Query policies |
| <a href='IT-Automation#itautomationreruntaskexecution' title='ITAutomationRerunTaskExecution'>ITAutomationRerunTaskExecution</a> | Rerun a task execution |
| <a href='IT-Automation#itautomationrunlivequery' title='ITAutomationRunLiveQuery'>ITAutomationRunLiveQuery</a> | Run a live query |
| <a href='IT-Automation#itautomationsearchscheduledtasks' title='ITAutomationSearchScheduledTasks'>ITAutomationSearchScheduledTasks</a> | Search scheduled tasks |
| <a href='IT-Automation#itautomationsearchtaskexecutions' title='ITAutomationSearchTaskExecutions'>ITAutomationSearchTaskExecutions</a> | Search task executions |
| <a href='IT-Automation#itautomationsearchtaskgroups' title='ITAutomationSearchTaskGroups'>ITAutomationSearchTaskGroups</a> | Search task groups |
| <a href='IT-Automation#itautomationsearchtasks' title='ITAutomationSearchTasks'>ITAutomationSearchTasks</a> | Search tasks |
| <a href='IT-Automation#itautomationsearchusergroup' title='ITAutomationSearchUserGroup'>ITAutomationSearchUserGroup</a> | Search user groups |
| <a href='IT-Automation#itautomationstartexecutionresultssearch' title='ITAutomationStartExecutionResultsSearch'>ITAutomationStartExecutionResultsSearch</a> | Start an execution results search |
| <a href='IT-Automation#itautomationstarttaskexecution' title='ITAutomationStartTaskExecution'>ITAutomationStartTaskExecution</a> | Start a task execution |
| <a href='IT-Automation#itautomationupdatepolicies' title='ITAutomationUpdatePolicies'>ITAutomationUpdatePolicies</a> | Update policies |
| <a href='IT-Automation#itautomationupdatepoliciesprecedence' title='ITAutomationUpdatePoliciesPrecedence'>ITAutomationUpdatePoliciesPrecedence</a> | Update policies precedence |
| <a href='IT-Automation#itautomationupdatepolicyhostgroups' title='ITAutomationUpdatePolicyHostGroups'>ITAutomationUpdatePolicyHostGroups</a> | Update policy host groups |
| <a href='IT-Automation#itautomationupdatescheduledtask' title='ITAutomationUpdateScheduledTask'>ITAutomationUpdateScheduledTask</a> | Update a scheduled task |
| <a href='IT-Automation#itautomationupdatetask' title='ITAutomationUpdateTask'>ITAutomationUpdateTask</a> | Update a task |
| <a href='IT-Automation#itautomationupdatetaskgroup' title='ITAutomationUpdateTaskGroup'>ITAutomationUpdateTaskGroup</a> | Update a task group |
| <a href='IT-Automation#itautomationupdateusergroup' title='ITAutomationUpdateUserGroup'>ITAutomationUpdateUserGroup</a> | Update a user group |



> Back to [Table of Contents](#table-of-contents)


## Kubernetes Protection
| Operation ID | Description |
| :--- | :--- |
| <a href='Kubernetes-Protection#readclustersbydaterangecount' title='ReadClustersByDateRangeCount'>ReadClustersByDateRangeCount</a> | Retrieve clusters by date range counts |
| <a href='Kubernetes-Protection#readclustersbykubernetesversioncount' title='ReadClustersByKubernetesVersionCount'>ReadClustersByKubernetesVersionCount</a> | Bucket clusters by kubernetes version |
| <a href='Kubernetes-Protection#readclustersbystatuscount' title='ReadClustersByStatusCount'>ReadClustersByStatusCount</a> | Bucket clusters by status |
| <a href='Kubernetes-Protection#readclustercount' title='ReadClusterCount'>ReadClusterCount</a> | Retrieve cluster counts |
| <a href='Kubernetes-Protection#readcontainersbydaterangecount' title='ReadContainersByDateRangeCount'>ReadContainersByDateRangeCount</a> | Retrieve containers by date range counts |
| <a href='Kubernetes-Protection#readcontainercountbyregistry' title='ReadContainerCountByRegistry'>ReadContainerCountByRegistry</a> | Retrieve top container image registries |
| <a href='Kubernetes-Protection#findcontainerscountaffectedbyzerodayvulnerabilities' title='FindContainersCountAffectedByZeroDayVulnerabilities'>FindContainersCountAffectedByZeroDayVulnerabilities</a> | Retrieve containers count affected by zero day vulnerabilities |
| <a href='Kubernetes-Protection#readvulnerablecontainerimagecount' title='ReadVulnerableContainerImageCount'>ReadVulnerableContainerImageCount</a> | Retrieve count of vulnerable images running on containers |
| <a href='Kubernetes-Protection#readcontainercount' title='ReadContainerCount'>ReadContainerCount</a> | Retrieve container counts |
| <a href='Kubernetes-Protection#findcontainersbycontainerruntimeversion' title='FindContainersByContainerRunTimeVersion'>FindContainersByContainerRunTimeVersion</a> | Retrieve containers by container_runtime_version |
| <a href='Kubernetes-Protection#groupcontainersbymanaged' title='GroupContainersByManaged'>GroupContainersByManaged</a> | Group the containers by Managed |
| <a href='Kubernetes-Protection#readcontainerimagedetectionscountbydate' title='ReadContainerImageDetectionsCountByDate'>ReadContainerImageDetectionsCountByDate</a> | Retrieve count of image assessment detections on running containers over a period of time |
| <a href='Kubernetes-Protection#readcontainerimagesbystate' title='ReadContainerImagesByState'>ReadContainerImagesByState</a> | Retrieve count of image states running on containers |
| <a href='Kubernetes-Protection#readcontainerssensorcoverage' title='ReadContainersSensorCoverage'>ReadContainersSensorCoverage</a> | Bucket containers by agent type and calculate sensor coverage |
| <a href='Kubernetes-Protection#readcontainervulnerabilitiesbyseveritycount' title='ReadContainerVulnerabilitiesBySeverityCount'>ReadContainerVulnerabilitiesBySeverityCount</a> | Retrieve container vulnerabilities by severity counts |
| <a href='Kubernetes-Protection#readdeploymentsbydaterangecount' title='ReadDeploymentsByDateRangeCount'>ReadDeploymentsByDateRangeCount</a> | Retrieve deployments by date range counts |
| <a href='Kubernetes-Protection#readdeploymentcount' title='ReadDeploymentCount'>ReadDeploymentCount</a> | Retrieve deployment counts |
| <a href='Kubernetes-Protection#readclusterenrichment' title='ReadClusterEnrichment'>ReadClusterEnrichment</a> | Retrieve cluster enrichment data |
| <a href='Kubernetes-Protection#readcontainerenrichment' title='ReadContainerEnrichment'>ReadContainerEnrichment</a> | Retrieve container enrichment data |
| <a href='Kubernetes-Protection#readdeploymentenrichment' title='ReadDeploymentEnrichment'>ReadDeploymentEnrichment</a> | Retrieve deployment enrichment data |
| <a href='Kubernetes-Protection#readpodenrichment' title='ReadPodEnrichment'>ReadPodEnrichment</a> | Retrieve pod enrichment data |
| <a href='Kubernetes-Protection#readnamespacesbydaterangecount' title='ReadNamespacesByDateRangeCount'>ReadNamespacesByDateRangeCount</a> | Retrieve namespaces by date range counts |
| <a href='Kubernetes-Protection#readnamespacecount' title='ReadNamespaceCount'>ReadNamespaceCount</a> | Retrieve namespace counts |
| <a href='Kubernetes-Protection#readnodeenrichment' title='ReadNodeEnrichment'>ReadNodeEnrichment</a> | Retrieve node enrichment data |
| <a href='Kubernetes-Protection#readdistinctcontainerimagecount' title='ReadDistinctContainerImageCount'>ReadDistinctContainerImageCount</a> | Retrieve count of distinct images running on containers |
| <a href='Kubernetes-Protection#readcontainerimagesbymostused' title='ReadContainerImagesByMostUsed'>ReadContainerImagesByMostUsed</a> | Bucket container by image-digest |
| <a href='Kubernetes-Protection#readkubernetesiombydaterange' title='ReadKubernetesIomByDateRange'>ReadKubernetesIomByDateRange</a> | Returns the count of Kubernetes IOMs by the date. by default it's for 7 days. |
| <a href='Kubernetes-Protection#readkubernetesiomcount' title='ReadKubernetesIomCount'>ReadKubernetesIomCount</a> | Returns the total count of Kubernetes IOMs over the past seven days |
| <a href='Kubernetes-Protection#readnodesbycloudcount' title='ReadNodesByCloudCount'>ReadNodesByCloudCount</a> | Bucket nodes by cloud providers |
| <a href='Kubernetes-Protection#readnodesbycontainerengineversioncount' title='ReadNodesByContainerEngineVersionCount'>ReadNodesByContainerEngineVersionCount</a> | Bucket nodes by their container engine version |
| <a href='Kubernetes-Protection#readnodesbydaterangecount' title='ReadNodesByDateRangeCount'>ReadNodesByDateRangeCount</a> | Retrieve nodes by date range counts |
| <a href='Kubernetes-Protection#readnodecount' title='ReadNodeCount'>ReadNodeCount</a> | Retrieve node counts |
| <a href='Kubernetes-Protection#readpodsbydaterangecount' title='ReadPodsByDateRangeCount'>ReadPodsByDateRangeCount</a> | Retrieve pods by date range counts |
| <a href='Kubernetes-Protection#readpodcount' title='ReadPodCount'>ReadPodCount</a> | Retrieve pod counts |
| <a href='Kubernetes-Protection#readclustercombined' title='ReadClusterCombined'>ReadClusterCombined</a> | Retrieve kubernetes clusters identified by the provided filter criteria |
| <a href='Kubernetes-Protection#readclustercombinedv2' title='ReadClusterCombinedV2'>ReadClusterCombinedV2</a> | Retrieve kubernetes clusters identified by the provided filter criteria |
| <a href='Kubernetes-Protection#readrunningcontainerimages' title='ReadRunningContainerImages'>ReadRunningContainerImages</a> | Retrieve images on running containers |
| <a href='Kubernetes-Protection#readcontainercombined' title='ReadContainerCombined'>ReadContainerCombined</a> | Retrieve containers identified by the provided filter criteria |
| <a href='Kubernetes-Protection#readdeploymentcombined' title='ReadDeploymentCombined'>ReadDeploymentCombined</a> | Retrieve kubernetes deployments identified by the provided filter criteria |
| <a href='Kubernetes-Protection#searchandreadkubernetesiomentities' title='SearchAndReadKubernetesIomEntities'>SearchAndReadKubernetesIomEntities</a> | Search Kubernetes IOM by the provided search criteria |
| <a href='Kubernetes-Protection#readnodecombined' title='ReadNodeCombined'>ReadNodeCombined</a> | Retrieve kubernetes nodes identified by the provided filter criteria |
| <a href='Kubernetes-Protection#readpodcombined' title='ReadPodCombined'>ReadPodCombined</a> | Retrieve kubernetes pods identified by the provided filter criteria |
| <a href='Kubernetes-Protection#postsearchkubernetesiomentities' title='PostSearchKubernetesIOMEntities'>PostSearchKubernetesIOMEntities</a> | Search for Kubernetes IOM entities using POST request with filter criteria. |
| <a href='Kubernetes-Protection#readkubernetesiomentities' title='ReadKubernetesIomEntities'>ReadKubernetesIomEntities</a> | Retrieve Kubernetes IOM entities identified by the provided IDs |
| <a href='Kubernetes-Protection#searchkubernetesioms' title='SearchKubernetesIoms'>SearchKubernetesIoms</a> | Search Kubernetes IOMs by the provided search criteria. this endpoint returns a list of Kubernetes IOM UUIDs matching the query |
| <a href='Kubernetes-Protection#getawsaccounts' title='GetAWSAccounts'>GetAWSAccounts</a> | Provides a list of AWS accounts. |
| <a href='Kubernetes-Protection#createawsaccount' title='CreateAWSAccount'>CreateAWSAccount</a> | Creates a new AWS account in our system for a customer and generates the installation script |
| <a href='Kubernetes-Protection#deleteawsaccounts' title='DeleteAWSAccounts'>DeleteAWSAccounts</a> | Delete AWS accounts. |
| <a href='Kubernetes-Protection#updateawsaccount' title='UpdateAWSAccount'>UpdateAWSAccount</a> | Updates the AWS account per the query parameters provided |
| <a href='Kubernetes-Protection#listazureaccounts' title='ListAzureAccounts'>ListAzureAccounts</a> | Provides the azure subscriptions registered to Kubernetes Protection |
| <a href='Kubernetes-Protection#createazuresubscription' title='CreateAzureSubscription'>CreateAzureSubscription</a> | Creates a new Azure Subscription in our system |
| <a href='Kubernetes-Protection#deleteazuresubscription' title='DeleteAzureSubscription'>DeleteAzureSubscription</a> | Deletes a new Azure Subscription in our system |
| <a href='Kubernetes-Protection#getlocations' title='GetLocations'>GetLocations</a> | Provides the cloud locations acknowledged by the Kubernetes Protection service |
| <a href='Kubernetes-Protection#getcombinedcloudclusters' title='GetCombinedCloudClusters'>GetCombinedCloudClusters</a> | Return a combined list of provisioned cloud accounts and known kubernetes clusters. |
| <a href='Kubernetes-Protection#getazuretenantconfig' title='GetAzureTenantConfig'>GetAzureTenantConfig</a> | Return the azure tenant config. |
| <a href='Kubernetes-Protection#getstaticscripts' title='GetStaticScripts'>GetStaticScripts</a> | Gets static bash scripts that are used during registration. |
| <a href='Kubernetes-Protection#getazuretenantids' title='GetAzureTenantIDs'>GetAzureTenantIDs</a> | Provides all the azure subscriptions and tenants. |
| <a href='Kubernetes-Protection#getazureinstallscripts' title='GetAzureInstallScript'>GetAzureInstallScript</a> | Provides the script to run for a given tenant id and subscription IDs. |
| <a href='Kubernetes-Protection#gethelmvaluesyaml' title='GetHelmValuesYaml'>GetHelmValuesYaml</a> | Provides a sample Helm values.yaml file for a customer to install alongside the agent Helm chart |
| <a href='Kubernetes-Protection#regenerateapikey' title='RegenerateAPIKey'>RegenerateAPIKey</a> | Regenerate API key for docker registry integrations |
| <a href='Kubernetes-Protection#getclusters' title='GetClusters'>GetClusters</a> | Provides the clusters acknowledged by the Kubernetes Protection service |
| <a href='Kubernetes-Protection#triggerscan' title='TriggerScan'>TriggerScan</a> | Triggers a dry run or a full scan of a customer's kubernetes footprint |
| <a href='Kubernetes-Protection#patchazureserviceprincipal' title='PatchAzureServicePrincipal'>PatchAzureServicePrincipal</a> | Adds the client ID for the given tenant ID to our system |

> Back to [Table of Contents](#table-of-contents)

## Kubernetes Container Compliance
| Operation ID | Description |
| :--- | :--- |
| <a href='Kubernetes-Container-Compliance#aggregateassessmentsgroupedbyclustersv2' title='AggregateAssessmentsGroupedByClustersV2'>AggregateAssessmentsGroupedByClustersV2</a> | Returns cluster details along with aggregated assessment results organized by cluster, including pass/fail assessment counts for various asset types. |
| <a href='Kubernetes-Container-Compliance#aggregatecompliancebyassettype' title='AggregateComplianceByAssetType'>AggregateComplianceByAssetType</a> | Provides aggregated compliance assessment metrics and rule status information, organized by asset type. |
| <a href='Kubernetes-Container-Compliance#aggregatecompliancebyclustertype' title='AggregateComplianceByClusterType'>AggregateComplianceByClusterType</a> | Provides aggregated compliance assessment metrics and rule status information, organized by Kubernetes cluster type. |
| <a href='Kubernetes-Container-Compliance#aggregatecompliancebyframework' title='AggregateComplianceByFramework'>AggregateComplianceByFramework</a> | Provides aggregated compliance assessment metrics and rule status information, organized by compliance framework. |
| <a href='Kubernetes-Container-Compliance#aggregatefailedrulesbyclustersv3' title='AggregateFailedRulesByClustersV3'>AggregateFailedRulesByClustersV3</a> | Retrieves the most non-compliant clusters, ranked in descending order based on the number of failed compliance rules across severity levels (critical, high, medium, and low). |
| <a href='Kubernetes-Container-Compliance#aggregateassessmentsgroupedbyrulesv2' title='AggregateAssessmentsGroupedByRulesV2'>AggregateAssessmentsGroupedByRulesV2</a> | Returns rule details along with aggregated assessment results organized by compliance rule, including pass/fail assessment counts. |
| <a href='Kubernetes-Container-Compliance#aggregatetopfailedimages' title='AggregateTopFailedImages'>AggregateTopFailedImages</a> | Retrieves the most non-compliant container images, ranked in descending order based on the number of failed assessments across severity levels (critical, high, medium, and low). |
| <a href='Kubernetes-Container-Compliance#combinedimagesfindings' title='CombinedImagesFindings'>CombinedImagesFindings</a> | Returns detailed compliance assessment results for container images, providing the information needed to identify compliance violations. |
| <a href='Kubernetes-Container-Compliance#combinednodesfindings' title='CombinedNodesFindings'>CombinedNodesFindings</a> | Returns detailed compliance assessment results for kubernetes nodes, providing the information needed to identify compliance violations. |
| <a href='Kubernetes-Container-Compliance#getrulesmetadatabyid' title='getRulesMetadataByID'>getRulesMetadataByID</a> | Retrieve detailed compliance rule information by ID. Includes descriptions, remediation steps, and audit procedures by specifying rule identifiers. |

> Back to [Table of Contents](#table-of-contents)

## Maintenance Token
| Operation ID | Description |
| :--- | :--- |
| <a href='Maintenance-Token#incrementuninstalltoken' title='incrementUninstallToken'>incrementUninstallToken</a> | Increment a bulk maintenance token. |

> Back to [Table of Contents](#table-of-contents)

## MalQuery
| Operation ID | Description |
| :--- | :--- |
| <a href='Malquery#getmalqueryquotasv1' title='GetMalQueryQuotasV1'>GetMalQueryQuotasV1</a> | Get information about search and download quotas in your environment |
| <a href='Malquery#postmalqueryfuzzysearchv1' title='PostMalQueryFuzzySearchV1'>PostMalQueryFuzzySearchV1</a> | Search Falcon MalQuery quickly, but with more potential for false positives. Search for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. |
| <a href='Malquery#getmalquerydownloadv1' title='GetMalQueryDownloadV1'>GetMalQueryDownloadV1</a> | Download a file indexed by MalQuery. Specify the file using its SHA256. Only one file is supported at this time |
| <a href='Malquery#getmalquerymetadatav1' title='GetMalQueryMetadataV1'>GetMalQueryMetadataV1</a> | Retrieve indexed files metadata by their hash |
| <a href='Malquery#getmalqueryrequestv1' title='GetMalQueryRequestV1'>GetMalQueryRequestV1</a> | Check the status and results of an asynchronous request, such as hunt or exact-search. Supports a single request id at this time. |
| <a href='Malquery#getmalqueryentitiessamplesfetchv1' title='GetMalQueryEntitiesSamplesFetchV1'>GetMalQueryEntitiesSamplesFetchV1</a> | Fetch a zip archive with password 'infected' containing the samples. Call this once the /entities/samples-multidownload request has finished processing |
| <a href='Malquery#postmalqueryentitiessamplesmultidownloadv1' title='PostMalQueryEntitiesSamplesMultidownloadV1'>PostMalQueryEntitiesSamplesMultidownloadV1</a> | Schedule samples for download. Use the result id with the /request endpoint to check if the download is ready after which you can call the /entities/samples-fetch to get the zip |
| <a href='Malquery#postmalqueryexactsearchv1' title='PostMalQueryExactSearchV1'>PostMalQueryExactSearchV1</a> | Search Falcon MalQuery for a combination of hex patterns and strings in order to identify samples based upon file content at byte level granularity. You can filter results on criteria such as file type, file size and first seen date. Returns a request id which can be used with the /request endpoint |
| <a href='Malquery#postmalqueryhuntv1' title='PostMalQueryHuntV1'>PostMalQueryHuntV1</a> | Schedule a YARA-based search for execution. Returns a request id which can be used with the /request endpoint |

> Back to [Table of Contents](#table-of-contents)

## Message Center
| Operation ID | Description |
| :--- | :--- |
| <a href='Message-Center#aggregatecases' title='AggregateCases'>AggregateCases</a> | Retrieve aggregate case values based on the matched filter |
| <a href='Message-Center#getcaseactivitybyids' title='GetCaseActivityByIds'>GetCaseActivityByIds</a> | Retrieve activities for given id's |
| <a href='Message-Center#caseaddactivity' title='CaseAddActivity'>CaseAddActivity</a> | Add an activity to case. Only activities of type comment are allowed via API |
| <a href='Message-Center#casedownloadattachment' title='CaseDownloadAttachment'>CaseDownloadAttachment</a> | retrieves an attachment for the case, given the attachment id |
| <a href='Message-Center#caseaddattachment' title='CaseAddAttachment'>CaseAddAttachment</a> | Upload an attachment for the case. |
| <a href='Message-Center#createcase' title='CreateCase'>CreateCase</a> | create a new case |
| <a href='Message-Center#createcasev2' title='CreateCaseV2'>CreateCaseV2</a> | create a new case |
| <a href='Message-Center#updatecase' title='UpdateCase'>UpdateCase</a> | update an existing case |
| <a href='Message-Center#getcaseentitiesbyids' title='GetCaseEntitiesByIDs'>GetCaseEntitiesByIDs</a> | Retrieve message center cases |
| <a href='Message-Center#queryactivitybycaseid' title='QueryActivityByCaseID'>QueryActivityByCaseID</a> | Retrieve activities id's for a case |
| <a href='Message-Center#querycasesidsbyfilter' title='QueryCasesIdsByFilter'>QueryCasesIdsByFilter</a> | Retrieve case id's that match the provided filter criteria |

> Back to [Table of Contents](#table-of-contents)

## ML Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='Ml-Exclusions#getmlexclusionsv1' title='getMLExclusionsV1'>getMLExclusionsV1</a> | Get a set of ML Exclusions by specifying their IDs |
| <a href='Ml-Exclusions#createmlexclusionsv1' title='createMLExclusionsV1'>createMLExclusionsV1</a> | Create the ML exclusions |
| <a href='Ml-Exclusions#deletemlexclusionsv1' title='deleteMLExclusionsV1'>deleteMLExclusionsV1</a> | Delete the ML exclusions by id |
| <a href='Ml-Exclusions#updatemlexclusionsv1' title='updateMLExclusionsV1'>updateMLExclusionsV1</a> | Update the ML exclusions |
| <a href='Ml-Exclusions#querymlexclusionsv1' title='queryMLExclusionsV1'>queryMLExclusionsV1</a> | Search for ML exclusions. |
| <a href='Ml-Exclusions#exclusions_aggregates_v2' title='exclusions_aggregates_v2'>exclusions_aggregates_v2</a> | Get exclusion aggregates as specified via json in request body. |
| <a href='Ml-Exclusions#exclusions_get_all_v2' title='exclusions_get_all_v2'>exclusions_get_all_v2</a> | Get all exclusions. |
| <a href='Ml-Exclusions#exclusions_perform_action_v2' title='exclusions_perform_action_v2'>exclusions_perform_action_v2</a> | Actions used to manipulate the content of exclusions, with ancestor fields. |
| <a href='Ml-Exclusions#exclusions_get_reports_v2' title='exclusions_get_reports_v2'>exclusions_get_reports_v2</a> | Create a report of ML exclusions scoped by the given filters. |
| <a href='Ml-Exclusions#exclusions_get_v2' title='exclusions_get_v2'>exclusions_get_v2</a> | Get the exclusions by id, with ancestor fields. |
| <a href='Ml-Exclusions#exclusions_create_v2' title='exclusions_create_v2'>exclusions_create_v2</a> | Create the exclusions, with ancestor fields. |
| <a href='Ml-Exclusions#exclusions_update_v2' title='exclusions_update_v2'>exclusions_update_v2</a> | Update the exclusions by id, with ancestor fields. |
| <a href='Ml-Exclusions#exclusions_delete_v2' title='exclusions_delete_v2'>exclusions_delete_v2</a> | Delete the exclusions by id, with ancestor fields. |
| <a href='Ml-Exclusions#exclusions_search_v2' title='exclusions_search_v2'>exclusions_search_v2</a> | Search for exclusions, with ancestor fields. |

> Back to [Table of Contents](#table-of-contents)

## Mobile Enrollment
| Operation ID | Description |
| :--- | :--- |
| <a href='Mobile-Enrollment#requestdeviceenrollmentv3' title='RequestDeviceEnrollmentV3'>RequestDeviceEnrollmentV3</a> | Trigger on-boarding process for a mobile device. |
| <a href='Mobile-Enrollment#requestdeviceenrollmentv4' title='RequestDeviceEnrollmentV4'>RequestDeviceEnrollmentV4</a> | Trigger on-boarding process for a mobile device. |

> Back to [Table of Contents](#table-of-contents)

## MSSP (Flight Control)
| Operation ID | Description |
| :--- | :--- |
| <a href='MSSP#getchildrenv2' title='getChildrenV2'>getChildrenV2</a> | Get link to child customer by child CID(s) |
| <a href='MSSP#getchildren' title='getChildren'>getChildren</a> | Get link to child customer by child CID(s) |
| <a href='MSSP#getcidgroupmembersby' title='getCIDGroupMembersBy'>getCIDGroupMembersBy</a> | Get CID group members by CID group ID. |
| <a href='MSSP#getcidgroupmembersbyv2' title='getCIDGroupMembersByV2'>getCIDGroupMembersByV2</a> | Get CID group members by CID Group ID. |
| <a href='MSSP#addcidgroupmembers' title='addCIDGroupMembers'>addCIDGroupMembers</a> | Add new CID Group member. |
| <a href='MSSP#deletecidgroupmembers' title='deleteCIDGroupMembers'>deleteCIDGroupMembers</a> | Delete CID Group members entry. |
| <a href='MSSP#getcidgroupbyid' title='getCIDGroupById'>getCIDGroupById</a> | Get CID groups by ID. |
| <a href='MSSP#getcidgroupmembersbyv2' title='getCIDGroupMembersByV2'>getCIDGroupMembersByV2</a> | Get CID group members by CID Group ID. |
| <a href='MSSP#createcidgroups' title='createCIDGroups'>createCIDGroups</a> | Create new CID Group(s). Maximum 500 CID Group(s) allowed. |
| <a href='MSSP#deletecidgroups' title='deleteCIDGroups'>deleteCIDGroups</a> | Delete CID groups by ID. |
| <a href='MSSP#updatecidgroups' title='updateCIDGroups'>updateCIDGroups</a> | Update existing CID Group(s). CID Group ID is expected for each CID Group definition provided in request body. CID Group member(s) remain unaffected. |
| <a href='MSSP#getcidgroupbyidv2' title='getCIDGroupByIdV2'>getCIDGroupByIdV2</a> | Get CID Groups by ID. |
| <a href='MSSP#getrolesbyid' title='getRolesByID'>getRolesByID</a> | Get MSSP Role assignment(s). MSSP Role assignment is of the format :. |
| <a href='MSSP#addrole' title='addRole'>addRole</a> | Assign new MSSP Role(s) between User Group and CID Group. It does not revoke existing role(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request.  |
| <a href='MSSP#deletedroles' title='deletedRoles'>deletedRoles</a> | Delete MSSP Role assignment(s) between User Group and CID Group. User Group ID and CID Group ID have to be specified in request. Only specified roles are removed if specified in request payload, else association between User Group and CID Group is dissolved completely (if no roles specified). |
| <a href='MSSP#getusergroupmembersbyid' title='getUserGroupMembersByID'>getUserGroupMembersByID</a> | Get user group members by user group ID. |
| <a href='MSSP#addusergroupmembers' title='addUserGroupMembers'>addUserGroupMembers</a> | Add new User Group member. Maximum 500 members allowed per User Group. |
| <a href='MSSP#deleteusergroupmembers' title='deleteUserGroupMembers'>deleteUserGroupMembers</a> | Delete User Group members entry. |
| <a href='MSSP#getusergroupmembersbyidv2' title='getUserGroupMembersByIDV2'>getUserGroupMembersByIDV2</a> | Get user group members by user group ID. |
| <a href='MSSP#getusergroupsbyid' title='getUserGroupsByID'>getUserGroupsByID</a> | Get user groups by ID. |
| <a href='MSSP#getusergroupsbyidv2' title='getUserGroupsByIDV2'>getUserGroupsByIDV2</a> | Get user groups by ID. |
| <a href='MSSP#createusergroups' title='createUserGroups'>createUserGroups</a> | Create new User Group(s). Maximum 500 User Group(s) allowed per customer. |
| <a href='MSSP#deleteusergroups' title='deleteUserGroups'>deleteUserGroups</a> | Delete user groups by ID. |
| <a href='MSSP#updateusergroups' title='updateUserGroups'>updateUserGroups</a> | Update existing User Group(s). User Group ID is expected for each User Group definition provided in request body. User Group member(s) remain unaffected. |
| <a href='MSSP#querychildren' title='queryChildren'>queryChildren</a> | Query for customers linked as children |
| <a href='MSSP#querycidgroupmembers' title='queryCIDGroupMembers'>queryCIDGroupMembers</a> | Query a CID groups members by associated CID. |
| <a href='MSSP#querycidgroups' title='queryCIDGroups'>queryCIDGroups</a> | Query CID Groups. |
| <a href='MSSP#queryroles' title='queryRoles'>queryRoles</a> | Query links between user groups and CID groups. At least one of CID group ID or user group ID should also be provided. Role ID is optional. |
| <a href='MSSP#queryusergroupmembers' title='queryUserGroupMembers'>queryUserGroupMembers</a> | Query User Group member by User UUID. |
| <a href='MSSP#queryusergroups' title='queryUserGroups'>queryUserGroups</a> | Query User Groups. |

> Back to [Table of Contents](#table-of-contents)

## NGSIEM
| Operation ID | Description |
| :--- | :--- |
| <a href='NGSIEM#createdashboardfromtemplate' title='CreateDashboardFromTemplate'>CreateDashboardFromTemplate</a> | Create a dashboard from a template. |
| <a href='NGSIEM#createlookupfile' title='CreateLookupFile'>CreateLookupFile</a> | Create a new lookup file. |
| <a href='NGSIEM#createparser' title='CreateParser'>CreateParser</a> | Create a new parser. |
| <a href='NGSIEM#createparserfromtemplate' title='CreateParserFromTemplate'>CreateParserFromTemplate</a> | Create a parser from a template. |
| <a href='NGSIEM#createsavedquery' title='CreateSavedQuery'>CreateSavedQuery</a> | Create a new saved query. |
| <a href='NGSIEM#deletedashboard' title='DeleteDashboard'>DeleteDashboard</a> | Delete a dashboard. |
| <a href='NGSIEM#deletelookupfile' title='DeleteLookupFile'>DeleteLookupFile</a> | Delete a lookup file. |
| <a href='NGSIEM#deleteparser' title='DeleteParser'>DeleteParser</a> | Delete a parser. |
| <a href='NGSIEM#deletesavedquery' title='DeleteSavedQuery'>DeleteSavedQuery</a> | Delete a saved query. |
| <a href='NGSIEM#getdashboardtemplate' title='GetDashboardTemplate'>GetDashboardTemplate</a> | Get a dashboard template. |
| <a href='NGSIEM#getlookupfile' title='GetLookupFile'>GetLookupFile</a> | Get a lookup file. |
| <a href='NGSIEM#getlookupfrompackagev1' title='GetLookupFromPackageV1'>GetLookupFromPackageV1</a> | Download lookup file in package from NGSIEM. |
| <a href='NGSIEM#getlookupfrompackagewithnamespacev1' title='GetLookupFromPackageWithNamespaceV1'>GetLookupFromPackageWithNamespaceV1</a> | Download lookup file in namespaced package from NGSIEM. |
| <a href='NGSIEM#getlookupv1' title='GetLookupV1'>GetLookupV1</a> | Download lookup file from NGSIEM. |
| <a href='NGSIEM#getparser' title='GetParser'>GetParser</a> | Get a parser. |
| <a href='NGSIEM#getparsertemplate' title='GetParserTemplate'>GetParserTemplate</a> | Get a parser template. |
| <a href='NGSIEM#getsavedquerytemplate' title='GetSavedQueryTemplate'>GetSavedQueryTemplate</a> | Get a saved query template. |
| <a href='NGSIEM#getsearchstatusv1' title='GetSearchStatusV1'>GetSearchStatusV1</a> | Get status of a NGSIEM search. |
| <a href='NGSIEM#listdashboards' title='ListDashboards'>ListDashboards</a> | List all dashboards. |
| <a href='NGSIEM#listlookupfiles' title='ListLookupFiles'>ListLookupFiles</a> | List all lookup files. |
| <a href='NGSIEM#listparsers' title='ListParsers'>ListParsers</a> | List all parsers. |
| <a href='NGSIEM#listsavedqueries' title='ListSavedQueries'>ListSavedQueries</a> | List all saved queries. |
| <a href='NGSIEM#startsearchv1' title='StartSearchV1'>StartSearchV1</a> | Initiate a NGSIEM search. |
| <a href='NGSIEM#stopsearchv1' title='StopSearchV1'>StopSearchV1</a> | Stop a NGSIEM search. |
| <a href='NGSIEM#updatedashboardfromtemplate' title='UpdateDashboardFromTemplate'>UpdateDashboardFromTemplate</a> | Update a dashboard from a template. |
| <a href='NGSIEM#updatelookupfile' title='UpdateLookupFile'>UpdateLookupFile</a> | Update a lookup file. |
| <a href='NGSIEM#updateparser' title='UpdateParser'>UpdateParser</a> | Update a parser. |
| <a href='NGSIEM#updatesavedqueryfromtemplate' title='UpdateSavedQueryFromTemplate'>UpdateSavedQueryFromTemplate</a> | Update a saved query from a template. |
| <a href='NGSIEM#uploadlookupv1' title='UploadLookupV1'>UploadLookupV1</a> | Upload a lookup file to NGSIEM. |
| <a href='NGSIEM#updatelookupfileentries' title='UpdateLookupFileEntries'>UpdateLookupFileEntries</a> | Update entries in an existing Lookup File in NGSIEM. |
| <a href='NGSIEM#updateparserautoupdatepolicy' title='UpdateParserAutoUpdatePolicy'>UpdateParserAutoUpdatePolicy</a> | Update a parser auto update policy. |
| <a href='NGSIEM#installparser' title='InstallParser'>InstallParser</a> | Install a CrowdStrike-managed out-of-the-box (OOTB) parser. |
| <a href='NGSIEM#bulkinstallparsers' title='BulkInstallParsers'>BulkInstallParsers</a> | Install multiple CrowdStrike-managed out-of-the-box (OOTB) parsers. |
| <a href='NGSIEM#externallistdataconnections' title='ExternalListDataConnections'>ExternalListDataConnections</a> | List and search data connections. |
| <a href='NGSIEM#externallistdataconnectors' title='ExternalListDataConnectors'>ExternalListDataConnectors</a> | List available data connectors. |
| <a href='NGSIEM#externalgetdataconnectionstatus' title='ExternalGetDataConnectionStatus'>ExternalGetDataConnectionStatus</a> | Get data connection provisioning status. |
| <a href='NGSIEM#externalupdatedataconnectionstatus' title='ExternalUpdateDataConnectionStatus'>ExternalUpdateDataConnectionStatus</a> | Update data connection status. |
| <a href='NGSIEM#externalgetdataconnectiontoken' title='ExternalGetDataConnectionToken'>ExternalGetDataConnectionToken</a> | Get Ingest token for data connection. |
| <a href='NGSIEM#externalregeneratedataconnectiontoken' title='ExternalRegenerateDataConnectionToken'>ExternalRegenerateDataConnectionToken</a> | Regenerate Ingest token for data connection. |
| <a href='NGSIEM#externalgetdataconnectionbyid' title='ExternalGetDataConnectionByID'>ExternalGetDataConnectionByID</a> | Get data connection by ID. |
| <a href='NGSIEM#externalcreatedataconnection' title='ExternalCreateDataConnection'>ExternalCreateDataConnection</a> | Create a new data connection. |
| <a href='NGSIEM#externalupdatedataconnection' title='ExternalUpdateDataConnection'>ExternalUpdateDataConnection</a> | Update a data connection. |
| <a href='NGSIEM#externaldeletedataconnection' title='ExternalDeleteDataConnection'>ExternalDeleteDataConnection</a> | Delete a data connection. |
| <a href='NGSIEM#externallistconnectorconfigs' title='ExternalListConnectorConfigs'>ExternalListConnectorConfigs</a> | List configurations for a data connector. |
| <a href='NGSIEM#externalcreateconnectorconfig' title='ExternalCreateConnectorConfig'>ExternalCreateConnectorConfig</a> | Create a new configuration for a data connector. |
| <a href='NGSIEM#externalpatchconnectorconfig' title='ExternalPatchConnectorConfig'>ExternalPatchConnectorConfig</a> | Patch configurations for a data connector. |
| <a href='NGSIEM#externaldeleteconnectorconfigs' title='ExternalDeleteConnectorConfigs'>ExternalDeleteConnectorConfigs</a> | Delete data connection config. |

> Back to [Table of Contents](#table-of-contents)

## OAuth2
| Operation ID | Description |
| :--- | :--- |
| <a href='OAuth2#oauth2revoketoken' title='oauth2RevokeToken'>oauth2RevokeToken</a> | Revoke a previously issued OAuth2 access token before the end of its standard 30-minute lifespan. |
| <a href='OAuth2#oauth2accesstoken' title='oauth2AccessToken'>oauth2AccessToken</a> | Generate an OAuth2 access token |

> Back to [Table of Contents](#table-of-contents)

## ODS (On Demand Scan)
| Operation ID | Description |
| :--- | :--- |
| <a href='ODS#aggregate_query_scan_host_metadata' title='aggregate_query_scan_host_metadata'>aggregate_query_scan_host_metadata</a> | Get aggregates on ODS scan-hosts data. |
| <a href='ODS#aggregate_scans' title='aggregate_scans'>aggregate_scans</a> | Get aggregates on ODS scan data. |
| <a href='ODS#aggregate_scheduled_scans' title='aggregate_scheduled_scans'>aggregate_scheduled_scans</a> | Get aggregates on ODS scheduled-scan data. |
| <a href='ODS#get_malicious_files_by_ids' title='get_malicious_files_by_ids'>get_malicious_files_by_ids</a> | Get malicious files by ids. |
| <a href='ODS#cancel_scans' title='cancel_scans'>cancel_scans</a> | Cancel ODS scans for the given scan ids. |
| <a href='ODS#get_scan_host_metadata_by_ids' title='get_scan_host_metadata_by_ids'>get_scan_host_metadata_by_ids</a> | Get scan hosts by ids. |
| <a href='ODS#get_scans_by_scan_ids' title='get_scans_by_scan_ids'>get_scans_by_scan_ids</a> | Get Scans by IDs. |
| <a href='ODS#create_scan' title='create_scan'>create_scan</a> | Create ODS scan and start or schedule scan for the given scan request. |
| <a href='ODS#get_scans_by_scan_ids_v2' title='get_scans_by_scan_ids_v2'>get_scans_by_scan_ids_v2</a> | Get Scans by IDs. |
| <a href='ODS#get_scheduled_scans_by_scan_ids' title='get_scheduled_scans_by_scan_ids'>get_scheduled_scans_by_scan_ids</a> | Get ScheduledScans by IDs. |
| <a href='ODS#schedule_scan' title='schedule_scan'>schedule_scan</a> | Create ODS scan and start or schedule scan for the given scan request. |
| <a href='ODS#delete_scheduled_scans' title='delete_scheduled_scans'>delete_scheduled_scans</a> | Delete ODS scheduled-scans for the given scheduled-scan ids. |
| <a href='ODS#query_malicious_files' title='query_malicious_files'>query_malicious_files</a> | Query malicious files. |
| <a href='ODS#query_scan_host_metadata' title='query_scan_host_metadata'>query_scan_host_metadata</a> | Query scan hosts. |
| <a href='ODS#query_scans' title='query_scans'>query_scans</a> | Query Scans. |
| <a href='ODS#query_scheduled_scans' title='query_scheduled_scans'>query_scheduled_scans</a> | Query ScheduledScans. |

> Back to [Table of Contents](#table-of-contents)

## Overwatch Dashboard
| Operation ID | Description |
| :--- | :--- |
| <a href='Overwatch-Dashboard#aggregatesdetectionsglobalcounts' title='AggregatesDetectionsGlobalCounts'>AggregatesDetectionsGlobalCounts</a> | Get the total number of detections pushed across all customers |
| <a href='Overwatch-Dashboard#aggregateseventscollections' title='AggregatesEventsCollections'>AggregatesEventsCollections</a> | Get OverWatch detection event collection info by providing an aggregate query |
| <a href='Overwatch-Dashboard#aggregatesevents' title='AggregatesEvents'>AggregatesEvents</a> | Get aggregate OverWatch detection event info by providing an aggregate query |
| <a href='Overwatch-Dashboard#aggregatesincidentsglobalcounts' title='AggregatesIncidentsGlobalCounts'>AggregatesIncidentsGlobalCounts</a> | Get the total number of incidents pushed across all customers |
| <a href='Overwatch-Dashboard#aggregatesoweventsglobalcounts' title='AggregatesOWEventsGlobalCounts'>AggregatesOWEventsGlobalCounts</a> | Get the total number of OverWatch events across all customers |

> Back to [Table of Contents](#table-of-contents)

## Prevention Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Prevention-Policy#querycombinedpreventionpolicymembers' title='queryCombinedPreventionPolicyMembers'>queryCombinedPreventionPolicyMembers</a> | Search for members of a Prevention Policy in your environment by providing a FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='Prevention-Policy#querycombinedpreventionpolicies' title='queryCombinedPreventionPolicies'>queryCombinedPreventionPolicies</a> | Search for Prevention Policies in your environment by providing a FQL filter and paging details. Returns a set of Prevention Policies which match the filter criteria |
| <a href='Prevention-Policy#performpreventionpoliciesaction' title='performPreventionPoliciesAction'>performPreventionPoliciesAction</a> | Perform the specified action on the Prevention Policies specified in the request |
| <a href='Prevention-Policy#setpreventionpoliciesprecedence' title='setPreventionPoliciesPrecedence'>setPreventionPoliciesPrecedence</a> | Sets the precedence of Prevention Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='Prevention-Policy#getpreventionpolicies' title='getPreventionPolicies'>getPreventionPolicies</a> | Retrieve a set of Prevention Policies by specifying their IDs |
| <a href='Prevention-Policy#createpreventionpolicies' title='createPreventionPolicies'>createPreventionPolicies</a> | Create Prevention Policies by specifying details about the policy to create |
| <a href='Prevention-Policy#deletepreventionpolicies' title='deletePreventionPolicies'>deletePreventionPolicies</a> | Delete a set of Prevention Policies by specifying their IDs |
| <a href='Prevention-Policy#updatepreventionpolicies' title='updatePreventionPolicies'>updatePreventionPolicies</a> | Update Prevention Policies by specifying the ID of the policy and details to update |
| <a href='Prevention-Policy#querypreventionpolicymembers' title='queryPreventionPolicyMembers'>queryPreventionPolicyMembers</a> | Search for members of a Prevention Policy in your environment by providing a FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='Prevention-Policy#querypreventionpolicies' title='queryPreventionPolicies'>queryPreventionPolicies</a> | Search for Prevention Policies in your environment by providing a FQL filter and paging details. Returns a set of Prevention Policy IDs which match the filter criteria |

> Back to [Table of Contents](#table-of-contents)

## Quarantine
| Operation ID | Description |
| :--- | :--- |
| <a href='Quarantine#actionupdatecount' title='ActionUpdateCount'>ActionUpdateCount</a> | Returns count of potentially affected quarantined files for each action. |
| <a href='Quarantine#getaggregatefiles' title='GetAggregateFiles'>GetAggregateFiles</a> | Get quarantine file aggregates as specified via json in request body. |
| <a href='Quarantine#getquarantinefiles' title='GetQuarantineFiles'>GetQuarantineFiles</a> | Get quarantine file metadata for specified ids. |
| <a href='Quarantine#updatequarantineddetectsbyids' title='UpdateQuarantinedDetectsByIds'>UpdateQuarantinedDetectsByIds</a> | Apply action by quarantine file ids |
| <a href='Quarantine#queryquarantinefiles' title='QueryQuarantineFiles'>QueryQuarantineFiles</a> | Get quarantine file ids that match the provided filter criteria. |
| <a href='Quarantine#updateqfbyquery' title='UpdateQfByQuery'>UpdateQfByQuery</a> | Apply quarantine file actions by query. |

> Back to [Table of Contents](#table-of-contents)

## Quick Scan
| Operation ID | Description |
| :--- | :--- |
| <a href='Quick-Scan#getscansaggregates' title='GetScansAggregates'>GetScansAggregates</a> | Get scans aggregations as specified via json in request body. |
| <a href='Quick-Scan#getscans' title='GetScans'>GetScans</a> | Check the status of a volume scan. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute |
| <a href='Quick-Scan#scansamples' title='ScanSamples'>ScanSamples</a> | Submit a volume of files for ml scanning. Time required for analysis increases with the number of samples in a volume but usually it should take less than 1 minute |
| <a href='Quick-Scan#querysubmissions' title='QuerySubmissions'>QuerySubmissions</a> | Find IDs for submitted scans by providing a FQL filter and paging details. Returns a set of volume IDs that match your criteria. |

> Back to [Table of Contents](#table-of-contents)

## Quick Scan Pro
| Operation ID | Description |
| :--- | :--- |
| <a href='Quick-Scan-Pro#uploadfilequickscanpro' title='UploadFileQuickScanPro'>UploadFileQuickScanPro</a> | Uploads a file to be further analyzed with QuickScan Pro. The samples expire after 90 days. |
| <a href='Quick-Scan-Pro#deletefile' title='DeleteFile'>DeleteFile</a> | Deletes file by its sha256 identifier. |
| <a href='Quick-Scan-Pro#getscanresult' title='GetScanResult'>GetScanResult</a> | Gets the result of an QuickScan Pro scan. |
| <a href='Quick-Scan-Pro#launchscan' title='LaunchScan'>LaunchScan</a> | Starts scanning a file uploaded through [UploadFileMixin0Mixin93](Quick-Scan-Pro#uploadfilemixin0mixin93). |
| <a href='Quick-Scan-Pro#deletescanresult' title='DeleteScanResult'>DeleteScanResult</a> | Deletes the result of an QuickScan Pro scan. |
| <a href='Quick-Scan-Pro#queryscanresults' title='QueryScanResults'>QueryScanResults</a> | Gets QuickScan Pro scan jobs for a given FQL filter. |

> Back to [Table of Contents](#table-of-contents)

## Real Time Response
| Operation ID | Description |
| :--- | :--- |
| <a href='Real-Time-Response#rtr_aggregatesessions' title='RTR_AggregateSessions'>RTR_AggregateSessions</a> | Get aggregates on session data. |
| <a href='Real-Time-Response#batchactiverespondercmd' title='BatchActiveResponderCmd'>BatchActiveResponderCmd</a> | Batch executes a RTR active-responder command across the hosts mapped to the given batch ID. |
| <a href='Real-Time-Response#batchcmd' title='BatchCmd'>BatchCmd</a> | Batch executes a RTR read-only command across the hosts mapped to the given batch ID. |
| <a href='Real-Time-Response#batchgetcmdstatus' title='BatchGetCmdStatus'>BatchGetCmdStatus</a> | Retrieves the status of the specified batch get command.  Will return successful files when they are finished processing. |
| <a href='Real-Time-Response#batchgetcmd' title='BatchGetCmd'>BatchGetCmd</a> | Batch executes `get` command across hosts to retrieve files. After this call is made `GET /real-time-response/combined/batch-get-command/v1` is used to query for the results. |
| <a href='Real-Time-Response#batchinitsessions' title='BatchInitSessions'>BatchInitSessions</a> | Batch initialize a RTR session on multiple hosts.  Before any RTR commands can be used, an active session is needed on the host. |
| <a href='Real-Time-Response#batchrefreshsessions' title='BatchRefreshSessions'>BatchRefreshSessions</a> | Batch refresh a RTR session on multiple hosts. RTR sessions will expire after 10 minutes unless refreshed. |
| <a href='Real-Time-Response#rtr_checkactiverespondercommandstatus' title='RTR_CheckActiveResponderCommandStatus'>RTR_CheckActiveResponderCommandStatus</a> | Get status of an executed active-responder command on a single host. |
| <a href='Real-Time-Response#rtr_executeactiverespondercommand' title='RTR_ExecuteActiveResponderCommand'>RTR_ExecuteActiveResponderCommand</a> | Execute an active responder command on a single host. |
| <a href='Real-Time-Response#rtr_checkcommandstatus' title='RTR_CheckCommandStatus'>RTR_CheckCommandStatus</a> | Get status of an executed command on a single host. |
| <a href='Real-Time-Response#rtr_executecommand' title='RTR_ExecuteCommand'>RTR_ExecuteCommand</a> | Execute a command on a single host. |
| <a href='Real-Time-Response#rtr_getextractedfilecontents' title='RTR_GetExtractedFileContents'>RTR_GetExtractedFileContents</a> | Get RTR extracted file contents for specified session and sha256. |
| <a href='Real-Time-Response#rtr_listfiles' title='RTR_ListFiles'>RTR_ListFiles</a> | Get a list of files for the specified RTR session. |
| <a href='Real-Time-Response#rtr_listfilesv2' title='RTR_ListFilesV2'>RTR_ListFilesV2</a> | Get a list of files for the specified RTR session.<BR/>(Expanded output detail) |
| <a href='Real-Time-Response#rtr_deletefile' title='RTR_DeleteFile'>RTR_DeleteFile</a> | Delete a RTR session file. |
| <a href='Real-Time-Response#rtr_deletefilev2' title='RTR_DeleteFileV2'>RTR_DeleteFileV2</a> | Delete a RTR session file.<BR/>(Expanded output detail. Use with [RTR_ListFilesV2](Real-Time-Response#rtr_listfilesv2).) |
| <a href='Real-Time-Response#rtr_listqueuedsessions' title='RTR_ListQueuedSessions'>RTR_ListQueuedSessions</a> | Get queued session metadata by session ID. |
| <a href='Real-Time-Response#rtr_deletequeuedsession' title='RTR_DeleteQueuedSession'>RTR_DeleteQueuedSession</a> | Delete a queued session command |
| <a href='Real-Time-Response#rtr_pulsesession' title='RTR_PulseSession'>RTR_PulseSession</a> | Refresh a session timeout on a single host. |
| <a href='Real-Time-Response#rtr_listsessions' title='RTR_ListSessions'>RTR_ListSessions</a> | Get session metadata by session id. |
| <a href='Real-Time-Response#rtr_initsession' title='RTR_InitSession'>RTR_InitSession</a> | Initialize a new session with the RTR cloud. |
| <a href='Real-Time-Response#rtr_deletesession' title='RTR_DeleteSession'>RTR_DeleteSession</a> | Delete a session. |
| <a href='Real-Time-Response#rtr_listallsessions' title='RTR_ListAllSessions'>RTR_ListAllSessions</a> | Get a list of session_ids. |

> Back to [Table of Contents](#table-of-contents)

## Real Time Response Admin
| Operation ID | Description |
| :--- | :--- |
| <a href='Real-Time-Response-Admin#rtr_getputfilecontents' title='RTR_GetPutFileContents'>RTR_GetPutFileContents</a> | Get the contents of a put-file based on the ID given. |
| <a href='Real-Time-Response-Admin#batchadmincmd' title='BatchAdminCmd'>BatchAdminCmd</a> | Batch executes a RTR administrator command across the hosts mapped to the given batch ID. |
| <a href='Real-Time-Response-Admin#rtr_checkadmincommandstatus' title='RTR_CheckAdminCommandStatus'>RTR_CheckAdminCommandStatus</a> | Get status of an executed RTR administrator command on a single host. |
| <a href='Real-Time-Response-Admin#rtr_executeadmincommand' title='RTR_ExecuteAdminCommand'>RTR_ExecuteAdminCommand</a> | Execute a RTR administrator command on a single host. |
| <a href='Real-Time-Response-Admin#rtr_getfalconscripts' title='RTR_GetFalconScripts'>RTR_GetFalconScripts</a> | Get Falcon scripts with metadata and content of script |
| <a href='Real-Time-Response-Admin#rtr_getput_files' title='RTR_GetPut_Files'>RTR_GetPut_Files</a> | Get put-files based on the ID's given. These are used for the RTR `put` command. |
| <a href='Real-Time-Response-Admin#rtr_getput_filesv2' title='RTR_GetPut_FilesV2'>RTR_GetPut_FilesV2</a> | Get put-files based on the ID's given. These are used for the RTR `put` command. |
| <a href='Real-Time-Response-Admin#rtr_createput_files' title='RTR_CreatePut_Files'>RTR_CreatePut_Files</a> | Upload a new put-file to use for the RTR `put` command. |
| <a href='Real-Time-Response-Admin#rtr_createput_filesv2' title='RTR_CreatePut_FilesV2'>RTR_CreatePut_FilesV2</a> | Upload a new put-file to use for the RTR `put` command. |
| <a href='Real-Time-Response-Admin#rtr_deleteput_files' title='RTR_DeletePut_Files'>RTR_DeletePut_Files</a> | Delete a put-file based on the ID given.  Can only delete one file at a time. |
| <a href='Real-Time-Response-Admin#rtr_getscripts' title='RTR_GetScripts'>RTR_GetScripts</a> | Get custom-scripts based on the ID's given. These are used for the RTR `runscript` command. |
| <a href='Real-Time-Response-Admin#rtr_getscriptsv2' title='RTR_GetScriptsV2'>RTR_GetScriptsV2</a> | Get custom-scripts based on the ID's given. These are used for the RTR `runscript` command. |
| <a href='Real-Time-Response-Admin#rtr_createscripts' title='RTR_CreateScripts'>RTR_CreateScripts</a> | Upload a new custom-script to use for the RTR `runscript` command. |
| <a href='Real-Time-Response-Admin#rtr_createscriptsv2' title='RTR_CreateScriptsV2'>RTR_CreateScriptsV2</a> | Upload a new custom-script to use for the RTR `runscript` command. |
| <a href='Real-Time-Response-Admin#rtr_deletescripts' title='RTR_DeleteScripts'>RTR_DeleteScripts</a> | Delete a custom-script based on the ID given.  Can only delete one script at a time. |
| <a href='Real-Time-Response-Admin#rtr_updatescripts' title='RTR_UpdateScripts'>RTR_UpdateScripts</a> | Upload a new scripts to replace an existing one. |
| <a href='Real-Time-Response-Admin#rtr_updatescriptsv2' title='RTR_UpdateScriptsV2'>RTR_UpdateScriptsV2</a> | Upload a new scripts to replace an existing one. |
| <a href='Real-Time-Response-Admin#rtr_listfalconscripts' title='RTR_ListFalconScripts'>RTR_ListFalconScripts</a> | Get a list of Falcon script IDs available to the user to run |
| <a href='Real-Time-Response-Admin#rtr_listput_files' title='RTR_ListPut_Files'>RTR_ListPut_Files</a> | Get a list of put-file ID's that are available to the user for the `put` command. |
| <a href='Real-Time-Response-Admin#rtr_listscripts' title='RTR_ListScripts'>RTR_ListScripts</a> | Get a list of custom-script ID's that are available to the user for the `runscript` command. |

> Back to [Table of Contents](#table-of-contents)

## Real Time Response Audit
| Operation ID | Description |
| :--- | :--- |
| <a href='Real-Time-Response-Audit#rtrauditsessions' title='RTRAuditSessions'>RTRAuditSessions</a> | Get all RTR sessions created for a customer during a specified time period. |

> Back to [Table of Contents](#table-of-contents)

## Recon
| Operation ID | Description |
| :--- | :--- |
| <a href='Recon#aggregatenotificationsexposeddatarecordsv1' title='AggregateNotificationsExposedDataRecordsV1'>AggregateNotificationsExposedDataRecordsV1</a> | Get notification exposed data record aggregates as specified via JSON in request body. The valid aggregation fields are: [notification_id created_date rule.id rule.name rule.topic source_category site author] |
| <a href='Recon#aggregatenotificationsv1' title='AggregateNotificationsV1'>AggregateNotificationsV1</a> | Get notification aggregates as specified via JSON in request body. |
| <a href='Recon#previewrulev1' title='PreviewRuleV1'>PreviewRuleV1</a> | Preview rules notification count and distribution. This will return aggregations on: channel, count, site. |
| <a href='Recon#getactionsv1' title='GetActionsV1'>GetActionsV1</a> | Get actions based on their IDs. IDs can be retrieved using the GET /queries/actions/v1 endpoint. |
| <a href='Recon#createactionsv1' title='CreateActionsV1'>CreateActionsV1</a> | Create actions for a monitoring rule. Accepts a list of actions that will be attached to the monitoring rule. |
| <a href='Recon#deleteactionv1' title='DeleteActionV1'>DeleteActionV1</a> | Delete an action from a monitoring rule based on the action ID. |
| <a href='Recon#updateactionv1' title='UpdateActionV1'>UpdateActionV1</a> | Update an action for a monitoring rule. |
| <a href='Recon#getfilecontentforexportjobsv1' title='GetFileContentForExportJobsV1'>GetFileContentForExportJobsV1</a> | Download the file associated with a job ID. |
| <a href='Recon#getexportjobsv1' title='GetExportJobsV1'>GetExportJobsV1</a> | Get the status of export jobs based on their IDs. Export jobs can be launched by calling POST /entities/exports/v1. When a job is complete, use the job ID to download the file(s) associated with it using GET entities/export-files/v1. |
| <a href='Recon#createexportjobsv1' title='CreateExportJobsV1'>CreateExportJobsV1</a> | Launch asynchronous export job. Use the job ID to poll the status of the job using GET /entities/exports/v1. |
| <a href='Recon#deleteexportjobsv1' title='DeleteExportJobsV1'>DeleteExportJobsV1</a> | Delete export jobs (and their associated file(s)) based on their IDs. |
| <a href='Recon#getnotificationsdetailedtranslatedv1' title='GetNotificationsDetailedTranslatedV1'>GetNotificationsDetailedTranslatedV1</a> | Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match.This endpoint will return translated notification content. The only target language available is English. A single notification can be translated per request |
| <a href='Recon#getnotificationsdetailedv1' title='GetNotificationsDetailedV1'>GetNotificationsDetailedV1</a> | Get detailed notifications based on their IDs. These include the raw intelligence content that generated the match. |
| <a href='Recon#getnotificationsexposeddatarecordsv1' title='GetNotificationsExposedDataRecordsV1'>GetNotificationsExposedDataRecordsV1</a> | Get notifications exposed data records based on their IDs. IDs can be retrieved using the GET /queries/notifications-exposed-data-records/v1 endpoint. The associate notification can be fetched using the /entities/notifications/v* endpoints |
| <a href='Recon#getnotificationstranslatedv1' title='GetNotificationsTranslatedV1'>GetNotificationsTranslatedV1</a> | Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. This endpoint will return translated notification content. The only target language available is English. |
| <a href='Recon#getnotificationsv1' title='GetNotificationsV1'>GetNotificationsV1</a> | Get notifications based on their IDs. IDs can be retrieved using the GET /queries/notifications/v1 endpoint. |
| <a href='Recon#deletenotificationsv1' title='DeleteNotificationsV1'>DeleteNotificationsV1</a> | Delete notifications based on IDs. Notifications cannot be recovered after they are deleted. |
| <a href='Recon#updatenotificationsv1' title='UpdateNotificationsV1'>UpdateNotificationsV1</a> | Update notification status or assignee. Accepts bulk requests |
| <a href='Recon#getrulesv1' title='GetRulesV1'>GetRulesV1</a> | Get monitoring rules rules by provided IDs. |
| <a href='Recon#createrulesv1' title='CreateRulesV1'>CreateRulesV1</a> | Create monitoring rules. |
| <a href='Recon#deleterulesv1' title='DeleteRulesV1'>DeleteRulesV1</a> | Delete monitoring rules. |
| <a href='Recon#updaterulesv1' title='UpdateRulesV1'>UpdateRulesV1</a> | Update monitoring rules. |
| <a href='Recon#queryactionsv1' title='QueryActionsV1'>QueryActionsV1</a> | Query actions based on provided criteria. Use the IDs from this response to get the action entities on GET /entities/actions/v1. |
| <a href='Recon#querynotificationsexposeddatarecordsv1' title='QueryNotificationsExposedDataRecordsV1'>QueryNotificationsExposedDataRecordsV1</a> | Query notifications exposed data records based on provided criteria. Use the IDs from this response to get the notification +entities on GET /entities/notifications-exposed-data-records/v1 |
| <a href='Recon#querynotificationsv1' title='QueryNotificationsV1'>QueryNotificationsV1</a> | Query notifications based on provided criteria. Use the IDs from this response to get the notification entities on GET /entities/notifications/v1 or GET /entities/notifications-detailed/v1. |
| <a href='Recon#queryrulesv1' title='QueryRulesV1'>QueryRulesV1</a> | Query monitoring rules based on provided criteria. Use the IDs from this response to fetch the rules on /entities/rules/v1. |

> Back to [Table of Contents](#table-of-contents)

## Report Executions
| Operation ID | Description |
| :--- | :--- |
| <a href='Report-Executions#report_executions_download_get' title='report_executions_download_get'>report_executions_download_get</a> | Get report entity download |
| <a href='Report-Executions#report_executions_retry' title='report_executions_retry'>report_executions_retry</a> | This endpoint will be used to retry report executions |
| <a href='Report-Executions#report_executions_get' title='report_executions_get'>report_executions_get</a> | Retrieve report details for the provided report IDs. |
| <a href='Report-Executions#report_executions_query' title='report_executions_query'>report_executions_query</a> | Find all report execution IDs matching the query with filter |

> Back to [Table of Contents](#table-of-contents)

## Response Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Response-Policies#querycombinedrtresponsepolicymembers' title='queryCombinedRTResponsePolicyMembers'>queryCombinedRTResponsePolicyMembers</a> | Search for members of a Response policy in your environment by providing a FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='Response-Policies#querycombinedrtresponsepolicies' title='queryCombinedRTResponsePolicies'>queryCombinedRTResponsePolicies</a> | Search for Response Policies in your environment by providing a FQL filter and paging details. Returns a set of Response Policies which match the filter criteria |
| <a href='Response-Policies#performrtresponsepoliciesaction' title='performRTResponsePoliciesAction'>performRTResponsePoliciesAction</a> | Perform the specified action on the Response Policies specified in the request |
| <a href='Response-Policies#setrtresponsepoliciesprecedence' title='setRTResponsePoliciesPrecedence'>setRTResponsePoliciesPrecedence</a> | Sets the precedence of Response Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='Response-Policies#getrtresponsepolicies' title='getRTResponsePolicies'>getRTResponsePolicies</a> | Retrieve a set of Response Policies by specifying their IDs |
| <a href='Response-Policies#creatertresponsepolicies' title='createRTResponsePolicies'>createRTResponsePolicies</a> | Create Response Policies by specifying details about the policy to create |
| <a href='Response-Policies#deletertresponsepolicies' title='deleteRTResponsePolicies'>deleteRTResponsePolicies</a> | Delete a set of Response Policies by specifying their IDs |
| <a href='Response-Policies#updatertresponsepolicies' title='updateRTResponsePolicies'>updateRTResponsePolicies</a> | Update Response Policies by specifying the ID of the policy and details to update |
| <a href='Response-Policies#queryrtresponsepolicymembers' title='queryRTResponsePolicyMembers'>queryRTResponsePolicyMembers</a> | Search for members of a Response policy in your environment by providing a FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='Response-Policies#queryrtresponsepolicies' title='queryRTResponsePolicies'>queryRTResponsePolicies</a> | Search for Response Policies in your environment by providing a FQL filter with sort and/or paging details. This returns a set of Response Policy IDs that match the given criteria. |

> Back to [Table of Contents](#table-of-contents)

## Sample Uploads
| Operation ID | Description |
| :--- | :--- |
| <a href='Sample-Uploads#archivelistv1' title='ArchiveListV1'>ArchiveListV1</a> | Retrieves the archives files in chunks. |
| <a href='Sample-Uploads#archivegetv1' title='ArchiveGetV1'>ArchiveGetV1</a> | Retrieves the archives upload operation statuses. Status `done` means that archive was processed successfully. Status `error` means that archive was not processed successfully. |
| <a href='Sample-Uploads#archiveuploadv1' title='ArchiveUploadV1'>ArchiveUploadV1</a> | Uploads an archive and extracts files list from it. Operation is asynchronous use `/archives/entities/archives/v1` to check the status. After uploading, use `/archives/entities/extractions/v1` to copy the file to internal storage making it available for content analysis. This method is deprecated in favor of `/archives/entities/archives/v2` |
| <a href='Sample-Uploads#archivedeletev1' title='ArchiveDeleteV1'>ArchiveDeleteV1</a> | Delete an archive that was uploaded previously |
| <a href='Sample-Uploads#archiveuploadv2' title='ArchiveUploadV2'>ArchiveUploadV2</a> | Uploads an archive and extracts files list from it. Operation is asynchronous use `/archives/entities/archives/v1` to check the status. After uploading, use `/archives/entities/extractions/v1` to copy the file to internal storage making it available for content analysis. |
| <a href='Sample-Uploads#extractionlistv1' title='ExtractionListV1'>ExtractionListV1</a> | Retrieves the files extractions in chunks. Status `done` means that all files were processed successfully. Status `error` means that at least one of the file could not be processed. |
| <a href='Sample-Uploads#extractiongetv1' title='ExtractionGetV1'>ExtractionGetV1</a> | Retrieves the files extraction operation statuses. Status `done` means that all files were processed successfully. Status `error` means that at least one of the file could not be processed. |
| <a href='Sample-Uploads#extractioncreatev1' title='ExtractionCreateV1'>ExtractionCreateV1</a> | Extracts files from an uploaded archive and copies them to internal storage making it available for content analysis. |
| <a href='Sample-Uploads#getsamplev3' title='GetSampleV3'>GetSampleV3</a> | Retrieves the file associated with the given ID (SHA256) |
| <a href='Sample-Uploads#uploadsamplev3' title='UploadSampleV3'>UploadSampleV3</a> | Upload a file for further cloud analysis. After uploading, call the specific analysis API endpoint. |
| <a href='Sample-Uploads#deletesamplev3' title='DeleteSampleV3'>DeleteSampleV3</a> | Removes a sample, including file, meta and submissions from the collection |

> Back to [Table of Contents](#table-of-contents)

## SaaS Security
| Operation ID | Description |
| :--- | :--- |
| <a href='SaaS-Security#getactivitymonitorv3' title='GetActivityMonitorV3'>GetActivityMonitorV3</a> | Get activity monitor. |
| <a href='SaaS-Security#getalertsv3' title='GetAlertsV3'>GetAlertsV3</a> | Get alerts. |
| <a href='SaaS-Security#getappinventory' title='GetAppInventory'>GetAppInventory</a> | Get application inventory. |
| <a href='SaaS-Security#getappinventoryusers' title='GetAppInventoryUsers'>GetAppInventoryUsers</a> | Get application inventory users. |
| <a href='SaaS-Security#getassetinventoryv3' title='GetAssetInventoryV3'>GetAssetInventoryV3</a> | Get asset inventory. |
| <a href='SaaS-Security#getdeviceinventoryv3' title='GetDeviceInventoryV3'>GetDeviceInventoryV3</a> | Get device inventory. |
| <a href='SaaS-Security#getintegrationsv3' title='GetIntegrationsV3'>GetIntegrationsV3</a> | Get integrations. |
| <a href='SaaS-Security#getmetricsv3' title='GetMetricsV3'>GetMetricsV3</a> | Get metrics. |
| <a href='SaaS-Security#getsecuritycheckaffectedv3' title='GetSecurityCheckAffectedV3'>GetSecurityCheckAffectedV3</a> | Get affected resources for security checks. |
| <a href='SaaS-Security#getsecuritycheckcomplianceV3' title='GetSecurityCheckComplianceV3'>GetSecurityCheckComplianceV3</a> | Get security check compliance. |
| <a href='SaaS-Security#getsecuritychecksv3' title='GetSecurityChecksV3'>GetSecurityChecksV3</a> | Get security checks. |
| <a href='SaaS-Security#getsupportedsaasv3' title='GetSupportedSaasV3'>GetSupportedSaasV3</a> | Get supported SaaS applications. |
| <a href='SaaS-Security#getsystemlogsv3' title='GetSystemLogsV3'>GetSystemLogsV3</a> | Get system logs. |
| <a href='SaaS-Security#getsystemusersv3' title='GetSystemUsersV3'>GetSystemUsersV3</a> | Get system users. |
| <a href='SaaS-Security#getuserinventoryv3' title='GetUserInventoryV3'>GetUserInventoryV3</a> | Get user inventory. |
| <a href='SaaS-Security#dismissaffectedentityv3' title='DismissAffectedEntityV3'>DismissAffectedEntityV3</a> | Dismiss affected entity. |
| <a href='SaaS-Security#dismisssecuritycheckv3' title='DismissSecurityCheckV3'>DismissSecurityCheckV3</a> | Dismiss security check. |
| <a href='SaaS-Security#integrationbuilderendtransactionv3' title='IntegrationBuilderEndTransactionV3'>IntegrationBuilderEndTransactionV3</a> | End integration builder transaction. |
| <a href='SaaS-Security#integrationbuildergetstatusv3' title='IntegrationBuilderGetStatusV3'>IntegrationBuilderGetStatusV3</a> | Get integration builder status. |
| <a href='SaaS-Security#integrationbuilderresetv3' title='IntegrationBuilderResetV3'>IntegrationBuilderResetV3</a> | Reset integration builder. |
| <a href='SaaS-Security#integrationbuilderuploadv3' title='IntegrationBuilderUploadV3'>IntegrationBuilderUploadV3</a> | Upload integration builder. |

> Back to [Table of Contents](#table-of-contents)

## Scheduled Reports
| Operation ID | Description |
| :--- | :--- |
| <a href='Scheduled-Reports#scheduled_reports_launch' title='scheduled_reports_launch'>scheduled_reports_launch</a> | Launch scheduled reports executions for the provided report IDs. |
| <a href='Scheduled-Reports#scheduled_reports_get' title='scheduled_reports_get'>scheduled_reports_get</a> | Retrieve scheduled reports for the provided report IDs. |
| <a href='Scheduled-Reports#scheduled_reports_query' title='scheduled_reports_query'>scheduled_reports_query</a> | Find all report IDs matching the query with filter |

> Back to [Table of Contents](#table-of-contents)

## Sensor Download
| Operation ID | Description |
| :--- | :--- |
| <a href='Sensor-Download#getcombinedsensorinstallersbyquery' title='GetCombinedSensorInstallersByQuery'>GetCombinedSensorInstallersByQuery</a> | Get sensor installer details by provided query |
| <a href='Sensor-Download#getcombinedsensorinstallersbyqueryv2' title='GetCombinedSensorInstallersByQueryV2'>GetCombinedSensorInstallersByQueryV2</a> | Get sensor installer details by provided query |
| <a href='Sensor-Download#downloadsensorinstallerbyid' title='DownloadSensorInstallerById'>DownloadSensorInstallerById</a> | Download sensor installer by SHA256 ID |
| <a href='Sensor-Download#downloadsensorinstallerbyidv2' title='DownloadSensorInstallerByIdV2'>DownloadSensorInstallerByIdV2</a> | Download sensor installer by SHA256 ID |
| <a href='Sensor-Download#getsensorinstallersentities' title='GetSensorInstallersEntities'>GetSensorInstallersEntities</a> | Get sensor installer details by provided SHA256 IDs |
| <a href='Sensor-Download#getsensorinstallersentitiesv2' title='GetSensorInstallersEntitiesV2'>GetSensorInstallersEntitiesV2</a> | Get sensor installer details by provided SHA256 IDs |
| <a href='Sensor-Download#getsensorinstallersccidbyquery' title='GetSensorInstallersCCIDByQuery'>GetSensorInstallersCCIDByQuery</a> | Get CCID to use with sensor installers |
| <a href='Sensor-Download#getsensorinstallersbyquery' title='GetSensorInstallersByQuery'>GetSensorInstallersByQuery</a> | Get sensor installer IDs by provided query |
| <a href='Sensor-Download#getsensorinstallersbyqueryv2' title='GetSensorInstallersByQueryV2'>GetSensorInstallersByQueryV2</a> | Get sensor installer IDs by provided query |
| <a href='Sensor-Download#getcombinedsensorinstallersbyqueryv3' title='GetCombinedSensorInstallersByQueryV3'>GetCombinedSensorInstallersByQueryV3</a> | Get sensor installer details by provided query. |
| <a href='Sensor-Download#downloadsensorinstallerbyidv3' title='DownloadSensorInstallerByIdV3'>DownloadSensorInstallerByIdV3</a> | Download sensor installer by SHA256 ID. |
| <a href='Sensor-Download#getsensorinstallersentitiesv3' title='GetSensorInstallersEntitiesV3'>GetSensorInstallersEntitiesV3</a> | Get sensor installer details by provided SHA256 IDs. |
| <a href='Sensor-Download#getsensorinstallersbyqueryv3' title='GetSensorInstallersByQueryV3'>GetSensorInstallersByQueryV3</a> | Get sensor installer IDs by provided query. |

> Back to [Table of Contents](#table-of-contents)

## Sensor Update Policies
| Operation ID | Description |
| :--- | :--- |
| <a href='Sensor-Update-Policy#revealuninstalltoken' title='revealUninstallToken'>revealUninstallToken</a> | Reveals an uninstall token for a specific device. To retrieve the bulk maintenance token pass the value 'MAINTENANCE' as the value for 'device_id' |
| <a href='Sensor-Update-Policy#querycombinedsensorupdatebuilds' title='queryCombinedSensorUpdateBuilds'>queryCombinedSensorUpdateBuilds</a> | Retrieve available builds for use with Sensor Update Policies |
| <a href='Sensor-Update-Policy#querycombinedsensorupdatekernels' title='queryCombinedSensorUpdateKernels'>queryCombinedSensorUpdateKernels</a> | Retrieve kernel compatibility info for Sensor Update Builds |
| <a href='Sensor-Update-Policy#querycombinedsensorupdatepolicymembers' title='queryCombinedSensorUpdatePolicyMembers'>queryCombinedSensorUpdatePolicyMembers</a> | Search for members of a Sensor Update Policy in your environment by providing a FQL filter and paging details. Returns a set of host details which match the filter criteria |
| <a href='Sensor-Update-Policy#querycombinedsensorupdatepolicies' title='queryCombinedSensorUpdatePolicies'>queryCombinedSensorUpdatePolicies</a> | Search for Sensor Update Policies in your environment by providing a FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <a href='Sensor-Update-Policy#querycombinedsensorupdatepoliciesv2' title='queryCombinedSensorUpdatePoliciesV2'>queryCombinedSensorUpdatePoliciesV2</a> | Search for Sensor Update Policies with additional support for uninstall protection in your environment by providing a FQL filter and paging details. Returns a set of Sensor Update Policies which match the filter criteria |
| <a href='Sensor-Update-Policy#performsensorupdatepoliciesaction' title='performSensorUpdatePoliciesAction'>performSensorUpdatePoliciesAction</a> | Perform the specified action on the Sensor Update Policies specified in the request |
| <a href='Sensor-Update-Policy#setsensorupdatepoliciesprecedence' title='setSensorUpdatePoliciesPrecedence'>setSensorUpdatePoliciesPrecedence</a> | Sets the precedence of Sensor Update Policies based on the order of IDs specified in the request. The first ID specified will have the highest precedence and the last ID specified will have the lowest. You must specify all non-Default Policies for a platform when updating precedence |
| <a href='Sensor-Update-Policy#getsensorupdatepolicies' title='getSensorUpdatePolicies'>getSensorUpdatePolicies</a> | Retrieve a set of Sensor Update Policies by specifying their IDs |
| <a href='Sensor-Update-Policy#createsensorupdatepolicies' title='createSensorUpdatePolicies'>createSensorUpdatePolicies</a> | Create Sensor Update Policies by specifying details about the policy to create |
| <a href='Sensor-Update-Policy#deletesensorupdatepolicies' title='deleteSensorUpdatePolicies'>deleteSensorUpdatePolicies</a> | Delete a set of Sensor Update Policies by specifying their IDs |
| <a href='Sensor-Update-Policy#updatesensorupdatepolicies' title='updateSensorUpdatePolicies'>updateSensorUpdatePolicies</a> | Update Sensor Update Policies by specifying the ID of the policy and details to update |
| <a href='Sensor-Update-Policy#getsensorupdatepoliciesv2' title='getSensorUpdatePoliciesV2'>getSensorUpdatePoliciesV2</a> | Retrieve a set of Sensor Update Policies with additional support for uninstall protection by specifying their IDs |
| <a href='Sensor-Update-Policy#createsensorupdatepoliciesv2' title='createSensorUpdatePoliciesV2'>createSensorUpdatePoliciesV2</a> | Create Sensor Update Policies by specifying details about the policy to create with additional support for uninstall protection |
| <a href='Sensor-Update-Policy#updatesensorupdatepoliciesv2' title='updateSensorUpdatePoliciesV2'>updateSensorUpdatePoliciesV2</a> | Update Sensor Update Policies by specifying the ID of the policy and details to update with additional support for uninstall protection |
| <a href='Sensor-Update-Policy#querysensorupdatekernelsdistinct' title='querySensorUpdateKernelsDistinct'>querySensorUpdateKernelsDistinct</a> | Retrieve kernel compatibility info for Sensor Update Builds |
| <a href='Sensor-Update-Policy#querysensorupdatepolicymembers' title='querySensorUpdatePolicyMembers'>querySensorUpdatePolicyMembers</a> | Search for members of a Sensor Update Policy in your environment by providing a FQL filter and paging details. Returns a set of Agent IDs which match the filter criteria |
| <a href='Sensor-Update-Policy#querysensorupdatepolicies' title='querySensorUpdatePolicies'>querySensorUpdatePolicies</a> | Search for Sensor Update Policies in your environment by providing a FQL filter and paging details. Returns a set of Sensor Update Policy IDs which match the filter criteria |

> Back to [Table of Contents](#table-of-contents)

## Sensor Usage
| Operation ID | Description |
| :--- | :--- |
| <a href='Sensor-Usage#getsensorusagehourly' title='GetSensorUsageHourly'>GetSensorUsageHourly</a> | Fetches hourly average. Each data point represents the average of how many unique AIDs were seen per hour. |
| <a href='Sensor-Usage#getsensorusageweekly' title='GetSensorUsageWeekly'>GetSensorUsageWeekly</a> | Fetches weekly average. Each data point represents the average of how many unique AIDs were seen per week for the previous 28 days. |

> Back to [Table of Contents](#table-of-contents)

## Sensor Visibility Exclusions
| Operation ID | Description |
| :--- | :--- |
| <a href='Sensor-Visibility-Exclusions#getsensorvisibilityexclusionsv1' title='getSensorVisibilityExclusionsV1'>getSensorVisibilityExclusionsV1</a> | Get a set of Sensor Visibility Exclusions by specifying their IDs |
| <a href='Sensor-Visibility-Exclusions#createsvexclusionsv1' title='createSVExclusionsV1'>createSVExclusionsV1</a> | Create the sensor visibility exclusions |
| <a href='Sensor-Visibility-Exclusions#deletesensorvisibilityexclusionsv1' title='deleteSensorVisibilityExclusionsV1'>deleteSensorVisibilityExclusionsV1</a> | Delete the sensor visibility exclusions by id |
| <a href='Sensor-Visibility-Exclusions#updatesensorvisibilityexclusionsv1' title='updateSensorVisibilityExclusionsV1'>updateSensorVisibilityExclusionsV1</a> | Update the sensor visibility exclusions |
| <a href='Sensor-Visibility-Exclusions#querysensorvisibilityexclusionsv1' title='querySensorVisibilityExclusionsV1'>querySensorVisibilityExclusionsV1</a> | Search for sensor visibility exclusions. |

> Back to [Table of Contents](#table-of-contents)

## Serverless Exports
| Operation ID | Description |
| :--- | :--- |
| <a href='Serverless-Exports#downloadexportfilemixin0' title='DownloadExportFileMixin0'>DownloadExportFileMixin0</a> | Download an export file. |
| <a href='Serverless-Exports#launchexportjobmixin0' title='LaunchExportJobMixin0'>LaunchExportJobMixin0</a> | Launch an export job of a Lambda Security resource. |
| <a href='Serverless-Exports#queryexportjobsmixin0' title='QueryExportJobsMixin0'>QueryExportJobsMixin0</a> | Query export jobs entities. |
| <a href='Serverless-Exports#readexportjobsmixin0' title='ReadExportJobsMixin0'>ReadExportJobsMixin0</a> | Read export jobs entities. |

> Back to [Table of Contents](#table-of-contents)

## Spotlight Evaluation Logic
| Operation ID | Description |
| :--- | :--- |
| <a href='Spotlight-Evaluation-Logic#combinedqueryevaluationlogic' title='combinedQueryEvaluationLogic'>combinedQueryEvaluationLogic</a> | Search for evaluation logic in your environment by providing a FQL filter and paging details. Returns a set of evaluation logic entities which match the filter criteria. |
| <a href='Spotlight-Evaluation-Logic#combinedsupportedevaluationext' title='combinedSupportedEvaluationExt'>combinedSupportedEvaluationExt</a> | Perform a combined query and get for RiskSupportedEvaluation entities. |
| <a href='Spotlight-Evaluation-Logic#getevaluationlogic' title='getEvaluationLogic'>getEvaluationLogic</a> | Get details on evaluation logic items by providing one or more IDs. |
| <a href='Spotlight-Evaluation-Logic#queryevaluationlogic' title='queryEvaluationLogic'>queryEvaluationLogic</a> | Search for evaluation logic in your environment by providing a FQL filter and paging details. Returns a set of evaluation logic IDs which match the filter criteria. |


> Back to [Table of Contents](#table-of-contents)

## Spotlight Vulnerabilities
| Operation ID | Description |
| :--- | :--- |
| <a href='Spotlight-Vulnerabilities#combinedqueryvulnerabilities' title='combinedQueryVulnerabilities'>combinedQueryVulnerabilities</a> | Search for Vulnerabilities in your environment by providing a FQL filter and paging details. Returns a set of Vulnerability entities which match the filter criteria |
| <a href='Spotlight-Vulnerabilities#getremediationsv2' title='getRemediationsV2'>getRemediationsV2</a> | Get details on remediation by providing one or more IDs |
| <a href='Spotlight-Vulnerabilities#getvulnerabilities' title='getVulnerabilities'>getVulnerabilities</a> | Get details on vulnerabilities by providing one or more IDs |
| <a href='Spotlight-Vulnerabilities#queryvulnerabilities' title='queryVulnerabilities'>queryVulnerabilities</a> | Search for Vulnerabilities in your environment by providing a FQL filter and paging details. Returns a set of Vulnerability IDs which match the filter criteria |

> Back to [Table of Contents](#table-of-contents)

## Spotlight Vulnerability Metadata
| Operation ID | Description |
| :--- | :--- |
| <a href='Spotlight-Vulnerability-Metadata#combinevulnmetadataext' title='combineVulnMetadataExt'>combineVulnMetadataExt</a> | Perform a combined query and get operation for retrieving Risk (vulnerability metadata) entities. |

> Back to [Table of Contents](#table-of-contents)

## Tailored Intelligence
| Operation ID | Description |
| :--- | :--- |
| <a href='Tailored-Intelligence#geteventsbody' title='GetEventsBody'>GetEventsBody</a> | Get event body for the provided event ID |
| <a href='Tailored-Intelligence#geteventsentities' title='GetEventsEntities'>GetEventsEntities</a> | Get events entities for specified ids. |
| <a href='Tailored-Intelligence#queryevents' title='QueryEvents'>QueryEvents</a> | Get events ids that match the provided filter criteria. |
| <a href='Tailored-Intelligence#getrulesentities' title='GetRulesEntities'>GetRulesEntities</a> | Get rules entities for specified ids. |
| <a href='Tailored-Intelligence#queryrules' title='QueryRules'>QueryRules</a> | Get rules ids that match the provided filter criteria. |

> Back to [Table of Contents](#table-of-contents)

## ThreatGraph
| Operation ID | Description |
| :--- | :--- |
| <a href='ThreatGraph#combined_edges_get' title='combined_edges_get'>combined_edges_get</a> | Retrieve edges for a given vertex id.  One edge type must be specified |
| <a href='ThreatGraph#combined_ran_on_get' title='combined_ran_on_get'>combined_ran_on_get</a> | Look up instances of indicators such as hashes, domain names, and ip addresses that have been seen on devices in your environment. |
| <a href='ThreatGraph#combined_summary_get' title='combined_summary_get'>combined_summary_get</a> | Retrieve summary for a given vertex ID |
| <a href='ThreatGraph#entities_vertices_get' title='entities_vertices_get'>entities_vertices_get</a> | Retrieve metadata for a given vertex ID |
| <a href='ThreatGraph#entities_vertices_getv2' title='entities_vertices_getv2'>entities_vertices_getv2</a> | Retrieve metadata for a given vertex ID |
| <a href='ThreatGraph#queries_edgetypes_get' title='queries_edgetypes_get'>queries_edgetypes_get</a> | Show all available edge types |

> Back to [Table of Contents](#table-of-contents)

## Unidentified Containers
| Operation ID | Description |
| :--- | :--- |
| <a href='Unidentified-Containers#readunidentifiedcontainersbydaterangecount' title='ReadUnidentifiedContainersByDateRangeCount'>ReadUnidentifiedContainersByDateRangeCount</a> | Returns the count of Unidentified Containers over the last 7 days |
| <a href='Unidentified-Containers#readunidentifiedcontainerscount' title='ReadUnidentifiedContainersCount'>ReadUnidentifiedContainersCount</a> | Returns the total count of Unidentified Containers over a time period |
| <a href='Unidentified-Containers#searchandreadunidentifiedcontainers' title='SearchAndReadUnidentifiedContainers'>SearchAndReadUnidentifiedContainers</a> | Search Unidentified Containers by the provided search criteria |

> Back to [Table of Contents](#table-of-contents)

## User Management
| Operation ID | Description |
| :--- | :--- |
| <a href='User-Management#aggregateusersv1' title='aggregateUsersV1'>aggregateUsersV1</a> | Get user aggregates as specified via json in request body. |
| <a href='User-Management#combineduserrolesv1' title='combinedUserRolesV1'>combinedUserRolesV1</a> | Get User Grant(s). This endpoint lists both direct as well as flight control grants between a User and a Customer. |
| <a href='User-Management#combineduserrolesv2' title='CombinedUserRolesV2'>CombinedUserRolesV2</a> | Get User Grant(s). This operation lists both direct as well as flight control grants between a User and a Customer. |
| <a href='User-Management#entitiesrolesv1' title='entitiesRolesV1'>entitiesRolesV1</a> <br/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | Get info about a role |
| <a href='User-Management#entitiesrolesgetv2' title='entitiesRolesGETV2'>entitiesRolesGETV2</a> | Get info about a role |
| <a href='User-Management#useractionv1' title='userActionV1'>userActionV1</a> | Apply actions to one or more User. Available action names: reset_2fa, reset_password. User UUIDs can be provided in `ids` param as part of request payload. |
| <a href='User-Management#userrolesactionv1' title='userRolesActionV1'>userRolesActionV1</a> | Grant or Revoke one or more role(s) to a user against a CID. User UUID, CID and Role ID(s) can be provided in request payload. Available Action(s) : grant, revoke |
| <a href='User-Management#retrieveusersgetv1' title='retrieveUsersGETV1'>retrieveUsersGETV1</a> | Get info about users including their name, UID and CID by providing user UUIDs |
| <a href='User-Management#createuserv1' title='createUserV1'>createUserV1</a> | Create a new user. After creating a user, assign one or more roles with POST '/user-management/entities/user-role-actions/v1' |
| <a href='User-Management#deleteuserv1' title='deleteUserV1'>deleteUserV1</a> | Delete a user permanently. |
| <a href='User-Management#updateuserv1' title='updateUserV1'>updateUserV1</a> | Modify an existing user's first or last name. |
| <a href='User-Management#queriesrolesv1' title='queriesRolesV1'>queriesRolesV1</a> | Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/user-management/entities/roles/v1`. |
| <a href='User-Management#queryuserv1' title='queryUserV1'>queryUserV1</a> | List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/user-management/entities/users/GET/v1`. |
| <a href='User-Management#getroles' title='GetRoles'>GetRoles</a> | Deprecated : Please use GET /user-management/entities/roles/v1. Get info about a role |
| <a href='User-Management#grantuserroleids' title='GrantUserRoleIds'>GrantUserRoleIds</a> | Deprecated : Please use POST /user-management/entities/user-role-actions/v1. Assign one or more roles to a user |
| <a href='User-Management#revokeuserroleids' title='RevokeUserRoleIds'>RevokeUserRoleIds</a> | Deprecated : Please use POST /user-management/entities/user-role-actions/v1. Revoke one or more roles from a user |
| <a href='User-Management#getavailableroleids' title='GetAvailableRoleIds'>GetAvailableRoleIds</a> | Deprecated : Please use GET /user-management/queries/roles/v1. Show role IDs for all roles available in your customer account. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| <a href='User-Management#getuserroleids' title='GetUserRoleIds'>GetUserRoleIds</a> | Deprecated : Please use GET /user-management/combined/user-roles/v1. Show role IDs of roles assigned to a user. For more information on each role, provide the role ID to `/customer/entities/roles/v1`. |
| <a href='User-Management#retrieveuser' title='retrieveUser'>retrieveUser</a> | Deprecated : Please use POST /user-management/entities/users/GET/v1. Get info about a user |
| <a href='User-Management#createuser' title='CreateUser'>CreateUser</a> | Deprecated : Please use POST /user-management/entities/users/v1. Create a new user. After creating a user, assign one or more roles with POST /user-roles/entities/user-roles/v1 |
| <a href='User-Management#deleteuser' title='DeleteUser'>DeleteUser</a> | Deprecated : Please use DELETE /user-management/entities/users/v1. Delete a user permanently |
| <a href='User-Management#updateuser' title='UpdateUser'>UpdateUser</a> | Deprecated : Please use PATCH /user-management/entities/users/v1. Modify an existing user's first or last name |
| <a href='User-Management#retrieveemailsbycid' title='RetrieveEmailsByCID'>RetrieveEmailsByCID</a> | Deprecated : Please use POST /user-management/entities/users/GET/v1. List the usernames (usually an email address) for all users in your customer account |
| <a href='User-Management#retrieveuseruuidsbycid' title='RetrieveUserUUIDsByCID'>RetrieveUserUUIDsByCID</a> | Deprecated : Please use GET /user-management/queries/users/v1. List user IDs for all users in your customer account. For more information on each user, provide the user ID to `/users/entities/user/v1`. |
| <a href='User-Management#retrieveuseruuid' title='RetrieveUserUUID'>RetrieveUserUUID</a> | Deprecated : Please use GET /user-management/queries/users/v1. Get a user's ID by providing a username (usually an email address) |

> Back to [Table of Contents](#table-of-contents)

## Workflows
| Operation ID | Description |
| :--- | :--- |
| <a href="Workflows#workflowexecute" title="WorkflowExecute">WorkflowExecute</a> | Executes an on-demand Workflow, the body is JSON used to trigger the execution, the response the execution ID(s). |
| <a href="Workflows#workflowexecuteinternal" title="WorkflowExecuteInternal">WorkflowExecuteInternal</a> | Executes an on-demand Workflow, the body is JSON used to trigger the execution, the response the execution ID(s). |
| <a href="Workflows#workflowmockexecute" title="WorkflowMockExecute">WorkflowMockExecute</a> | Executes an on-demand Workflow with mocks. |
| <a href="Workflows#workflowexecutionsaction" title="WorkflowExecutionsAction">WorkflowExecutionsAction</a> | Allows a user to resume/retry a failed workflow execution. |
| <a href="Workflows#workflowexecutionresults" title="WorkflowExecutionResults">WorkflowExecutionResults</a> | Get execution result of a given execution. |
| <a href="Workflows#workflowsystemdefinitionsdeprovision" title="WorkflowSystemDefinitionsDeProvision">WorkflowSystemDefinitionsDeProvision</a> | Deprovisions a system definition that was previously provisioned on the target CID. |
| <a href="Workflows#workflowsystemdefinitionspromote" title="WorkflowSystemDefinitionsPromote">WorkflowSystemDefinitionsPromote</a> | Promote a version of a system definition. |
| <a href="Workflows#workflowsystemdefinitionsprovision" title="WorkflowSystemDefinitionsProvision">WorkflowSystemDefinitionsProvision</a> | Provisions a system definition onto the target CID by using the template and provided parameters. |
| <a href='Workflows#workflowactivitiescombined' title='WorkflowActivitiesCombined'>WorkflowActivitiesCombined</a> | Search workflow activities based on the provided filter |
| <a href='Workflows#workflowactivitiescontentcombined' title='WorkflowActivitiesContentCombined'>WorkflowActivitiesContentCombined</a> | Search for activities by name. Returns all supported activities if no filter is specified. |
| <a href='Workflows#workflowdefinitionscombined' title='WorkflowDefinitionsCombined'>WorkflowDefinitionsCombined</a> | Search workflow definitions based on the provided filter |
| <a href='Workflows#workflowexecutionscombined' title='WorkflowExecutionsCombined'>WorkflowExecutionsCombined</a> | Search workflow executions based on the provided filter |
| <a href='Workflows#workflowtriggerscombined' title='WorkflowTriggersCombined'>WorkflowTriggersCombined</a> | Search workflow triggers based on the provided filter |
| <a href='Workflows#workflowdefinitionsexport' title='WorkflowDefinitionsExport'>WorkflowDefinitionsExport</a> | Exports a workflow definition for the given definition ID |
| <a href='Workflows#workflowdefinitionsimport' title='WorkflowDefinitionsImport'>WorkflowDefinitionsImport</a> | Imports a workflow definition based on the provided model |
| <a href='Workflows#workflowdefinitionsstatus' title='WorkflowDefinitionsStatus'>WorkflowDefinitionsStatus</a> | Get the status of a workflow definition. |
| <a href='Workflows#workflowdefinitionsupdate' title='WorkflowDefinitionsUpdate'>WorkflowDefinitionsUpdate</a> | Updates a workflow definition based on the provided model. |
| <a href='Workflows#workflowgethumaninputv1' title='WorkflowGetHumanInputV1'>WorkflowGetHumanInputV1</a> | Gets one or more specific human inputs by their IDs. |
| <a href='Workflows#workflowupdatehumaninputv1' title='WorkflowUpdateHumanInputV1'>WorkflowUpdateHumanInputV1</a> | Provides an input in response to a human input action. Depending on action configuration, one or more of Approve, Decline, and/or Escalate are permitted. |
| <a href='Workflows#workflowexecutesinglenodenv1' title='WorkflowExecuteSingleNodeV1'>WorkflowExecuteSingleNodeV1</a> | Executes a single activity node. |
| <a href='Workflows#v1_child_executions_query' title='v1_child_executions_query'>v1_child_executions_query</a> | Search for child executions by providing a FQL filter and paging details. |

> Back to [Table of Contents](#table-of-contents)

## Zero Trust Assessment
| Operation ID | Description |
| :--- | :--- |
| <a href='Zero-Trust-Assessment#getassessmentv1' title='getAssessmentV1'>getAssessmentV1</a> | Get Zero Trust Assessment data for one or more hosts by providing agent IDs (AID) and a customer ID (CID). |
| <a href='Zero-Trust-Assessment#getauditv1' title='getAuditV1'>getAuditV1</a> | Get the Zero Trust Assessment audit report for one customer ID (CID). |
| <a href='Zero-Trust-Assessment#getassessmentsbyscorev1' title='getAssessmentsByScoreV1'>getAssessmentsByScoreV1</a> | Get Zero Trust Assessment data for one or more hosts by providing a customer ID (CID) and a range of scores. |


> Back to [Table of Contents](#table-of-contents)
