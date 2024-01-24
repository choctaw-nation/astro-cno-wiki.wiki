Set these up in WPE environments.

Be sure to replace `https://choctawnation.com` with the appropriate domain.

```
x-frame-options SAMEORIGIN
permissions-policy		geolocation=(self "https://choctawnation.com"), microphone=()
referrer-policy			origin
strict-transport-security	max-age=63072000; includeSubDomains; preload
x-content-type-options	nosniff
```