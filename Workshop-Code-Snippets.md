## Code to call a target URL  

```
const postRequest = {
  url: 'https://postman-echo.com/post',
  method: 'POST',
  header: {
    'Content-Type': 'application/json',
    'X-Foo': 'bar'
  },
  body: {
    mode: 'raw',
    raw: JSON.stringify({ key: 'this is json' })
  }
};
pm.sendRequest(postRequest, (error, response) => {
  console.log(error ? error : response.json());
});
```

## Call other request
```
postman.setNextRequest("request_name");
```

## Create JS function
```
var getToken = () => {
    const postRequest = {
        url: 'https://api.escuelajs.co/api/v1/auth/login',
        method: 'POST',
        header: {
            'Content-Type': 'application/json'
        },
        body: {
            mode: 'raw',
            raw: JSON.stringify({
                "email": "john@mail.com",
                "password": "changeme"
            })
        }
    }
    pm.sendRequest(postRequest, (error, response) => {
        var response = response.json();
        pm.collectionVariables.set("accessTokenV3", response.access_token);
        pm.collectionVariables.set("refreshTokenV3", response.refresh_token);
    });
}

pm.globals.set("getToken", getToken.toString());
```

Eval function
```
eval(pm.globals.get("getToken"))();
```