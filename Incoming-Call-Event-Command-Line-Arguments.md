The _Incoming Call_ event command handler supports the injection of the following arguments to the executed command line via the pattern `${variable}`, where variable is one of:
- caller.uri
- caller.address
- caller.name
- caller.id

For example:
```
cmd /k echo ${caller.id}
```