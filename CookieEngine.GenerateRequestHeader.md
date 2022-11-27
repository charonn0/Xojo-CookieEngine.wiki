# [CookieEngine](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine).GenerateRequestHeader

## Method Signature
```realbasic
 Function GenerateRequestHeader(URL As String) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|String|The URL of the request.|

## Return value
A string containing all non-expired cookies for the domain name specified in the URL.

## Remarks
Generates an HTTP request header field for the specified URL. Use the return value to set the Cookie header in your HTTP request:

```realbasic
 MyURLConnection.RequestHeader("Cookie") = ReturnValue
  '  or
 MyHTTPSocket.SetRequestHeader("Cookie", ReturnValue)
```

## See also
* [ParseResponseHeaders](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine.ParseResponseHeaders)