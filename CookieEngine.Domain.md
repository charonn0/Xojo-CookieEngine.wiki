# [CookieEngine](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine).Domain

## Method Signature
```realbasic
 Function Domain(Index As Integer) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the cookie whose domain attribute is to be read.|

## Return value
The "domain" attribute of the specified cookie. If the cookie didn't specify a domain attribute then the domain of the original request is used.

## Remarks
Reads the "domain" attribute of the specified cookie.

## See also
* [Expires](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine.Expires)
* [Name](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine.Name)
* [Path](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine.Path)
* [Value](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine.Value)