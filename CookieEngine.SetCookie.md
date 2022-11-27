# [CookieEngine](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine).SetCookie

## Method Signature
```realbasic
 Sub SetCookie(Name As String, Value As String, Domain As String, Optional Expires As Date, Optional Path As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the cookie.|
|Value|String|The value of the cookie.|
|Domain|String|The domain attribute of the cookie.|
|Expires|Date|Optional. If specified, the expiration date of the cookie.|
|Path|String|Optional. If specified, the path attribute of the cookie.|


## Remarks
Sets a cookie for the cookie engine to use. If a cookie with the same name and domain already exists it will be updated.