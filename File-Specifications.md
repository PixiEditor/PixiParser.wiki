A .pixi file contains info about the document and the layer, and the layer images themselves

The document first starts with a Int32 that contains the amount of bytes left to parse followed by all the data of the [SerializableDocument](https://github.com/PixiEditor/PixiParser/blob/master/src/PixiParser/Models/SerializableDocument.cs) packed into a [message pack](https://msgpack.org/) object
