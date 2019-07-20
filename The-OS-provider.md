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

Alternatively when using a GUPM repo, you can use the keyword "OS" in the namespace in order to automatically switch sub-repo based on OS.

```
g plugin install https://azukaar.github.io/GuPM-official/repo:OS/node
```

See more in the "repositories" section of the wiki.