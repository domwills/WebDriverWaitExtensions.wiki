### Summary:
This method performs the HTTP POST method.

### Method:
```c#
Relper.Post();
```

### Variations:
```c#
Relper.Post(Request request);
Relper.Post<T>(Request request);
```
### Parameters:
`request` - `Request` - the `Request` object that will be used to build the request.  
See the [Request Object](https://github.com/expectedresult/Relper/wiki/Request-Object) page for more information on the `Request` object.

### Returns:
`HttpResponseMessage` using the non-generic method.  
See the [Return Type](https://github.com/expectedresult/Relper/wiki/Return-Type) page for more information on return types.

### Example:
Using non-generic:
```c#
HttpResponseMessage response = await Relper.Post(request);
```
Using generic:
```c#
string response = await Relper.Post<string>(request);
```

