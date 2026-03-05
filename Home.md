![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Welcome to the FalconPy Wiki 

![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)

This wiki provides documentation for FalconPy, the CrowdStrike Falcon API Software Development Kit.


## What is the FalconPy SDK for?
The FalconPy SDK contains a collection of Python classes that abstract CrowdStrike Falcon OAuth2 API interaction, 
removing duplicative code and allowing developers to focus on just the logic of their solution requirements. 

## SDK Contents

[![Available Classes](https://img.shields.io/badge/available%20classes-112-yellowgreen?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](Operations-by-Collection)

[![Deprecated Classes](https://img.shields.io/badge/deprecated%20classes-5-orange?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](Operations-by-Collection)
[![Available API Operations](https://img.shields.io/badge/available%20api%20operations-1364-yellowgreen?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](All-Operations)


This SDK provides two distinct methods for interacting with the CrowdStrike Falcon OAuth2 API.

| [Service Classes](Basic-Service-Class-usage) | [The Uber Class](Basic-Uber-Class-usage) |
| :-- | :-- |
| ![Service Classes](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/service-class-relationships.png) | ![The Uber Class](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/uber-class-relationships.png) |
| Representing a single service collection, Service Classes have methods defined for every available operation within that specific service collection. | A single harness for interacting with the entire API, the Uber Class can interact with [every available operation](All-Operations) within every [service collection](Operations-by-Collection).|

### Service Collections
There are currently 106 Service Classes defined that provide an interface to individual service collections within the CrowdStrike Falcon OAuth2 API. 

| Service Collection | Service Class Name | Functional API Scope |
| :---- | :--- | :--- |
| Admission Control Policies | [AdmissionControlPolicies](Admission-Control-Policies) | CrowdStrike Falcon Admission Control Policies |
| Alerts | [Alerts](Alerts) | CrowdStrike Falcon Alerts |
| API Integrations | [APIIntegrations](API-Integrations) | CrowdStrike Falcon API Integrations |
| ASPM | [ASPM](ASPM) | CrowdStrike Falcon ASPM |
| CAO Hunting | [CAOHunting](CAO-Hunting) | CrowdStrike Falcon Counter Adversary Operations Hunting |
| Case Management | [CaseManagement](Case-Management) | CrowdStrike Falcon Case Management |
| Certificate Based Exclusions | [CertificateBasedExclusions](Certificate-Based-Exclusions) | CrowdStrike Falcon Certificate Based Exclusions |
| Cloud AWS Registration | [CloudAWSRegistration](Cloud-AWS-Registration) | CrowdStrike Falcon Cloud AWS Registration |
| Cloud Azure Registration | [CloudAzureRegistration](Cloud-Azure-Registration) | CrowdStrike Falcon Cloud Azure Registration |
| Cloud GCP Registration | [CloudGCPRegistration](Cloud-GCP-Registration) | CrowdStrike Falcon Cloud GCP Registration |
| Cloud OCI Registration | [CloudOCIRegistration](Cloud-OCI-Registration) | CrowdStrike Falcon Cloud OCI Registration |
| Cloud Policies | [CloudPolicies](Cloud-Policies) | CrowdStrike Falcon Cloud Policies |
| Cloud Connect AWS <BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | [CloudConnectAWS](Cloud-Connect-AWS) <BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | CrowdStrike Falcon Discover for Cloud and Containers (AWS) |
| Cloud Security Assets | [CloudSecurityAssets](Cloud-Security-Assets) | CrowdStrike Falcon Cloud Security Assets |
| Cloud Security | [CloudSecurity](Cloud-Security) | CrowdStrike Falcon Cloud Security |
| Cloud Security Compliance | [CloudSecurityCompliance](Cloud-Security-Compliance) | CrowdStrike Falcon Cloud Security Compliance |
| Cloud Security Detections | [CloudSecurityDetections](Cloud-Security-Detections) | CrowdStrike Falcon Cloud Security Detections |
| Cloud Snapshots | [CloudSnapshots](Cloud-Snapshots) | CrowdStrike Falcon Horizon Cloud Snapshots |
| Configuration Assessment | [ConfigurationAssessment](Configuration-Assessment) | CrowdStrike Falcon Configuration Assessment |
| Configuration Assessment Evaluation Logic | [ConfigurationAssessmentEvaluationLogic](Configuration-Assessment-Evaluation-Logic) | CrowdStrike Falcon Configuration Assessment Evaluation Logic |
| Container Alerts | [ContainerAlerts](Container-Alerts) | CrowdStrike Falcon Container Alerts |
| Container Detections | [ContainerDetections](Container-Detections) | CrowdStrike Falcon Container Detections |
| Container Image Compliance | [ContainerImageCompliance](Container-Image-Compliance) | CrowdStrike Falcon Container Image Compliance |
| Container Images | [ContainerImages](Container-Images) | CrowdStrike Falcon Container Images |
| Container Packages | [ContainerPackages](Container-Packages) | CrowdStrike Falcon Container Packages |
| Container Vulnerabilities | [ContainerVulnerabilities](Container-Vulnerabilities) | CrowdStrike Falcon Container Vulnerabilities |
| Content Update Policies | [ContentUpdatePolicies](Content-Update-Policies) | CrowdStrike Falcon Content Update Policies |
| Correlation Rules | [CorrelationRules](Correlation-Rules) | CrowdStrike Falcon Correlation Rules |
| Correlation Rules Admin | [CorrelationRulesAdmin](Correlation-Rules-Admin) | CrowdStrike Falcon Correlation Rules Admin |
| CSPM Registration| [CSPMRegistration](CSPM-Registration) | CrowdStrike Falcon Horizon |
| Custom IOA | [CustomIOA](Custom-IOA) | CrowdStrike Falcon Custom Indicators of Attack |
| Custom Storage | [CustomStorage](Custom-Storage) | CrowdStrike Falcon Custom Storage |
| D4C Registration <BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | [D4CRegistration](D4C-Registration) <BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | CrowdStrike Falcon Discover for Cloud and Containers (Azure / GCP) |
| Data Protection Configuration | [DataProtectionConfiguration](Data-Protection-Configuration) | CrowdStrike Falcon Data Protection Configuration |
| DataScanner <BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | [DataScanner](DataScanner) <BR/>![Deprecated](https://img.shields.io/badge/-deprecated-red) | CrowdStrike Falcon DataScanner |
| Delivery Settings | [DeliverySettings](Delivery-Settings) | CrowdStrike Falcon Delivery Settings |
| Deployments | [Deployments](Deployments) | CrowdStrike Falcon Deployments |
| Detects | [Detects](Detects) | CrowdStrike Falcon Detections |
| Device Content | [DeviceContent](Device-Content) | CrowdStrike Falcon Device Content |
| Device Control Policies | [DeviceControlPolicies](Device-Control-Policies) | CrowdStrike Falcon Device Control |
| Discover | [Discover](Discover) | CrowdStrike Falcon Discover |
| Downloads | [Downloads](Downloads) | CrowdStrike Falcon Downloads |
| Drift Indicators | [DriftIndicators](Drift-Indicators) | CrowdStrike Falcon Drift Indicators |
| Event Streams | [EventStreams](Event-Streams) | CrowdStrike Falcon Event Streams |
| Exposure Management | [ExposureManagement](Exposure-Management) | CrowdStrike Falcon Exposure Management |
| FaaS Execution | [FaaSExecution](FaaS-Execution) | CrowdStrike Falcon FaaS Execution |
| Falcon Complete Dashboard | [FalconCompleteDashboard](Falcon-Complete-Dashboard) | CrowdStrike Falcon Complete Dashboard |
| Falcon Container | [FalconContainer](Falcon-Container) | CrowdStrike Falcon Container |
| Falcon Intelligence Sandbox | [FalconXSandbox](Falconx-Sandbox) | CrowdStrike Falcon Intelligence Sandbox |
| FDR | [FDR](FDR) | CrowdStrike Falcon Data Replicator |
| FileVantage | [FileVantage](FileVantage) | CrowdStrike Falcon FileVantage |
| Firewall Management | [FirewallManagement](Firewall-Management) | CrowdStrike Falcon Firewall Management |
| Firewall Policies | [FirewallPolicies](Firewall-Policies) | CrowdStrike Falcon Firewall Policy Management |
| Flight Control | [MSSP (Flight Control)](MSSP) | CrowdStrike Falcon Flight Control |
| Foundry LogScale | [FoundryLogScale](Foundry-LogScale) | CrowdStrike Falcon Foundry LogScale |
| Host Group | [HostGroup](Host-Group) | CrowdStrike Falcon Host Groups |
| Host Migration| [HostMigration](Host-Migration) | CrowdStrike Falcon Host Migration |
| Hosts | [Hosts](Hosts) | CrowdStrike Falcon Hosts |
| Identity Protection | [IdentityProtection](Identity-Protection) | CrowdStrike Falcon Identity Protection |
| Image Assessment Policies | [ImageAssessmentPolicies](Image-Assessment-Policies) | CrowdStrike Image Assessment Policies |
| Incidents | [Incidents](Incidents) | CrowdStrike Falcon Incidents and Detection Monitoring |
| Installation Tokens | [InstallationTokens](Installation-Tokens) | CrowdStrike Falcon Installation Tokens |
| Intel | [Intel](Intel) | CrowdStrike Falcon Threat Intel |
| Intelligence Feeds | [Intelligence Feeds](Intelligence-Feeds) | CrowdStrike Falcon Intelligence Feeds |
| Intelligence Indicator Graph | [IntelligenceIndicatorGraph](Intelligence-Indicator-Graph) | CrowdStrike Falcon Intelligence Indicator Graph |
| IOA Exclusions | [IOAExclusions](IOA-Exclusions) | CrowdStrike Falcon Indicators of Attack Exclusions |
| IOC | [IOC](IOC) | CrowdStrike Falcon Custom Indicators of Compromise v2 |
| IOCs &nbsp;&nbsp;![Deprecated](https://img.shields.io/badge/-deprecated-red) | [IOCs](IOCs) &nbsp;&nbsp;![Deprecated](https://img.shields.io/badge/-deprecated-red) | CrowdStrike Falcon Custom Indicators of Compromise |
| IT Automation | [IT Automation](IT-Automation) | CrowdStrike IT Automation Collection |
| Kubernetes Container Compliance | [KubernetesContainerCompliance](Kubernetes-Container-Compliance) | CrowdStrike Falcon Kubernetes Container Compliance |
| Kubernetes Protection | [KubernetesProtection](Kubernetes-Protection) | CrowdStrike Falcon Kubernetes Protection |
| MalQuery | [MalQuery](MalQuery) | CrowdStrike Falcon Malquery |
| Message Center | [MessageCenter](Message-Center) | CrowdStrike Message Center |
| ML Exclusions | [MLExclusions](Ml-Exclusions) | CrowdStrike Falcon ML Exclusions |
| Mobile Enrollment | [MobileEnrollment](Mobile-Enrollment) | CrowdStrike Falcon Mobile Enrollment |
| NGSIEM | [NGSIEM](NGSIEM) | CrowdStrike Next-Gen SIEM |
| OAuth2 | [OAuth2](OAuth2) | CrowdStrike Falcon OAuth2 Token |
| On Demand Scan | [ODS](ODS) | CrowdStrike Falcon On Demand Scan |
| Overwatch Dashboard | [OverwatchDashboard](Overwatch-Dashboard) | CrowdStrike Falcon Overwatch Dashboard |
| Prevention Policy | [PreventionPolicy](Prevention-Policy) | CrowdStrike Falcon Prevention Policy |
| Quarantine | [Quarantine](Quarantine) | CrowdStrike Falcon Quarantine |
| Quick Scan | [QuickScan](Quick-Scan) | CrowdStrike Falcon Quick Scan |
| Quick Scan Pro | [QuickScanPro](Quick-Scan-Pro) | CrowdStrike Falcon Quick Scan Pro |
| Real Time Response Admin | [RealTimeResponseAdmin](Real-Time-Response-Admin) | CrowdStrike Falcon Real Time Response (RTR) Administration |
| Real Time Response | [RealTimeResponse](Real-Time-Response) | CrowdStrike Falcon Real Time Response (RTR) |
| Real Time Response Audit | [RealTimeResponseAudit](Real-Time-Response-Audit) | CrowdStrike Real Time Response Audit |
| Recon | [Recon](Recon) | CrowdStrike Falcon Recon |
| Report Executions | [ReportExecutions](Report-Executions) | CrowdStrike Falcon Report Executions |
| Response Policies | [ResponsePolicies](Response-Policies) | CrowdStrike Falcon Real Time Response Policies |
| Sample Uploads | [SampleUploads](Sample-Uploads) | CrowdStrike Falcon Sample Uploads |
| SaaS Security | [SaaSecurity](SaaS-Security) | CrowdStrike Falcon SaaS Security |
| Scheduled Reports | [ScheduledReports](Scheduled-Reports) | CrowdStrike Falcon Scheduled Reports |
| Sensor Download | [SensorDownload](Sensor-Download) | CrowdStrike Falcon Sensor Download |
| Sensor Update Policy | [SensorUpdatePolicy](Sensor-Update-Policy) | CrowdStrike Falcon Sensor Policy Management |
| Sensor Usage | [SensorUsage](Sensor-Usage) | CrowdStrike Sensor Usage |
| Sensor Visibility Exclusions | [SensorVisibilityExclusions](Sensor-Visibility-Exclusions) | CrowdStrike Falcon Sensor Visibility Exclusions |
| Serverless Exports | [ServerlessExports](Serverless-Exports) | CrowdStrike Falcon Serverless Exports |
| Spotlight Evaluation Logic | [SpotlightEvaluationLogic](Spotlight-Evaluation-Logic) | CrowdStrike Falcon Spotlight Evaluation Logic |
| Spotlight Vulnerabilities | [SpotlightVulnerabilities](Spotlight-Vulnerabilities) | CrowdStrike Falcon Spotlight |
| Spotlight Vulnerability Metadata | [SpotlightVulnerabilityMetadata](Spotlight-Vulnerability-Metadata) | CrowdStrike Falcon Spotlight Vulnerability Metadata |
| Tailored Intelligence | [TailoredIntelligence](Tailored-Intelligence) | CrowdStrike Falcon Tailored Intelligence |
| ThreatGraph | [ThreatGraph](ThreatGraph) | CrowdStrike Falcon ThreatGraph |
| Unidentified Containers | [UnidentifiedContainers](Unidentified-Containers) | CrowdStrike Falcon Unidentified Containers |
| User Management | [UserManagement](User-Management) | CrowdStrike Falcon User and Roles |
| Workflows | [Workflows](Workflows) | CrowdStrike Falcon Workflows |
| Zero Trust Assessment | [ZeroTrustAssessment](Zero-Trust-Assessment) | CrowdStrike Falcon Zero Trust Assessment |

## Installation
![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)
![PyPI](https://img.shields.io/pypi/v/crowdstrike-falconpy)
![PyPI - Implementation](https://img.shields.io/pypi/implementation/crowdstrike-falconpy)
![PyPI - Python Version](https://img.shields.io/pypi/pyversions/crowdstrike-falconpy)
![PyPI - Wheel](https://img.shields.io/pypi/wheel/crowdstrike-falconpy)

More details regarding installation can be found at [Installation, Upgrades and Removal](Installation-Upgrades-and-Removal).

## Basic usage
While both solutions provide equivalent functionality, the usage patterns between Service Classes and the Uber Class differ slightly.
Review the detail provided by the following links for examples of these syntactic differences.
You can also find more detailed examples within the service collection wiki pages and the [Samples Collection](https://github.com/CrowdStrike/falconpy/tree/main/samples).

If you still have questions, please reach out to us on the [discussion board](https://github.com/CrowdStrike/falconpy/discussions).

+ [Basic Service Class usage](Basic-Service-Class-usage)
+ [Basic Uber Class usage](Basic-Uber-Class-usage)
+ [Samples Collection](https://github.com/CrowdStrike/falconpy/tree/main/samples)

## Configuration
FalconPy supports multiple [configuration options](Environment-Configuration) to customize functionality to meet your specific requirements.

## Advanced topics
More advanced details regarding FalconPy usage and functionality can be found in the following pages.

+ [API Operations Overview](Operations-Overview)
+ [Authentication](Authenticating-to-the-API)
+ [Extensibility](Extensibility)
+ [Falcon Query Language (FQL)](Falcon-Query-Language)
+ [Glossary of Terms](Terminology)
+ [Debug Logging](Logging)
+ [Payload Handling](Payload-Handling)
+ [Response Handling](Response-Handling)

## CrowdStrike FalconPy is completely _free_
![PyPI - License](https://img.shields.io/pypi/l/crowdstrike-falconpy)

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <https://unlicense.org>
