You can add new Options put them in the data-opt attribute with a space between them.
e.g.
`<script src="js/mystils.js" data-opt="cVI jQ"></script>`

<style>
center {
    margin: auto;
}
</style>

All avaible Options:
| Option  | Explenation |
| --- | --- |
| <center><h5>`cVI`</h5></center> | Logs if the installation is valid |
| `prototype` | If turned on only add prototype functions to all objecttypes declared in the extra attribute data-prototype. e.g. <br> `<script src="js/mystils.js" data-opt="prototype" data-prototype="Array String"></script>` |
| `jQuery` | Adds jQuery  |
| `jQEasie` | Adds the jQuery extension [easie](https://jaukia.github.io/easie/) |