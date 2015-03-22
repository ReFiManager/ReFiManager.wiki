# Examples

## List of examples

* [[Basic example|Examples#basic-example]]
* [[tinyMCE integration|Examples#tinyMCE-integration]]

## Basic example

Select files and insert into `<ul>` list

index.html

```html
<html>
  <head>
    <meta charset="utf-8">
  </head>
  <body>

    <a href="#" id="selectButton">Select files</a>
    <ul id="fileList"></ul>

    <script type="text/javascript" src="jquery.min.js"></script>
    <script type="text/javascript">
      $("#selectButton").on('click', function () {
        win = window.open("pop-up.html");
      });
      window.inserter = function (files) {
        for (i = 0; i < files.length; i++) {
          var file = files[i];
          $("#fileList").append("<li>" + file.name + "</li>");
        }
      }
    </script>
  </body>
</html>
```
pop-up.html

```html
<html>
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" type="text/css" href="bootstrap.min.css">
  </head>
  <body>
    <div id="manager"></div>
    <script type="text/javascript" src="jquery.js"></script>
    <script type="text/javascript" src="bootstrap.min.js"></script>
    <script type="text/javascript" src="ReFiManager.js"></script>
    <script type="text/javascript">
      $("#manager").ReFiManager({
          baseUrl: "http://api.example.com/v1",
          startDirectory: btoa("/"),
          multiselect: true,
          inserter: function (files) {
            window.opener.inserter(files);
            window.close();
          }
        })
    </script>
  </body>
</html>
```

## tinyMCE integration

index.html

```html
<html>
<head>
  <meta charset="utf-8">
</head>
<body>

<textarea></textarea>

<script type="text/javascript" src="bower_components/jquery/dist/jquery.js"></script>
<script type="text/javascript" src="tinymce/tinymce.min.js"></script>
<script type="text/javascript">

  ReFiManagerCallback = function (callback) {
    tinyMCE.activeEditor.windowManager.open({
      file : "pop-up.html",
      title : "ReFiManager",
      width : $(document).width() - 100,  // Your dimensions may differ - toy around with them!
      height : $(document).height() - 100,
      resizable : "yes",
      inline : "yes",  // This parameter only has an effect if you use the inlinepopups plugin!
      close_previous : "no"
    }, {
      onInsert: function (files) {
        callback("http://rf-manager-server.dev/" + files[0].type + "/" + files[0].id);
      }
    });
  }

  tinymce.init({
    selector: "textarea",
    plugins: [
        "advlist autolink lists link image charmap print preview anchor",
        "searchreplace visualblocks code fullscreen",
        "insertdatetime media table contextmenu paste"
    ],
    toolbar: "link image",
    file_picker_callback: function(callback, value, meta) {
      ReFiManagerCallback(callback);
    }
  });
</script>
</body>
</html>
```

pop-up.html

```html
<html>
  <head>
    <meta charset="utf-8">
    <link rel="stylesheet" type="text/css" href="bower_components/bootstrap/dist/css/bootstrap.min.css">
  </head>
  <body>
    <div id="manager"></div>
    <script type="text/javascript" src="bower_components/jquery/dist/jquery.js"></script>
    <script src="bower_components/bootstrap/dist/js/bootstrap.min.js"></script>
    <script type="text/javascript" src="tinymce/tinymce.min.js"></script>
    <script type="text/javascript" src="bower_components/refimanager/dist/js/ReFiManager.js"></script>
    <script type="text/javascript">
      $("#manager").ReFiManager({
          baseUrl: "http://rf-manager-server.dev",
          startDirectory: btoa("/"),
          multiselect: false,
          inserter: function (files) {
            parent.tinymce.activeEditor.windowManager.getParams().onInsert(files);
            parent.tinymce.activeEditor.windowManager.close();
          }
        })
    </script>
  </body>
</html>
```