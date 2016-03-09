# Using Crails with ODB
If you wish to use a SQL database along with Crails, we warmly recommend you to use the excellent [ODB](http://codesynthesis.com/products/odb) ORM. It is very much adapted

## Adding ODB to your project
#### Compile the crails-odb module
Once you've installed ODB, following the instructions from its [documentation](http://codesynthesis.com/products/odb/doc.xhtml), you will need to compile the `crails-odb` module.
If ODB wasn't installed when you first compiled Crails, re-compile it now. It will re-install Crails along with the `crails-odb` scripts and libraries.

#### Adding the crails-odb module
In your Crails application, use the `crails module odb install`. That command will change your `CMakeLists.txt` to compile your server with `libcrails-odb`.

## Using the ODB guard plugin