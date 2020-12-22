### Summary:
This method performs the HTTP PATCH method.

### Method:
```c#
Relper.Patch();
```

### Variations:
```c#
Relper.Patch(Request request);
Relper.Patch<T>(Request request);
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
HttpResponseMessage response = await Relper.Patch(request);
```
Using generic:
```c#
string response = await Relper.Patch<string>(request);
```

