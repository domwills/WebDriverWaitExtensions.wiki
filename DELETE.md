### Summary:
This method performs the HTTP DELETE method.

### Method:
```c#
Relper.Delete();
```

### Variations:
```c#
Relper.Delete(string url);
Relper.Delete(Request request);
Relper.Delete<T>(string url);
Relper.Delete<T>(Request request);
```
### Parameters:
`url` - `string` - the URL the request will be sent to.  
`request` - `Request` - the `Request` object that will be used to build the request.  
See the [Request Object](https://github.com/expectedresult/Relper/wiki/Request-Object) page for more information on the `Request` object.

### Returns:
`HttpResponseMessage` using the non-generic method.  
See the [Return Type](https://github.com/expectedresult/Relper/wiki/Return-Type) page for more information on return types.

### Example:
Using non-generic:
```c#
HttpResponseMessage response = await Relper.Delete("https://reqbin.com/echo/delete/json");
```
Using generic:
```c#
string response = await Relper.Delete<string>(request);
```

