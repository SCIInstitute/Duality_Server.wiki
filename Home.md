The server component of the Duality system hosts scene definitions and scene data which can be accessed and displayed by the [front end](https://github.com/SCIInstitute/Duality_iosFrontend/).

## Scene Definitions

A scene consists of multiple objects which are rendered by the front end. Objects can be geometric or volumetric and they can either be stored as files on the server which are downloaded by the front end or generated dynamically by executing a Python script on the server with parameters which the user selected in the front end. A scene definition contains all the information the front end needs to display a scene. A detailed documentation of the scene definition format can be found [here](https://github.com/SCIInstitute/Duality_iosFrontend/wiki/Scene-Definition-Format)

## Command Line Options

* --dataPath=\<path> specifies the path where the scene definitions are located (default: ./)
* --tcpPort=\<port number> specifies the port where the server is listening for incoming connections from front ends (default: 10123)