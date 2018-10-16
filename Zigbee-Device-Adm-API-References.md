### Zigbee Device Adm API

##### &nbsp; url: http://localhost:8000/rxg/api/zbdeviceadm for http, "id" is always 1

#### &nbsp; AddDevice

format: {"method": "AddDevice", "params":[pwd, {"device": device info}], "id": 1}

return: device

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|system password|
|device|json object|device info|

&nbsp;

device info:

|name|type|remark|
|-|-|-|
|id|string|a.k.a mac address|
|nid|integer|network id|
|moduleid|string|module mac address|
|name|string|
|device_no|string|device type|
|remark|string|

 
```python
resp = requests.post(url, json={"method": "AddDevice", "params": ["test", {"device": {"id": "12",...}}], "id": 1})

res = resp.json()

print(res['result'])
```

Note: Users should not use this function directly.


#### &nbsp; SetDevice

format: {"method": "SetDevice", "params": [pwd, {"device": device info}], "id": 1]

return: device info

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|system password|
|device|json object|device info|

&nbsp;

device info:

|name|type|remark|
|-|-|-|
|id|string|a.k.a mac address|
|nid|integer|network id|
|moduleid|string|module mac address|
|name|string|
|device_no|string|device type|
|remark|string|

 
```python
resp = requests.post(url, json={"method": "SetDevice", "params": ["test", {"device": {"id": "12",...}}], "id": 1})

res = resp.json()

print(res['result'])
```


#### &nbsp; GetDevice

format: {"method": "GetDevice", "params": [pwd, deviceid], "id": 1}

return: device info

|name|type|remark|
|-|-|-|
|pwd|string|password|
|deviceid|string|device mac address|


```python
resp = requests.post(url, json={"method": "GetDevice", "params": ["test", "01234"], "id": 1})

res = resp.json()

print(res['result'])
```


#### &nbsp; GetDeviceNId

format: {"method": "GetDeviceNId", "params": [pwd, deviceid, moduleid], "id": 1}

return: network id


parameters


|name|type|remark|
|-|-|-|
|pwd|string|password
|deviceid|string|
|moduleid|string|

result:

|name|type|remark|
|-|-|-|
|nid|integer|


#### &nbsp; RemoveDevice

format: {"method": "RemoveDevice", "params": [pwd, deviceids], "id": 1}

return: "ok"

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|
|deviceids|array of string|


#### &nbsp; ResetDevice

factory reset devices

format: {"method": "ResetDevice", "params": [pwd, deviceids], "id": 1}

return: "ok"

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|
|deviceids|array of string|

#### &nbsp; SearchDevice

format: {"method": "SearchDevice", "params":[pwd, para], "id": 1}

return: array of device

para:

|name|type|remark|
|-|-|-|
|name|string|"name" or "id"
|val|string|


#### &nbsp; GetDeviceOpLog

format: {"method": "GetDeviceOpLog", "params":[pwd, para], "id": 1}

return: array of log item

para:

|name|type|remark|
|-|-|-|
|deviceid|string|
|start_ts|integer|start timestamp|
|stop_ts|integer|stop timestamp|

log item:

|name|type|remark|
|-|-|-|
|deviceid|string|
|cts|integer|created timestamp
|req|string|request|
|res|string|response|


#### &nbsp; GetDeviceOpErrorCount

format: {"method": "GetDeviceOpErrorCount", "params":[pwd, para], "id": 1}

return: array of record

para:

|name|type|remark|
|-|-|-|
|start_ts|integer|start timestamp|
|stop_ts|integer|stop timestamp|

record:

|name|type|remark|
|-|-|-|
|deviceid|string|
|device_no|string|device type|
|device_name|string|
|error_count|integer|




#### &nbsp; RebootDevice

format: {"method": "SearchDevice", "params":[pwd, para], "id": 1}

return: array of device

para:

|name|type|remark|
|-|-|-|
|name|string|"name" or "id"
|val|string|






