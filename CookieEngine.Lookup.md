# [CookieEngine](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine).Lookup

## Method Signature
```realbasic
 Function Lookup(CookieName As String, CookieDomain As String, StartWith As Integer = 0) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|CookieName|String|The name of the cookie(s) to locate in the list.|
|DomainName|String|The domain attribute of the cookie(s) to locate in the list.|
|StartWith|Integer|Optional. If specified, the index to start searching at.|

## Return value
The index of the next cookie in the list that matches the parameters, or `-1` if no more cookies match.

## Remarks
Locates the index of the cookie matching the `CookieName` and `CookieDomain` parameters. To continue searching from a previous index specify the `StartWith` parameter. If `CookieDomain` is the empty string (`""`) then all domains match. If `CookieName` is the empty string then all cookies for `CookieDomain` match.

## Example
This example collects the names and values of all cookies for `www.example.com` into a `Dictionary`:

```realbasic
  Dim engine As New CookieEngine ' assume cookies are already loaded
  Dim index As Integer = engine.Lookup("", "www.example.com") ' find the first matching cookie
  Dim cookies As New Dictionary
  Do Until index = -1
    Dim name As String = engine.Name(index)
    Dim value As String = engine.Value(index)
    cookies.Value(name) = value
    index = engine.Lookup("", "www.example.com", index + 1) ' find the next matching cookie
  Loop
```
