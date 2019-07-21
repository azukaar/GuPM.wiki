# GuScript references

- [GuScript references](#guscript-references)
- [UI](#ui)
    + [waitForInput](#waitforinput)
    + [waitForMenu](#waitformenu)
    + [waitForKey](#waitforkey)
- [Files](#files)
  * [File Management](#file-management)
    + [dir](#dir)
    + [readJsonFile](#readjsonfile)
    + [readFile](#readfile)
    + [copyFiles](#copyfiles)
    + [writeJsonFile](#writejsonfile)
    + [writeFile](#writefile)
    + [mkdir](#mkdir)
    + [fileExists](#fileexists)
    + [readDir](#readdir)
  * [Archives](#archives)
    + [tar](#tar)
    + [untar](#untar)
    + [unzip](#unzip)
  * [Misc.](#misc)
    + [saveFileAt](#savefileat)
    + [createSymLink](#createsymlink)
- [Network](#network)
  * [HTTP](#http)
    + [httpGet](#httpget)
    + [httpGetJson](#httpgetjson)
- [Misc.](#misc-1)
  * [Semantic version](#semantic-version)
    + [semverInRange](#semverinrange)
    + [semverLatestInRange](#semverlatestinrange)
  * [OS Functions](#os-functions)
    + [sleep](#sleep)
    + [pwd](#pwd)
    + [env](#env)
    + [exec](#exec)
    + [run](#run)
    + [exit](#exit)
  * [Others](#others)
    + [saveLockDep](#savelockdep)
  * [Globals](#globals)
    + [_OSNAME](#-osname)

# UI

### waitForInput
```javascript
var name = waitForInput("Please type your name")
```

### waitForMenu
```javascript
var favoriteMeal = waitForMenu(["pizza", "burger", "salad"])
```

### waitForKey
```javascript
console.log("Press any key to continue.")
waitForKey()
```

# Files

## File Management

### dir 
```javascript
// List file array based on glob
var files = dir("*.js")
```

### readJsonFile
```javascript
var file = readJsonFile("path/to/file")
```

### readFile
```javascript
var file = readJson("path/to/file")
```

### copyFiles
```javascript
copyFiles("file", "path/to/dest")
copyFiles(["file1", "file2"], "path/to/dest")
copyFiles(dir(".css"), "path/to/dest")
```

### writeJsonFile
```javascript
writeJsonFile("path/to/file", {foo: "bar"})
```

### writeFile
```javascript
writeFile("path/to/file", "Hello world!")
```

### mkdir
```javascript
// recursively create folders
mkdir("path/to/folder")
```

### fileExists
```javascript
if(fileExists("path/to/file")) {
 // ...
}
```

### readDir
```javascript
// list array of file in dir
console.log(readDir("path/"))
```

## Archives

### tar
```javascript
var tarred = tar("path/to/folder")
saveFileAt(tarred, "path/to/destination")
```

### untar
```javascript
var tarFile = readFile("path/to/source")
var unTarred = unzip(tarFile)
saveFileAt(unTarred, "path/to/destination")
```

### unzip
```javascript
var zipFile = readFile("path/to/source")
var unzipped = unzip(zipFile)
saveFileAt(unzipped, "path/to/destination")
```

## Misc.

### saveFileAt
```javascript
// save a file object returned by another function (ex: unzip) to the disk.
saveFileAt(file, path)
```

### createSymLink
```javascript
createSymLink(source, dest)
```


# Network 

## HTTP

### httpGet 
```javascript
var result = httpGet(url)
```

### httpGetJson
```javascript
var result = httpGetJson(url)
```

# Misc.

## Semantic version

### semverInRange
```javascript
semverLatestInRange("> 0.0.1 < 1.0.0", "1.0.0") // false
```

### semverLatestInRange
```javascript
semverLatestInRange("0.0.x", ["0.0.1", "0.0.2", "0.1.0"]) // 0.0.2
```

## OS Functions

### sleep
```javascript
// sleep 1000 ms
osSleep(1000)
```

### pwd
```javascript
// return current folder
console.log(pwd);
```

### env
```javascript
// set environment variable 
env("PATH", pwd())
```

### exec
```javascript
// Execute a CLI command in a separated fashion. The output will be printed in the command
exec("command", ["arg1", "arg2", "arg3])
exec("go", ["build", "index.go"])
```

### run
```javascript
// Same as exec() except the output is returned
console.log(run('ls', []))
```

### exit
```javascript
// interrupt script
exit()
```

## Others 

### saveLockDep
```javascript
// Helps providers to lock dependencies in (indicate it has been correctly downloaded)
saveLockDep("path/to/dep")
```

## Globals

### _OSNAME
```javascript
console.log(_OSNAME) // windows - darwin - linux
```

### _DIRNAME
```javascript
console.log(_DIRNAME) // dir your script is executed from
```