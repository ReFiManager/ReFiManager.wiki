# Installation

## 1. Download

Best way for use ReFiManager in you project is using [bower](http://bower.io/)

**Bower:**

```shell
$ bower install --save refimanager
```
or you can [download](https://github.com/ReFiManager/ReFiManager/archive/master.zip) this repository

## 2. Download required [bootstrap](https://github.com/twbs/bootstrap)

You must download [bootstrap](https://github.com/twbs/bootstrap) only if you download ReFiManager manually. If you use [bower](http://bower.io/) for installation this package [bootstrap](https://github.com/twbs/bootstrap) will be downloaded automatically

## 3. Link important files

```html
<script type="text/javascript" src="bower_components/refimanager/dist/js/ReFiManager.js"></script>
<!-- or -->
<script type="text/javascript" src="bower_components/refimanager/dist/js/ReFiManager.min.js"></script>
```
and you must link [bootstrap](https://github.com/twbs/bootstrap) files too.

## 4. Add into you app

You can use [jQuery](https://jquery.com/)
```js
$("#example").ReFiManager({options})
```
or not
```js
ReFiManager.create(document.getElementById("example"), {options})
```
For more informations about `options` and configuration please see [[Configuration]]