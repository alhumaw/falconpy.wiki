![CrowdStrike Falcon](https://raw.githubusercontent.com/CrowdStrike/falconpy/main/docs/asset/cs-logo.png)
[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using the Message Center service collection
![Uber class support](https://img.shields.io/badge/Uber%20class%20support-%E2%9C%93%20Yes-green.svg)
![Service class support](https://img.shields.io/badge/Service%20class%20support-%E2%9C%93%20Yes-green.svg)
![Documentation Version](https://img.shields.io/endpoint?url=https%3A%2F%2Ffalconpy.io%2F_version.json)
![Page Updated](https://img.shields.io/badge/Page_Updated-1.6.1-19F?logo=gitbook&logoColor=white)

## Table of Contents
| Operation ID | Description |
| :--- | :--- |
| <table><tr><td colspan='2'>__[AggregateCases](#aggregatecases)__</td></tr><tr><td>PEP 8</td><td>[aggregate_cases](#aggregatecases)</td></tr></table> | Retrieve aggregate case values based on the matched filter |
| <table><tr><td colspan='2'>__[GetCaseActivityByIds](#getcaseactivitybyids)__</td></tr><tr><td>PEP 8</td><td>[get_case_activity](#getcaseactivitybyids)</td></tr></table> | Retrieve activities for given id's |
| <table><tr><td colspan='2'>__[CaseAddActivity](#caseaddactivity)__</td></tr><tr><td>PEP 8</td><td>[add_case_activity](#caseaddactivity)</td></tr></table> | Add an activity to case. Only activities of type comment are allowed via API |
| <table><tr><td colspan='2'>__[CaseDownloadAttachment](#casedownloadattachment)__</td></tr><tr><td>PEP 8</td><td>[download_case_attachment](#casedownloadattachment)</td></tr></table> | retrieves an attachment for the case, given the attachment id |
| <table><tr><td colspan='2'>__[CaseAddAttachment](#caseaddattachment)__</td></tr><tr><td>PEP 8</td><td>[add_case_attachment](#caseaddattachment)</td></tr></table> | Upload an attachment for the case. |
| <table><tr><td colspan='2'>__[CreateCase](#createcase)__</td></tr><tr><td>PEP 8</td><td>[create_case](#createcase)</td></tr></table> | create a new case |
| <table><tr><td colspan='2'>__[CreateCaseV2](#createcasev2)__</td></tr><tr><td>PEP 8</td><td>[create_case_v2](#createcasev2)</td></tr></table> | create a new case |
| <table><tr><td colspan='2'>__[UpdateCase](#updatecase)__</td></tr><tr><td>PEP 8</td><td>[update_case](#updatecase)</td></tr></table> | update an existing case |
| <table><tr><td colspan='2'>__[GetCaseEntitiesByIDs](#getcaseentitiesbyids)__</td></tr><tr><td>PEP 8</td><td>[get_cases](#getcaseentitiesbyids)</td></tr></table> | Retrieve message center cases |
| <table><tr><td colspan='2'>__[QueryActivityByCaseID](#queryactivitybycaseid)__</td></tr><tr><td>PEP 8</td><td>[query_activities](#queryactivitybycaseid)</td></tr></table> | Retrieve activities id's for a case |
| <table><tr><td colspan='2'>__[QueryCasesIdsByFilter](#querycasesidsbyfilter)__</td></tr><tr><td>PEP 8</td><td>[query_cases](#querycasesidsbyfilter)</td></tr></table> | Retrieve case id's that match the provided filter criteria |

#### Passing credentials
> **WARNING**
>
> `client_id` and `client_secret` are keyword arguments that contain your CrowdStrike API credentials. Please note that all examples below do not hard code these values. (These values are ingested as strings.)
>
> CrowdStrike does **_not_** recommend hard coding API credentials or customer identifiers within source code.


### AggregateCases
Retrieve aggregate case values based on the matched filter

#### PEP8 method name
*aggregate_cases*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/aggregates/cases/GET/v1` |

#### Required Scope 
![message-center:read](https://img.shields.io/badge/Message_Center-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="40"> | body | _list of dictionaries_ | Full body payload in JSON format. |
| __date_ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | Applies to date_range aggregations. <BR/><BR/>Example:<BR/>[<BR/>&nbsp;&nbsp;{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"from": "2016-05-28T09:00:31Z",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"to": "2016-05-30T09:00:31Z"<BR/>&nbsp;&nbsp;},<BR/>&nbsp;&nbsp;{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"from": "2016-06-01T09:00:31Z",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"to": "2016-06-10T09:00:31Z"<BR/>&nbsp;&nbsp;}<BR/>]|
| __field__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | The field on which to compute the aggregation. |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) formatted string to use to filter the results. |
| __interval__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Time interval for date histogram aggregations. Valid values include:<ul><li>`year`</li><li>`month`</li><li>`week`</li><li>`day`</li><li>`hour`</li><li>`minute`</li></ul> |
| __min_doc_count__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | Only return buckets if values are greater than or equal to the value here. |
| __missing__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Missing is the value to be used when the aggregation field is missing from the object. In other words, the missing parameter defines how documents that are missing a value should be treated. By default they will be ignored, but it is also possible to treat them as if they had a value. |
| __name__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Name of the aggregate query, as chosen by the user. Used to identify the results returned to you. |
| __q__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Full text search across all metadata fields. |
| __ranges__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | Applies to range aggregations. Ranges values will depend on field.<BR/><BR/>For example, if `max_severity` is used, ranges might look like: <BR/>[<BR/>&nbsp;&nbsp;{<br/>&nbsp;&nbsp;&nbsp;&nbsp;"From": 0,<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"To": 70<BR/>&nbsp;&nbsp;},<BR/>&nbsp;&nbsp;{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"From": 70,<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"To": 100<BR/>&nbsp;&nbsp;}<BR/>] |
| __size__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _integer_ | The max number of term buckets to be returned. |
| __sub_aggregates__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | A nested aggregation, such as: <BR/>[<BR/>&nbsp;&nbsp;{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"name": "max_first_behavior",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"type": "max",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"field": "first_behavior"<br/>&nbsp;&nbsp;}<BR/>]<BR/><BR/>There is a maximum of 3 nested aggregations per request. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | [FQL syntax](Falcon-Query-Language) string to sort bucket results.<ul><li>`_count` - sort by document count</li><li>`_term` - sort by the string value alphabetically</li></ul>Supports `asc` and `desc` using `\|` format. <BR/><BR/>Example: `_count\|desc` |
| __time_zone__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Time zone for bucket results. |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![No Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Type of aggregation. Valid values include:<ul><li>`date_histogram` - Aggregates counts on a specified time interval. Requires use of “interval” field.</li><li>`date_range` - Aggregates counts on custom defined date range buckets. Can include multiple ranges. (Similar to time series, but the bucket sizes are variable). Date formats to follow ISO 8601.</li><li>`terms` - Buckets detections by the value of a specified field. For example, if field used is scenario, then detections will be bucketed by the various detection scenario names.</li><li>`range` - Buckets detections by specified (numeric) ranges of a specified field. For example, if doing a range aggregation on the max_severity field, the detects will be counted by the specified ranges of severity.</li><li>`cardinality` - Returns the count of distinct values in a specified field.</li><li>`max` - Returns the maximum value of a specified field.</li><li>`min` - Returns the minimum value of a specified field.</li><li>`avg` - Returns the average value of the specified field.</li><li>`sum` - Returns the total sum of all values for the specified field.</li><li>`percentiles` - Returns the following percentiles for the specified field: `1`, `5`, `25`, `50`, `75`, `95`, `99`.</li></ul> |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.aggregate_cases(date_ranges=date_ranges,
                                  field="string",
                                  filter="string",
                                  interval="string",
                                  min_doc_count=integer,
                                  missing="string",
                                  name="string",
                                  q="string",
                                  ranges=ranges,
                                  size=integer,
                                  sort="string",
                                  time_zone="string",
                                  type="string"
                                  )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

response = falcon.AggregateCases(date_ranges=date_ranges,
                                 field="string",
                                 filter="string",
                                 interval="string",
                                 min_doc_count=integer,
                                 missing="string",
                                 name="string",
                                 q="string",
                                 ranges=ranges,
                                 size=integer,
                                 sort="string",
                                 time_zone="string",
                                 type="string"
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

date_ranges = [
    {
        "from": "2021-05-15T14:55:21.892315096Z",
        "to": "2021-05-17T13:42:16.493180643Z"
    }
]

ranges = [
    {
        "From": 1,
        "To": 100
    }
]

BODY = [{
    "date_ranges": date_ranges,
    "field": "string",
    "filter": "string",
    "interval": "string",
    "min_doc_count": 0,
    "missing": "string",
    "name": "string",
    "q": "string",
    "ranges": ranges,
    "size": 0,
    "sort": "string",
    "sub_aggregates": [
        null
    ],
    "time_zone": "string",
    "type": "string"
}]

response = falcon.command("AggregateCases", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### GetCaseActivityByIds
Retrieve activities for given id's

#### PEP8 method name
*get_case_activity*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/entities/case-activities/GET/v1` |

#### Required Scope 
![message-center:read](https://img.shields.io/badge/Message_Center-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | body | _dictionary_ | Full body payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | One or more Case IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_case_activity(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCaseActivityByIds(ids=id_list)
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

BODY = {
    "ids": id_list
}

response = falcon.command("GetCaseActivityByIds", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### CaseAddActivity
Add an activity to case. Only activities of type comment are allowed via API

#### PEP8 method name
*add_case_activity*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/entities/case-activity/v1` |

#### Required Scope 
![message-center:write](https://img.shields.io/badge/Message_Center-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="80"> | body | _dictionary_ | Full body payload in JSON format. |
| __case_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case ID to attach the activity to. |
| __content__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case activity content. Used for the `body` key within the BODY payload. |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case activity type. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | UUID of the user attached to the case activity. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.add_case_activity(case_id="string"
                                    content="string",
                                    type="string",
                                    user_uuid="string"
                                    )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.CaseAddActivity(case_id="string"
                                  content="string",
                                  type="string",
                                  user_uuid="string"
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

# Raw BODY payload uses the key `body` not `content`
BODY = {
    "body": "string",
    "case_id": "string",
    "type": "string",
    "user_uuid": "string"
}

response = falcon.command("CaseAddActivity", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### CaseDownloadAttachment
retrieves an attachment for the case, given the attachment id

#### PEP8 method name
*download_case_attachment*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/message-center/entities/case-attachment/v1` |

#### Required Scope 
![message-center:read](https://img.shields.io/badge/Message_Center-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Attachment ID to retrieve. |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

with open("savefile.exe", "w") as save_file:
    save_file.write(falcon.download_case_attachment(id="string"))
```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

with open("savefile.exe", "w") as save_file:
    save_file.write(falcon.CaseDownloadAttachment(id="string"))
```

##### Uber class example

```python
from falconpy import APIHarnessV2

# Do not hardcode API credentials!
falcon = APIHarnessV2(client_id=CLIENT_ID,
                      client_secret=CLIENT_SECRET
                      )

with open("savefile.exe", "w") as save_file:
    save_file.write(falcon.command("CaseDownloadAttachment", id="string"))
```

> Back to [Table of Contents](#table-of-contents)

### CaseAddAttachment
Upload an attachment for the case.

#### PEP8 method name
*add_case_attachment*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/entities/case-attachment/v1` |

#### Required Scope 
![message-center:write](https://img.shields.io/badge/Message_Center-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _multipart/form-data_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __case_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | formData | _string_ | Case ID to update. |
| __data__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="210"> | formData | _file_ | Content of the attachment in binary format. Max file size is 15 MB. Filename must start with `a-zA-Z0-9_-` and has a maximum of 255 characters. Allowed characters in file name are `a-zA-Z0-9-_.`.<BR/><BR/>Accepted file formats: <ul><li>Images: `.bmp`, `.jpg`, `.jpeg`, `.gif`, `.png`</li><li> Adobe PDF: `.pdf`</li><li> Office documents: `.doc`, `.docx`, `.ppt`, `.pptx`, `.xls`, `.xlsx`</li><li> Text files: `.csv`, `.txt`</li></ul> |
| __file_data__ <br/>or<br/> __sample__ <br/>or<br/> __upfile__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | formData | _file_ | Content of the attachment in binary format. Max file size is 15 MB. `sample` and `upfile` are also accepted as this parameter. Filename must start with `a-zA-Z0-9_-` and has a maximum of 255 characters. Allowed characters in file name are `a-zA-Z0-9-_.`.<BR/><BR/>Accepted file formats: <ul><li>Images: `.bmp`, `.jpg`, `.jpeg`, `.gif`, `.png`</li><li> Adobe PDF: `.pdf`</li><li> Office documents: `.doc`, `.docx`, `.ppt`, `.pptx`, `.xls`, `.xlsx`</li><li> Text files: `.csv`, `.txt`</li></ul> |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _dictionary_ | Full query string parameters payload in JSON format. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | formData | _string_ | UUID of the user providing the attachment. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

FILENAME = "testfile.png"
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.add_case_attachment(case_id="string",
                                      file_data=PAYLOAD,
                                      user_uuid="string"
                                      )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

FILENAME = "testfile.png"
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.CaseAddAttachment(case_id="string",
                                    file_data=PAYLOAD,
                                    user_uuid="string"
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

FILENAME = "testfile.png"
PAYLOAD = open(FILENAME, 'rb').read()

response = falcon.command("CaseAddAttachment",
                          data=PAYLOAD,
                          case_id="string",
                          user_uuid="string",
                          content_type="multipart/form-data"
                          )
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### CreateCase
create a new case

#### PEP8 method name
*create_case*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/entities/case/v1` |

#### Required Scope 
![message-center:write](https://img.shields.io/badge/Message_Center-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="80"> | body | _dictionary_ | Full body payload in JSON format. |
| __content__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case content. Used for the `body` key within the BODY payload. |
| __detections__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | List of detections to attach to the case.<BR/><BR/>Dictionary format:<BR/><BR/>{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"id": "string",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"url": "string"<BR/>} |
| __incidents__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | List of incidents to attach to the case.<BR/><BR/>Dictionary format:<BR/><BR/>{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"id": "string",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"url": "string"<BR/>} |
| __title__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case title. |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case type. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | UUID of the user attached to the case. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

detect_list = [
    {
        "id": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

response = falcon.create_case(content="string",
                              detections=detect_list,
                              incidents=incident_list,
                              title="string",
                              type="string",
                              user_uuid="string"
                              )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

detect_list = [
    {
        "id": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

response = falcon.CreateCase(content="string",
                             detections=detect_list,
                             incidents=incident_list,
                             title="string",
                             type="string",
                             user_uuid="string"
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

detect_list = [
    {
        "id": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

# Raw BODY payload uses the key `body` not `content`
BODY = {
    "body": "string",
    "detections": detect_list,
    "incidents": incident_list,
    "title": "string",
    "type": "string",
    "user_uuid": "string"
}

response = falcon.command("CreateCase", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### CreateCaseV2
create a new case

#### PEP8 method name
*create_case_v2*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/entities/case/v2` |

#### Required Scope 
![message-center:write](https://img.shields.io/badge/Message_Center-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="80"> | body | _dictionary_ | Full body payload in JSON format. |
| __content__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case content. Used for the `body` key within the BODY payload. |
| __detections__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | List of detections to attach to the case.<BR/><BR/>Dictionary format:<BR/><BR/>{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"id": "string",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"url": "string"<BR/>} |
| __incidents__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | List of incidents to attach to the case.<BR/><BR/>Dictionary format:<BR/><BR/>{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"id": "string",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"url": "string"<BR/>} |
| __title__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case title. |
| __type__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case type. |
| __user_uuid__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | UUID of the user attached to the case. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

detect_list = [
    {
        "id": "string",
        "product": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

response = falcon.create_case_v2(content="string",
                                 detections=detect_list,
                                 incidents=incident_list,
                                 title="string",
                                 type="string",
                                 user_uuid="string"
                                 )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

detect_list = [
    {
        "id": "string",
        "product": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

response = falcon.CreateCaseV2(content="string",
                               detections=detect_list,
                               incidents=incident_list,
                               title="string",
                               type="string",
                               user_uuid="string"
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

detect_list = [
    {
        "id": "string",
        "product": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

# Raw BODY payload uses the key `body` not `content`
BODY = {
    "body": "string",
    "detections": detect_list,
    "incidents": incident_list,
    "title": "string",
    "type": "string",
    "user_uuid": "string"
}

response = falcon.command("CreateCaseV2", body=BODY)

print(response)
```

> Back to [Table of Contents](#table-of-contents)

### UpdateCase
update an existing case

#### PEP8 method name
*update_case*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![PATCH](https://img.shields.io/badge/-PATCH-af0) | `/message-center/entities/case/v1` |

#### Required Scope 
![message-center:write](https://img.shields.io/badge/Message_Center-WRITE-maroon?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="80"> | body | _dictionary_ | Full body payload in JSON format. |
| __content__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case content. Used for the `body` key within the BODY payload. |
| __detections__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | List of detections to attach to the case.<BR/><BR/>Dictionary format:<BR/><BR/>{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"id": "string",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"url": "string"<BR/>} |
| __incidents__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _list of dictionaries_ | List of incidents to attach to the case.<BR/><BR/>Dictionary format:<BR/><BR/>{<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"id": "string",<BR/>&nbsp;&nbsp;&nbsp;&nbsp;"url": "string"<BR/>} |
| __id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ | Case ID to be updated. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

detect_list = [
    {
        "id": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

response = falcon.update_case(content="string",
                              detections=detect_list,
                              id="string",
                              incidents=incident_list
                              )
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

detect_list = [
    {
        "id": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

response = falcon.UpdateCase(content="string",
                             detections=detect_list,
                             id="string",
                             incidents=incident_list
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

detect_list = [
    {
        "id": "string",
        "url": "string"
    }
]

incident_list = [
    {
        "id": "string",
        "url": "string"
    }
]

# Raw BODY payload uses the key `body` not `content`
BODY = {
    "body": "string",
    "detections": detect_list,
    "incidents": incident_list,
    "id": "string"
}

response = falcon.command("UpdateCase", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### GetCaseEntitiesByIDs
Retrieve message center cases

#### PEP8 method name
*get_cases*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![POST](https://img.shields.io/badge/-POST-blue) | `/message-center/entities/cases/GET/v1` |

#### Required Scope 
![message-center:read](https://img.shields.io/badge/Message_Center-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __body__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Required-red)<BR/><img width="50"> | body | _dictionary_ | Full body payload in JSON format. |
| __ids__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-No-inactive)<BR/><img width="20"> | body | _string_ or _list of strings_ | One or more Case IDs. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.get_cases(ids=id_list)
print(response)

```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

id_list = 'ID1,ID2,ID3'  # Can also pass a list here: ['ID1', 'ID2', 'ID3']

response = falcon.GetCaseEntitiesByIDs(ids=id_list)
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

BODY = {
    "ids": id_list
}

response = falcon.command("GetCaseEntitiesByIDs", body=BODY)
print(response)

```

> Back to [Table of Contents](#table-of-contents)

### QueryActivityByCaseID
Retrieve activities id's for a case

#### PEP8 method name
*query_activities*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/message-center/queries/case-activities/v1` |

#### Required Scope 
![message-center:read](https://img.shields.io/badge/Message_Center-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __case_id__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Case ID to search for activities. |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The filter expression that should be used to limit the results. [FQL Syntax](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of records to return. (Max: 500) |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Starting index of overall result set from which to return ids. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort by.<BR/><BR/>(Ex: case.created_time.desc)<BR/><BR/>Available sort fields<ul><li>case.created_time</li><li>case.id</li><li>case.last_modified_time</li><li>case.status</li><li>case.type</li></ul> |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="60"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.query_activities(case_id="string",
                                   limit=integer,
                                   sort="string",
                                   filter="string",
                                   offset="string"
                                   )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.QueryActivityByCaseID(case_id="string",
                                        limit=integer,
                                        sort="string",
                                        filter="string",
                                        offset="string"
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

response = falcon.command("QueryActivityByCaseID",
                          case_id="string",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)

### QueryCasesIdsByFilter
Retrieve case id's that match the provided filter criteria

#### PEP8 method name
*query_cases*

#### Endpoint
| Method | Route |
| :-: | :-- |
| ![GET](https://img.shields.io/badge/-GET-green) | `/message-center/queries/cases/v1` |

#### Required Scope 
![message-center:read](https://img.shields.io/badge/Message_Center-READ-red?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABIAAAAOCAYAAAAi2ky3AAABhWlDQ1BJQ0MgcHJvZmlsZQAAKJF9kT1Iw1AUhU9TpaIVBzuIOGSoDmJBVEQ3rUIRKoRaoVUHk5f+CE0akhQXR8G14ODPYtXBxVlXB1dBEPwBcXNzUnSREu9LCi1ifPB4H+e9c7jvXkColZhmtY0Cmm6bqURczGRXxNAruhAEMI1hmVnGrCQl4bu+7hHg512MZ/m/+3N1qzmLAQGReIYZpk28Tjy5aRuc94kjrCirxOfEIyYVSPzIdcXjN84FlwWeGTHTqTniCLFYaGGlhVnR1IgniKOqplO+kPFY5bzFWStVWKNO/sNwTl9e4jrtASSwgEVIEKGggg2UYCNGp06KhRTdx338/a5fIpdCrg0wcsyjDA2y6wefwe/eWvnxMS8pHAfaXxznYxAI7QL1quN8HztO/QQIPgNXetNfrgFTn6RXm1r0COjZBi6um5qyB1zuAH1PhmzKrsTnL+TzwPsZjSkL9N4Cnate3xr3OH0A0tSr5A1wcAgMFSh7zeffHa19+/dNo38/hq9yr+iELI0AAAAGYktHRAAAAAAAAPlDu38AAAAJcEhZcwAACxMAAAsTAQCanBgAAAAHdElNRQflDAsTByz7Va2cAAAAGXRFWHRDb21tZW50AENyZWF0ZWQgd2l0aCBHSU1QV4EOFwAAAYBJREFUKM+lkjFIlVEYht/zn3sFkYYUyUnIRcemhCtCU6JQOLiIU+QeJEQg6BBIm0s4RBCBLjq5OEvgJC1uOniJhivesLx17/97/vO9b4NK4g25157hfHCGB773/cA0HZIEAKiMj+LWiOxljG/i96pnCFP58XHnrWX2+9cj0dYl9Yu2FE9/9rXrcAAgs2eSyiBfOe/XRD503h/CuffOubQVUXL+Jh9BllzBbyJJBgDclVkO4Kukd8zzkXJbeUljIldFTstsmSHM6S81ma2KfPKlFdkGAMY4wzx/bbXapMy21My+YizdKNq5mDzLkrxafSxySFKjSWX2oTmjKzz4vN0r2lOFcL/Q3V0/mX95ILMXTTGYVfaut/aP2+oCMAvnZgCcsF5fcR0dg65YHAdwB+QApADvu0AuOe/ftlJAD7Nsgmm6yBjDtfWORJZlNtFyo/lR5Z7MyheKA5ktSur7sTAHazSG27pehjAiaVfkN8b4XFIJ/wOzbOx07VNRUuHy7w98CzCcGPyWywAAAABJRU5ErkJggg==)

#### Content-Type
- Consumes: _application/json_
- Produces: _application/json_

#### Keyword Arguments
| Name | Service | Uber  | Type  | Datatype | Description |
| :--- | :---: | :---: | :---- | :-------- | :---------- |
| __filter__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The filter expression that should be used to limit the results. [FQL Syntax](Falcon-Query-Language). |
| __limit__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _integer_ | Maximum number of records to return. (Max: 500) |
| __offset__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | Starting index of overall result set from which to return ids. |
| __sort__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | query | _string_ | The property to sort by.<BR/><BR/>(Ex: case.created_time.desc)<BR/><BR/>Available sort fields<ul><li>case.created_time</li><li>case.id</li><li>case.last_modified_time</li><li>case.status</li><li>case.type</li></ul> |
| __parameters__ | <img width="20"><BR/>![Service Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="20"> | <img width="20"><BR/>![Uber Class Support](https://img.shields.io/badge/-Yes-green)<BR/><img width="60"> | query | _dictionary_ | Full query string parameters payload in JSON format. |

#### Usage

##### Service class example (PEP8 syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.query_cases(limit=integer,
                              sort="string",
                              filter="string",
                              offset="string"
                              )
print(response)
```

##### Service class example (Operation ID syntax)

```python
from falconpy import MessageCenter

# Do not hardcode API credentials!
falcon = MessageCenter(client_id=CLIENT_ID,
                       client_secret=CLIENT_SECRET
                       )

response = falcon.QueryCasesIdsByFilter(limit=integer,
                                        sort="string",
                                        filter="string",
                                        offset="string"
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

response = falcon.command("QueryCasesIdsByFilter",
                          limit=integer,
                          sort="string",
                          filter="string",
                          offset="string"
                          )
print(response)
```

> Back to [Table of Contents](#table-of-contents)