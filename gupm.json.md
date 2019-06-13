# gupm.json

* name
```
Name of the project (cannot be blank)
```
* version
```
Version of the project
```
* cli
  * aliases
```
    Define aliases to command to use with gupm.
    ex : "start": "g node index.js", will run "g node index.js"
    when you run "g start"
```
  * defaultProviders
```
    Choose the default provider for each cli commands. For example,
    "install": "go" will by default use go to install packages.
```
* config
  * default
```
    Default config to be used with the project
```
* dependencies
  * default
```
    Default dependency list to be used with the project
```
  * defaultProvider
```
    Default protocol to be used with install. For example, using "npm" here will install "npm://package"
    when you run "g install package"
```