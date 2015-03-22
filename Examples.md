# Examples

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
    <link rel="stylesheet" type="text/css" href="bower_components/bootstrap/dist/css/bootstrap.min.css">
  </head>
  <body>
    <div id="manager"></div>
    <script type="text/javascript" src="bower_components/jquery/dist/jquery.js"></script>
    <script src="bower_components/bootstrap/dist/js/bootstrap.min.js"></script>
    <script type="text/javascript" src="bower_components/refimanager/dist/js/ReFiManager.js"></script>
    <script type="text/javascript">
      console.log(window);
      $("#manager").ReFiManager({
          baseUrl: "http://rf-manager-server.dev",
          startDirectory: btoa("/"),
          inserter: function (files) {
            window.opener.inserter(files);
            window.close();
          }
        })
    </script>
  </body>
</html>
```