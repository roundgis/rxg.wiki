### Zigbee Module Adm API

##### &nbsp; url: http://localhost:8000/rxg/api/zbmoduleadm for http, "id" is always 1

#### &nbsp; ListModule

format: {"method": "ListModule", "params":[pwd, {"list_no": list type}], "id": 1}

return: array of module

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|system password|
|list_no|string|"active", "backup"|

&nbsp;

module:

|name|type|remark|
|-|-|-|
|id|string|a.k.a mac address|
|serial_port_name|string|serial port name|
|baud_rate|integer|current baud rate|

 
```python
resp = requests.post(url, json={"method": "ListModule", "params": ["test", {"list_no": "active"}], "id": 1})

res = resp.json()

print(res['result'])
```

"active" returns all active modules

"backup" returns all modules with backup data


#### &nbsp; ProbeDevice

open a network and probe unregistered devices. Probing devices need 120 seconds once.

format: {"method": "ProbeDevice", "params": [pwd, {"moduleid": "121"}], "id": 1}

return: array of device

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|system password|
|moduleid|string||

```python
resp = requests.post(url, json={"method": "ProbeDevice", "params": ["test", {"moduleid": "12"}], "id": 1})

res = resp.json()

print(res['result'])
```


#### &nbsp; ResetModule

factory reset module (Warning: All registered devices need to register again)

format: {"method": "ResetModule", "params": [pwd, moduleid], "id": 1}

return: "ok"

|name|type|remark|
|-|-|-|
|pwd|string|password|
|moduleid|string||


```python
resp = requests.post(url, json={"method": "ResetModule", "params": ["test", "01234"], "id": 1})

res = resp.json()

print(res['result'])
```


#### &nbsp; BackupModule

backup module data

format: {"method": "BackupModule", "params": [pwd, moduleid], "id": 1}

return: "ok"

parameters


|name|type|remark|
|-|-|-|
|pwd|string|password|
|moduleid|string|


#### &nbsp; RestoreModule

restore module by using a backup. (Note: moduleid will change if uses a different module backup)

format: {"method": "RestoreModule", "params": [pwd, target_moduleid, src_moduleid], "id": 1}

return: "ok" or "failed"

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|
|target_moduleid|string|module you want to restore|
|src_moduleid|string|module where backup is from|


#### &nbsp; RebootModule

format: {"method": "RebootModule", "params": [pwd, moduleid], "id": 1}

return: "ok"

parameters:

|name|type|remark|
|-|-|-|
|pwd|string|
|moduleid|string|
