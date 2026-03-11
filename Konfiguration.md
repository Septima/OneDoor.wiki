# IIS indstillinger

Hvis Url er for lang kan der opstå problemer


## web.config

```xml


<configuration>
  <system.webServer>
    <security>
      <requestFiltering>
        <requestLimits maxUrl="8192" maxQueryString="4096" />
      </requestFiltering>
    </security>
  </system.webServer>
</configuration>
```

## SegmentMaxLength:

Registry: HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\HTTP\Parameters

Set UrlSegmentMaxLength (DWORD) to 4096.

Run net stop http, net start http, then iisreset.