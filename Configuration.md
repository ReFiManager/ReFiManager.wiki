# Configuration

```js
$("#example").ReFiManager({
    baseUrl: "",
    startDirectory: ""
    multiselect: "",
    inserter: function (files) {}
});
```
## Options

* `baseUrl` - base url for server side implementation. For example if you set `baseUrl` to `http://api.example.com/v1` RefiManager will be generate URLs in `http://api.example.com/v1/:type[/:id]` format. For more informations about API please se [[this post|API]] 
* `startDirectory` - there is expected unique `id` of directory. For more informations about `id` please see [[this post|API#fsObject]]
* `inserter` - is function (callback) for insert selected items (files or direcotries) in ReFiManager. For more informations please see [[Examples]]
* `multiselect` - set to `true` if you can allow select multiple files or directories. You you set `false` you can select only one file or directory. **Default value is `true`**