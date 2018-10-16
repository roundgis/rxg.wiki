&nbsp; use any http client to send json encoded body to server and wait for response. Only POST method
is supported.

Examples: 

Python Version:

```python
import requests
resp = requests.post("service_host", json={"method": "ListDevice", "params": [{"list_no": "all"}], "id": 1})
res = resp.json()
print(res['result'])
```

JQuery Version:

```javascript
$.ajax({
        type: "POST",
        url: "service_host",
        data: JSON.stringify({"method": "ListDevice", "params": [{"list_no": "all"}], "id": 1}),
        success: function(resp) {
                        console.log(resp['result']);
                 },
        dataType: "json"
       });
```

PHP version [with Guzzle](http://docs.guzzlephp.org/en/stable/):

```PHP
$r = $client->request('POST', 'service_host', ['json' => ['method' => 'ListDevice', 'params':[['list_no'=>'all']], 'id'=>1 ]]);
```
client ought to check result['error']. If nothing happens, result['error'] will always be null otherwise 
there will be a json object which indicates what happened.



