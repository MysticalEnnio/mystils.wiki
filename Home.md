# Installation

To install mystils you need to add a new script tag to your html code linking to your mystils file.

Additionally you can add the attribute data-opt which is for configuring your installation of mystils.

It should look like this:

`<script src="js/mystils.js" data-opt=""></script>`

To verify your install you can add the option cVI(checkValidInstallation):

`<script src="js/mystils.js" data-opt="cVI"></script>`


# Options

You can add new Options put them in the data-opt attribute with a space between them.
e.g.
`<script src="js/mystils.js" data-opt="cVI jQ"></script>`

All avaible Options:
| Option  | Explenation |
| --- | --- |
| `cVI`  | logs if the installation is valid |
| `prototype` | if turned on only add prototype functions to all objecttypes declared in the extra attribute data-prototype.
                e.g. <script src="js/mystils.js" data-opt="prototype" data-prototype="Array String"></script> |
| `jQuery`  | adds jQuery  |
| `jQEasie` | adds the jQuery extension [easie](https://jaukia.github.io/easie/) |