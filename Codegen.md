#code generation
## REST Api

## Sofia Model
There is a [generator file](https://github.com/andiikaa/sofia2csharp) which lets you generate the model classes in *csharp*.
- open account in [genmymodel](https://www.genmymodel.com/)(should be free)
- create new EMF Project
- import the [sofia.ecore](https://raw.githubusercontent.com/IoTUDresden/proteus/master/bundles/model/eu.vicci.process.model/model/sofia.ecore) file
- create new generator
- import the [ecore2csharp.mtl](https://github.com/andiikaa/sofia2csharp) generator code
- generate files
- edit manually the errors, which are caused by multiple inheritance (Identifiable, Nameable)