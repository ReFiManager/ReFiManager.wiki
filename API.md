# API

## fsObject

`fsObject` is basic object with which ReFiManager works. All items in ReFiManager (files and directories) is representerd by this object.

This structure is expected from server and will be used in [[inserter function|Configuration]]

### Structure

```json
{
    "id": "",
    "name": "",
    "type": "",
    "mimeType": "",
    "meta": {
        "created": "",
        "size": ""
    }
}
```

* `id`
    * **REQUIRED**
    * Must be unique file or directory identifier
* `name`
    * **REQUIRED** 
    * Name of file or directory. 
    * This value can be displayed in ReFiManager
* `type`
    * **REQUIRED**
    * This value can be only `file` or `directory`.
* `mimeType` 
    * **REQUIRED only for files**
    * This value is required only for files for directories can be empty
* `meta`
    * OPTIONAL
    * `created`
        * Expected value is date time in timestamp format 
        * File or directory creating date
    * `size`
        * Expected size of file in bytes
        * For directories will be ignored

### Tips

* You can add custom values into this structure which will be useful in [[inserter function|Configuration]]
* `id` in `fsObject` can be `id` from database if you use virtual file system or if you use real file system you can encode path (for example by base64 algorithm) and you get unique `id`. Use path is not recommended because contains `/` and this `id` will be send in URL and with `/` can be problem.

## Server side API

[You can see full API documentation on apiary.io](http://docs.refimanager.apiary.io/#)