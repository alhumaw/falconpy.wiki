![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Falcon Intelligence Sandbox service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)
[![Samples Available](https://img.shields.io/badge/-Sample_Code-red?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)](https://github.com/CrowdStrike/falconpy/tree/main/samples/falconx_sandbox)

> This service collection has [code examples](https://github.com/CrowdStrike/falconpy/tree/main/samples/falconx_sandbox) posted to the repository.

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[GetArtifacts](#getartifacts)__</td></tr><tr><td>PEP 8</td><td>[get_artifacts](#getartifacts)</td></tr></table> | Download IOC packs, PCAP files, and other analysis artifacts. |
| <table><tr><td colspan='2'>__[GetMemoryDumpExtractedStrings](#getmemorydumpextractedstrings)__</td></tr><tr><td>PEP 8</td><td>[get_dump_extracted_strings](#getmemorydumpextractedstrings)</td></tr></table> | Get extracted strings from a memory dump. |
| <table><tr><td colspan='2'>__[GetMemoryDumpHexDump](#getmemorydumphexdump)__</td></tr><tr><td>PEP 8</td><td>[get_hex_dump](#getmemorydumphexdump)</td></tr></table> | Get the hex view of a memory dump. |
| <table><tr><td colspan='2'>__[GetMemoryDump](#getmemorydump)__</td></tr><tr><td>PEP 8</td><td>[get_memory_dump](#getmemorydump)</td></tr></table> | Get memory dump content, as a binary. |
| <table><tr><td colspan='2'>__[GetSummaryReports](#getsummaryreports)__</td></tr><tr><td>PEP 8</td><td>[get_summary_reports](#getsummaryreports)</td></tr></table> | Get a short summary version of a sandbox report. |
| <table><tr><td colspan='2'>__[GetReports](#getreports)__</td></tr><tr><td>PEP 8</td><td>[get_reports](#getreports)</td></tr></table> | Get a full sandbox report. |
| <table><tr><td colspan='2'>__[DeleteReport](#deletereport)__</td></tr><tr><td>PEP 8</td><td>[delete_report](#deletereport)</td></tr></table> | Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint. |
| <table><tr><td colspan='2'>__[GetSubmissions](#getsubmissions)__</td></tr><tr><td>PEP 8</td><td>[get_submissions](#getsubmissions)</td></tr></table> | Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <table><tr><td colspan='2'>__[Submit](#submit)__</td></tr><tr><td>PEP 8</td><td>[submit](#submit)</td></tr></table> | Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes. |
| <table><tr><td colspan='2'>__[QueryReports](#queryreports)__</td></tr><tr><td>PEP 8</td><td>[query_reports](#queryreports)</td></tr></table> | Find sandbox reports by providing a FQL filter and paging details. Returns a set of report IDs that match your criteria. |
| <table><tr><td colspan='2'>__[QuerySubmissionsMixin0](#querysubmissionsmixin0)__</td></tr><tr><td>PEP 8</td><td>[query_submissions](#querysubmissionsmixin0)</td></tr></table> | Find submission IDs for uploaded files by providing a FQL filter and paging details. Returns a set of submission IDs that match your criteria. |
| <table><tr><td colspan='2'>__[GetSampleV2](#getsamplev2)__</td></tr><tr><td>PEP 8</td><td>[get_sample](#getsamplev2)</td></tr></table> | Retrieves the file associated with the given ID (SHA256) |
| <table><tr><td colspan='2'>__[UploadSampleV2](#uploadsamplev2)__</td></tr><tr><td>PEP 8</td><td>[upload_sample](#uploadsamplev2)</td></tr></table> | Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file. |
| <table><tr><td colspan='2'>__[DeleteSampleV2](#deletesamplev2)__</td></tr><tr><td>PEP 8</td><td>[delete_sample](#deletesamplev2)</td></tr></table> | Removes a sample, including file, meta and submissions from the collection |
| <table><tr><td colspan='2'>__[QuerySampleV1](#querysamplev1)__</td></tr><tr><td>PEP 8</td><td>[query_sample](#querysamplev1)</td></tr></table> | Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200 |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### GetArtifacts
Download IOC packs, PCAP files, and other analysis artifacts.

#### PEP8 method name
*get_artifacts*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/artifacts/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __headers__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="240"> | header | _string_ | Format used to compress your downloaded file. Currently, you must provide the value `gzip`, the only valid format, as the __Accept-Encoding__ header when using the Uber class. This keyword is not necessary when using the Service Class. |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | ID of an artifact, such as an IOC pack, PCAP file, or actor image. Find an artifact ID in a report or summary. |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The name given to your downloaded file. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __stream__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Enable streaming download of the returned file. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_artifacts(id="string", name="string", stream=boolean)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.GetArtifacts(id="string", name="string", stream=boolean)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

HEADERS = {
    "Accept-Encoding": "gzip"
}

response = falcon.command("GetArtifacts",
                          id="string",
                          name="string",
                          stream=boolean,
                          headers=HEADERS
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetMemoryDumpExtractedStrings
Get extracted strings from a memory dump.

#### PEP8 method name
*get_dump_extracted_strings*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/memory-dump/extracted-strings/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __headers__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="240"> | header | _string_ | Format used to compress your downloaded file. Currently, you must provide the value `gzip`, the only valid format, as the __Accept-Encoding__ header when using the Uber class. This keyword is not necessary when using the Service Class. |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Extracted strings ID. |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The name given to your downloaded file. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __stream__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Enable streaming download of the returned file. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_dump_extracted_strings(id="string", name="string", stream=boolean)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.GetMemoryDumpExtractedStrings(id="string", name="string", stream=boolean)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

HEADERS = {
    "Accept-Encoding": "gzip"
}

response = falcon.command("GetMemoryDumpExtractedStrings",
                          id="string",
                          name="string",
                          stream=boolean,
                          headers=HEADERS
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetMemoryDumpHexDump
Get the hex view of a memory dump.

#### PEP8 method name
*get_hex_dump*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/memory-dump/hex-dump/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __headers__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="240"> | header | _string_ | Format used to compress your downloaded file. Currently, you must provide the value `gzip`, the only valid format, as the __Accept-Encoding__ header when using the Uber class. This keyword is not necessary when using the Service Class. |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Hex dump ID. |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The name given to your downloaded file. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __stream__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Enable streaming download of the returned file. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_hex_dump(id="string", name="string", stream=boolean)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.GetMemoryDumpHexDump(id="string", name="string", stream=boolean)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

HEADERS = {
    "Accept-Encoding": "gzip"
}

response = falcon.command("GetMemoryDumpHexDump",
                          id="string",
                          name="string",
                          stream=boolean,
                          headers=HEADERS
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetMemoryDump
Get memory dump content, as a binary.

#### PEP8 method name
*get_memory_dump*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/memory-dump/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __headers__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="240"> | header | _string_ | Format used to compress your downloaded file. Currently, you must provide the value `gzip`, the only valid format, as the __Accept-Encoding__ header when using the Uber class. This keyword is not necessary when using the Service Class. |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Memory dump ID. |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The name given to your downloaded file. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __stream__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Enable streaming download of the returned file. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.get_memory_dump(id="string", name="string", stream=boolean)

print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.GetMemoryDump(id="string", name="string", stream=boolean)

print(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

HEADERS = {
    "Accept-Encoding": "gzip"
}

response = falcon.command("GetMemoryDump",
                          id="string",
                          name="string",
                          stream=boolean,
                          headers=HEADERS
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### GetSummaryReports
Get a short summary version of a sandbox report.

#### PEP8 method name
*get_summary_reports*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/report-summaries/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | ID of a summary report. Find a summary report ID from the response when submitting a malware sample or search with [`query_reports`](#queryreports). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_summary_reports(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetSummaryReports(ids=id_list)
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

response = falcon.command("GetSummaryReports", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### GetReports
Get a full sandbox report.

#### PEP8 method name
*get_reports*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/reports/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | ID of a report. Find a report ID from the response when submitting a malware sample or search with [`query_reports`](#queryreports). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_reports(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetReports(ids=id_list)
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

response = falcon.command("GetReports", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### DeleteReport
Delete report based on the report ID. Operation can be checked for success by polling for the report ID on the report-summaries endpoint.

#### PEP8 method name
*delete_report*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/falconx/entities/reports/v1` |

#### Required Scope 
![falconx-sandbox:write](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | ID of a report. Find a report ID from the response when submitting a malware sample or search with [`query_reports`](#queryreports). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_report(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteReport(ids=id_list)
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

response = falcon.command("DeleteReport", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### GetSubmissions
Check the status of a sandbox analysis. Time required for analysis varies but is usually less than 15 minutes.

#### PEP8 method name
*get_submissions*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/entities/submissions/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ or _list of strings_ | ID of a submitted malware sample. Find a submission ID from the response when submitting a malware sample or search with [`query_submissions`](#querysubmissionsmixin0). |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_submissions(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetSubmissions(ids=id_list)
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

response = falcon.command("GetSubmissions", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### Submit
Submit an uploaded file or a URL for sandbox analysis. Time required for analysis varies but is usually less than 15 minutes.

#### PEP8 method name
*submit*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/falconx/entities/submissions/v1` |

#### Required Scope 
![falconx-sandbox:write](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __action_script__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Runtime script for sandbox analysis.<BR/><BR/>Accepted values:<ul><li>default</li><li>default_randomtheme</li><li>default_maxantievasion</li><li>default_openie</li><li>default_randomfiles</li></ul> |
| __aid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Device AID. |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="200"> | body | _dictionary_ | Full body payload in JSON format. |
| __command_line__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Command line script passed to the submitted file at runtime. Max length: __2048 characters__ |
| __document_password__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Auto-filled for Adobe or Office files that prompt for a password. Max length: __32 characters__ |
| __enable_tor__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _boolean_ | Deprecated, please use network_settings instead. If true, sandbox analysis routes network traffic via TOR. |
| __environment_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Specifies the sandbox environment used for analysis.<BR/><BR/>Accepted values:<ul><li>`410` - macOS Sonoma ARM 64 bit</li><li>`400` - macOS Catalina 10.15</li><li>`300` - Linux Ubuntu 16.04, 64-bit</li><li>`200` - Android (static analysis)</li><li>`160` - Windows 10, 64-bit</li><li>`140` - Windows 11, 64-bit</li><li>`110` - Windows 7, 64-bit</li><li>`100` - Windows 7, 32-bit</li></ul> |
| __network_settings__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Specifies the sandbox network_settings used for analysis.<BR/><BR/>Accepted values:<ul><li>`default` - Fully operating network</li><li>`tor` - Route network traffic via TOR</li><li>`simulated` - Simulate network traffic</li><li>`offline` - No network traffic</li></ul> |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __send_email_notification__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _boolean_ | Boolean indicating if an email notification should be sent. |
| __sha256__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | ID of the sample, which is a SHA256 hash value. Find a sample ID from the response when uploading a malware sample or search with `query_sample`.<BR/><BR/>The `url` keyword must be unset if this keyword is used. |
| __submit_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Name of the malware sample that's used for file type detection and analysis. |
| __system_date__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Set a custom date in the format yyyy-MM-dd for the sandbox environment. |
| __system_time__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Set a custom time in the format HH:mm for the sandbox environment. |
| __url__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | A web page or file URL. It can be HTTP(S) or FTP.<BR/><BR/>The `sha256` keyword must be unset if this keyword is used. |
| __user_tags__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of strings_ | User tags. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

tags = ['TAG1', 'TAG2', 'TAG3']

response = falcon.submit(action_script="string",
                         aid="string",
                         command_line="string",
                         document_password="string",
                         enable_tor=boolean,
                         environment_id=integer,
                         network_settings="string",
                         send_email_notification=boolean,
                         sha256="string",
                         submit_name="string",
                         system_date="string",
                         system_time="string",
                         url="string",
                         user_tags=tags
                         )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

tags = ['TAG1', 'TAG2', 'TAG3']

response = falcon.Submit(action_script="string",
                         aid="string",
                         command_line="string",
                         document_password="string",
                         enable_tor=boolean,
                         environment_id=integer,
                         network_settings="string",
                         send_email_notification=boolean,
                         sha256="string",
                         submit_name="string",
                         system_date="string",
                         system_time="string",
                         url="string",
                         user_tags=tags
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

tags = ['TAG1', 'TAG2', 'TAG3']

BODY = {
    "sandbox": [
        {
            "action_script": "string",
            "command_line": "string",
            "document_password": "string",
            "enable_tor": boolean,
            "environment_id": integer,
            "network_settings": "string",
            "sha256": "string",
            "submit_name": "string",
            "system_date": "string",
            "system_time": "string",
            "url": "string"
        }
    ],
    "send_email_notification": boolean,
    "user_tags": tags
}

response = falcon.command("Submit", aid="string", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### QueryReports
Find sandbox reports by providing a FQL filter and paging details. Returns a set of report IDs that match your criteria.

#### PEP8 method name
*query_reports*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/queries/reports/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __5000__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_reports(filter="string",
                                offset="string",
                                limit=integer,
                                sort="string"
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.QueryReports(filter="string",
                               offset="string",
                               limit=integer,
                               sort="string"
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

response = falcon.command("QueryReports",
                          filter="string",
                          offset="string",
                          limit=integer,
                          sort="string"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### QuerySubmissionsMixin0
Find submission IDs for uploaded files by providing a FQL filter and paging details. Returns a set of submission IDs that match your criteria.

#### PEP8 method name
*query_submissions*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/falconx/queries/submissions/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Optional filter and sort criteria in the form of an [FQL query](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | The maximum records to return. (Max: __5000__). |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort on, followed by a dot (.), followed by the sort direction, either `asc` or `desc`. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.query_submissions(filter="string",
                                    offset="string",
                                    limit=integer,
                                    sort="string"
                                    )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

response = falcon.QuerySubmissionsMixin0(filter="string",
                                   offset="string",
                                   limit=integer,
                                   sort="string"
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

response = falcon.command("QuerySubmissionsMixin0",
                          filter="string",
                          offset="string",
                          limit=integer,
                          sort="string"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### GetSampleV2
Retrieves the file associated with the given ID (SHA256)

#### PEP8 method name
*get_sample*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/samples/entities/samples/v2` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/octet-stream_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The file SHA256. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __password_protected__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Flag whether the sample should be zipped and password protected with password of `infected`. |
| __stream__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _boolean_ | Enable streaming download of the returned file. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

file_sha = "50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c"

save_file = "some_file.ext"

response = falcon.get_sample(password_protected=boolean, ids=file_sha, stream=boolean)
with open(save_file, 'wb') as file_download:
    file_download.write(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

file_sha = "50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c"

save_file = "some_file.ext"

response = falcon.GetSampleV2(password_protected=boolean, ids=file_sha, stream=boolean)
with open(save_file, 'wb') as file_download:
    file_download.write(response)
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

file_sha = "50d858e0985ecc7f60418aaf0cc5ab587f42c2570a884095a9e8ccacd0f6545c"

save_file = "some_file.ext"

response = falcon.command("GetSampleV2", password_protected=boolean, ids=file_sha, stream=boolean)
with open(save_file, 'wb') as file_download:
    file_download.write(response)
```

> Back to [Table of Contents](#table-of-contents)

### UploadSampleV2
Upload a file for sandbox analysis. After uploading, use `/falconx/entities/submissions/v1` to start analyzing the file.

#### PEP8 method name
*upload_sample*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/samples/entities/samples/v2` |

#### Required Scope 
![falconx-sandbox:write](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __comment__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | formData | _string_ | A descriptive comment to identify the file for other users. |
| __data__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="110"> | formData | _file_ | Content of the uploaded sample in binary format. Max file size: 256 MB.  Accepted file formats: <ul><li>Portable executables: `.exe`, `.scr`, `.pif`, `.dll`, `.com`, `.cpl`, etc.</li><li> Office documents: `.doc`, `.docx`, `.ppt`, `.pps`, `.pptx`, `.ppsx`, `.xls`, `.xlsx`, `.rtf`, `.pub` </li><li> PDF </li><li> APK </li><li> Executable JAR </li><li> Windows script component: `.sct` </li><li> Windows shortcut: `.lnk` </li><li> Windows help: `.chm` </li><li> HTML application: `.hta` </li><li> Windows script file: `.wsf` </li><li> Javascript: `.js` </li><li> Visual Basic: `.vbs`,  `.vbe` </li><li> Shockwave Flash: `.swf` </li><li> Perl: `.pl` </li><li> Powershell: `.ps1`, `.psd1`, `.psm1` </li><li> Scalable vector graphics: `.svg` </li><li> Python: `.py` </li><li> Linux ELF executables </li><li> Email files: MIME RFC 822 `.eml`, Outlook `.msg`.</li></ul> |
| __file_data__ <br/>or<br/> __sample__ <br/>or<br/> __upfile__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | formData | _string_ | Content of the uploaded sample in binary format. Max file size: 256 MB.  Accepted file formats: <ul><li>Portable executables: `.exe`, `.scr`, `.pif`, `.dll`, `.com`, `.cpl`, etc.</li><li> Office documents: `.doc`, `.docx`, `.ppt`, `.pps`, `.pptx`, `.ppsx`, `.xls`, `.xlsx`, `.rtf`, `.pub` </li><li> PDF </li><li> APK </li><li> Executable JAR </li><li> Windows script component: `.sct` </li><li> Windows shortcut: `.lnk` </li><li> Windows help: `.chm` </li><li> HTML application: `.hta` </li><li> Windows script file: `.wsf` </li><li> Javascript: `.js` </li><li> Visual Basic: `.vbs`,  `.vbe` </li><li> Shockwave Flash: `.swf` </li><li> Perl: `.pl` </li><li> Powershell: `.ps1`, `.psd1`, `.psm1` </li><li> Scalable vector graphics: `.svg` </li><li> Python: `.py` </li><li> Linux ELF executables </li><li> Email files: MIME RFC 822 `.eml`, Outlook `.msg`.</li></ul> |
| __file_name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | formData | _string_ | Name to use for the file. Uses current file name if not specified. |
| __is_confidential__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | formData | _boolean_ | Defines the visibility of this file in Falcon MalQuery, either via the  API or the Falcon console.<ul><li>`true` - File is only shown to users within your customer account.</li><li>`false` - File can be seen by other CrowdStrike customers.</li></ul>Defaults to `true`. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="150"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

FILENAME = 'test_file.ext'
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.upload_sample(sample=PAYLOAD,
                                file_name="string",
                                comment='string',
                                is_confidential=boolean
                                )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

FILENAME = 'test_file.ext'
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.UploadSampleV2(file_data=PAYLOAD,
                                 file_name="string",
                                 comment='string',
                                 is_confidential=boolean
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

FILENAME = 'test_file.ext'
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.command("UploadSampleV2",
                          data=PAYLOAD,
                          file_name="string",
                          comment="string",
                          is_confidential=boolean,
                          content_type="application/octet-stream"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### DeleteSampleV2
Removes a sample, including file, meta and submissions from the collection

#### PEP8 method name
*delete_sample*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![DELETE](https://img.shields.io/badge/-DELETE-red) | `/samples/entities/samples/v2` |

#### Required Scope 
![falconx-sandbox:write](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20">| <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The file SHA256. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.delete_sample(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.DeleteSampleV2(ids=id_list)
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

response = falcon.command("DeleteSampleV2", ids=id_list)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### QuerySampleV1
Retrieves a list with sha256 of samples that exist and customer has rights to access them, maximum number of accepted items is 200

#### PEP8 method name
*query_sample*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/samples/queries/samples/GET/v1` |

#### Required Scope 
![falconx-sandbox:read](https://img.shields.io/badge/Sandbox_(Falcon_Intelligence)-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber | Type  | Data type | Description |
| :---- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="100"> | body | _dictionary_ | Full body payload in JSON format. |
| __sha256s__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | Pass a list of sha256s to check if the exist. You will be returned the list of existing hashes. |


#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'SHA1,SHA2,SHA3'  # Can also pass a list here: ['SHA1', 'SHA2', 'SHA3']

response = falcon.query_sample(sha256s=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import FalconXSandbox

# Do not hardcode API credentials!
falcon = FalconXSandbox(client_id=CLIENT_ID,
                        client_secret=CLIENT_SECRET
                        )

id_list = 'SHA1,SHA2,SHA3'  # Can also pass a list here: ['SHA1', 'SHA2', 'SHA3']

response = falcon.QuerySampleV1(sha256s=id_list)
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
    "sha256s": [
        "string"
    ]
}

response = falcon.command("QuerySampleV1", body=BODY)
print(response)
```

> Back to [Table of Contents](#table-of-contents)