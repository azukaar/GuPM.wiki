# Repositories

Starting a GuPM repositories couldn't be simpler.

```
g repo bootstrap
```

This command will create a simple gupm_list.json in your folder, which will be the entry point of any further deployement.

example of list file : 

```
{
 "packages" : {
    "myPackage" : [ "0.0.1", "0.0.2", "0.0.3" ]
 }
}
``` 

The packages will be contained in sub-folders (package/version/package-version.tgz)
The whole thing is managed by the `g publish` command so you don't have to.


Packages are installable from your repo with:

```
g install https://   yourrepo.io   :   package-name
```