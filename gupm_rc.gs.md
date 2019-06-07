# gupm_rc.gs

This is a special file you can put in any folder (more commonly in the root of your project) that will be executed every time you execute a command. It is useful to set up your environment for example.

```
console.log("Setting up path.")
env("PATH", "some/thing");
```