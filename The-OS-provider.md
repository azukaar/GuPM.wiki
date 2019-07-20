By default, GuPM will use the "os" provider to install packages.

```
g i mysql
```

The OS provider is setup to fallback to an OS specific provider depending on your OS.

You can find the setup in ~/.gupm/gupm/gupm.json:

```
            "osProviders": {
                "linux": "linux",
                "mac": "brew",
                "windows": "chocolatey"
            }
```