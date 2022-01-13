You can add new Options put them in the data-opt attribute with a space between them.
e.g. <br>
`<script src="js/mystils.js" data-opt="cVI jQ"></script>`

All avaible Options:
| Option  | Explenation |
| --- | --- |
| <h5 align="center">`cVI`</h5> | Logs if the installation is valid |
| <h5 align="center">`prototype`</h5> | If turned on only add prototype functions to all objecttypes declared in the extra attribute data-prototype. e.g. <br> `<script src="js/mystils.js" data-opt="prototype" data-prototype="Array String"></script>` <br>Avaible prototype options are: `String`, `Array`, `Object`, `Number` |
| <h5 align="center">`jQ`</h5> | Adds jQuery  |
| <h5 align="center">`jQEasie`</h5> | Adds the jQuery extension [easie](https://jaukia.github.io/easie/)(only if `jQuery` option added) |
| <h5 align="center">`vue`</h5> | Adds vue|
| <h5 align="center">`css`</h5> | Adds [standard css](https://github.com/MysticalEnnio/mystils/wiki/Options#standard-css) |
<!-- | <h5 align="center">``</h5> |  | -->

### Standard css
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Helvetica', cursive;
}
          
body {
  overflow: hidden;
}
          
.center {
  margin: auto;
}
```