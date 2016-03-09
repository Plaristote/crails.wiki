# Using Crails with ODB
If you wish to use a SQL database along with Crails, we warmly recommend you to use the excellent [ODB](http://codesynthesis.com/products/odb) ORM.

Be warned, Crails mostly deliver you the features of ODB as they come. You will need to read and learn the ways of the ODB ORM before using it in a Crails application (although a Crails application can be a good training environment for you with ODB).

## Adding ODB to your project
#### Compile the crails-odb module
Once you've installed ODB, following the instructions from its [documentation](http://codesynthesis.com/products/odb/doc.xhtml), you will need to compile the `crails-odb` module.
If ODB wasn't installed when you first compiled Crails, re-compile it now. It will re-install Crails along with the `crails-odb` scripts and libraries.

#### Adding the crails-odb module
In your Crails application, use the `crails module odb install` command. It will change your `CMakeLists.txt` to compile your server with `libcrails-odb`, and add the `crails-odb` task to your `Guardfile`.

## Using the ODB guard plugin
When using the ODB ORM, you are supposed to use the odb compiler on your models. The CrailsODB guard plugin takes care of running the odb compiler on all the `hpp` files it finds in the folder `app/models/`.

_Warning: migrations are not supported yet. If you want to use migrations, disable the CrailsODB guard plugin, and run the odb compiler manually._

## Using the CRAILS_DATABASE macro
From your Crails application, you can get a `thread_local` instance of a configured database using the `CRAILS_DATABASE` macro (see [Databases](The-Database) to know how to configure a database for use with the CRAILS_DATABASE macro).

To use this macro with ODB, you need to include the crails odb database header:
```cpp
#include <crails/databases/odb.hpp>
```
The macro will return an instance of `ODB::Database`. This object allows you then to get a reference to your database, casting it to the proper database type (that is, `odb::pgsql::database`, `odb::sqlite::database`, depending on what ODB backend you are currently using).

Here's an example of a route endpoint using ODB to fetch a model:

```cpp
// app/models/person.hpp
#include <crails/databases/odb.hpp>

#pragma db object pointer(std::shared_ptr)
struct Person
{
  friend class odb::access;

  #pragma db id auto
  unsigned long id;
  std::string first_name;
  std::string last_name;
};
```
```cpp
// app/route_handler.cpp
#include "app/models/person.hpp"
#include "app/models/person-odb.hxx" // don't forget to include the ODB generated headers

using namespace std;

shared_ptr<Person> get_person_from_id(unsigned long id)
{
  auto& database = CRAILS_DATABASE(ODB, "my_configuration_name").get_database<odb::pgsql::database>();

  return database.query_one<Person>(odb::pgsql::query<Person>::id == person_id);
}

DataTree route_endpoint(Crails::Params& params)
{
  DataTree response, response_object;
  shared_ptr<Person> person = get_person_from_id(params["id"].as<unsigned long>());

  response_object["person"]["first_name"] = person->first_name;
  response_object["person"]["last_name"] = person->last_name;
  response["body"] = response_object["person"].to_json();
  return response;
}
```