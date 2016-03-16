# Using Crails with ODB
If you wish to use a SQL database along with Crails, we warmly recommend you to use the excellent [ODB](http://codesynthesis.com/products/odb) ORM.

Note that our documentation will not teach you how to use ODB. You will need to read and learn the ways of the ODB ORM before using it in a Crails application: have a good look at [ODB's manual](http://codesynthesis.com/products/odb/doc/manual.xhtml) first.

Apart from integrating ODB within Crails' database system, the `crails-odb` module comes with a few tools to integrate odb's compiler within our guard-based pipeline, and to take care of database migrations for you. However, if some of our decisions don't match your needs, you can our guard plugin and our migrating task at anytime, and use odb's tools as you see fit instead.

## Adding ODB to your project
#### Compile the crails-odb module
Once you've installed ODB, following the instructions from its [documentation](http://codesynthesis.com/products/odb/doc.xhtml), you will need to compile the `crails-odb` module.
If ODB wasn't installed when you first compiled Crails, re-compile it now. It will re-install Crails along with the `crails-odb` scripts and libraries.

#### Adding the crails-odb module
In your Crails application, use the `crails module odb install` command. It will change your `CMakeLists.txt` to compile your server with `libcrails-odb`, and add the `crails-odb` task to your `Guardfile`.

#### Managing backends support
You can enable or disable the support for some SQL backends using the `ODB_WITH...` options that were added to your `CMakeLists.txt`.

## Using the ODB guard plugin
When using the ODB ORM, you are supposed to use the odb compiler on your models. The CrailsODB guard plugin takes care of running the odb compiler on all the `hpp` files it finds in the folder `app/models/`, unless they don't contain any occurences of `#pragma db`.

#### Database migration
If you are using the CrailsODB guard plugin, then you can also use the `odb_migrate` task that comes with the crails-odb module. It is used to apply odb's generated schema on a target database.

The task take the key of your database configuration in `config/databases.cpp` as a parameter, to find out which configuration to load. For instance, if you wanted to prepare the "my_sql_db" database configuration, here's the command you'd launch, from your application directory:
```
build/tasks/odb_migrate/task my_sql_db
```
###### Creating a database
By default, the `odb_migrate` task doesn't create your database if it does not exist. You can try using the option `-c` if you want to create the database as well.
```
build/tasks/odb_migrate/task -c my_sql_db
```
Note that this is only supported for PostgreSQL right now. Also, if the user configured for your database does not have the right to create a database, you need to edit `tasks/odb_migrate/main.cpp` and make sure the call to `ODB::Database::create_from_settings` has the credentials of a user who can create users and databases in its parameters.

###### Dropping the schema
If you wish to drop the schema for your database, use the option `-d`:
```
build/tasks/odb_migrate/task -d my_sql_db
```

###### Notes about odb_migrate
- `odb_migrate` does not create the database for you: unless you are using sqlite, you will have to create it yourself before launching a migration
- If you are not using odb's version pragma, you'll have to drop your database and migrate it again whenever there's a change to your database schema.
Otherwise, `odb_migrate` will figure that your database is up to date, and will display "Nothing to do".

#### Using schema versions
The `odb_migrate` task also supports odb's version feature, as long as you are using a single version for all your models.

If you wish to implement specific behaviors during a migration, you should implement those in the `task/odb_migrate/main.cpp` file, between the `migrate_schema_pre` and `migrate_schema_post` calls.

#### Configuring the odb compiler
The odb compiler provides many options, some of which you can specify as options of the CrailsODB guard plugin. These options are documented [here](http://codesynthesis.com/products/odb/doc/odb.xhtml).

```
odb compiler options available from CrailsODB guard plugin:
- output (defaults to lib/odb)
- include_prefix (defaults to app/models)
- table_prefix
- cpp_version (defaults to c++11)
- default_pointer
- hxx_prologue
- ixx_prologue
- cxx_prologue
- schema_prologue
```

We also provide our own options:
- `requires`: prepends include directives to `hxx_prologue`.
- `embed_schema`: set to true if you want your databases to be manageable directly from the server, using the `ODB::Database::migrate` and `ODB::Database::drop` methods (defaults to false which makes it only available to the `odb_migrate` task).

Here's a example of configuration for an application using PostgreSQL, and setting odb's default pointer type to a custom class defined in `app/my_ptr_type.hpp`.

```ruby
# Guardfile
group :before_compile do
  guard 'crails-odb', requires: ["app/my_ptr_type.hpp"], default_pointer: "my_ptr_type" do
    watch(%r{app/models/.+h(pp|xx)?$})
  end
end
```

Note that `crails/safe_ptr.hpp` is always required, so you do not need to specify it if you wish to make Crails' safe_ptr the default pointer type for odb.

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