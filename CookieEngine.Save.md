# [CookieEngine](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine).Save

## Method Signature
```realbasic
 Sub Save(CookieJar As FolderItem, IncludeSessionCookies As Boolean = False)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|CookieJar|FolderItem|A Netscape cookie file to save cookies to.|
|IncludeSessionCookies|Boolean|Optional. If `True` then session cookies are included in the file.|

## Remarks
Saves cookies to a file. The file must not already exist.

## See also
* [Load](https://github.com/charonn0/Xojo-CookieEngine/wiki/CookieEngine.Load)