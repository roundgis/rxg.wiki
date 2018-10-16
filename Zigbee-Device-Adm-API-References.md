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


#### &nbsp; ReadDevice

reading latest device status

format: {"method": "ReadDevice", "params": [{"deviceids":[]}, "id": 1]

return: array of device

parameters:

|name|type|remark|
|-|-|-|
|deviceids|array of string|

device status:

|name|type|remark|
|-|-|-|
|id|string|
|nid|integer|network id|
|name|string|
|moduleid|string|
|device_no|string|device type|
|vals|array of number/string|depends upon device type|

only device with valid network id (a.k.a nid > 0) will be returned

```python
resp = requests.post(url, json={"method": "ReadDevice", "params": [{"deviceids": ["0121221","1212111"]}], "id": 1})

res = resp.json()

print(res['result'])
```
