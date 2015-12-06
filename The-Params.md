# Params
The `Crails::Params` object is used to provide data about the http query to the user. It gives you access to the query headers, parameters and uploaded files.

### DataTree
The `DataTree` class is an API built upon boost's [property_tree](http://www.boost.org/doc/libs/1_59_0/doc/html/property_tree.html). It allows you to store and retrieve value from their path:

```C++
DataTree datatree;

datatree["user"]["firstname"] = "Francis";
datatree["user"]["lastname"] = "Huster";
cout << datatree["user"].to_json() << endl; // Displays: { "firstname": "Francis", "lastname": "Huster" }
```

Since it uses a property_tree, you can also minimize the impact of using a DataTree by not using the `operator[]` when it isn't necessary:

```C++
datatree["user.firstname"] = "Francis";
```

### Parameters
All the parameters collected in the url and the body of the request are provided to you through the root of the `Params` object. Here's an example displaying an uri parameter that is provided by the request `GET /route?param=value HTTP/1.1`:

```C++
using namespace Crails;

void Router::initialize()
{
  match("GET", "/route", [](Params& params)
  {
    std::cout << "`route` was called with param=" << params["param"].as<string>() << std::endl;
  });
}
```

### Uploaded files
The uploaded files are temporarily stored on the filesystem. The `Params` object comes with the `uploaded_file` method, which allows you to look for uploaded files, and get the upload data (such as the location of the uploaded file on the filesystem, or the original name of the file).

Here's an exemple of handler displaying data about a file upload:
```C++
void route_endpoint(Crails::Params& params)
{
  const Crails::Params::File* avatar_file = params.uploaded_file("avatar");

  if (avatar_file)
  {
    std::cout << "The request contained a file upload named 'avatar'" << std::endl;
    std::cout << "Stored on filesystem at: " << avatar_file->temporary_path << std::endl;
    std::cout << "Mimetype: " << avatar_file->mimetype << std::endl;
    std::cout << "Original filename: " << avatar_file->name << std::endl;
  }
  else
    std::cout << "No file upload named 'avatar'" << std::endl;
}
```

### Session
The `Params` object also exposes the `Session` object to you:

```C++
void route_handler(Crails::Params& params)
{
  Data          session = params.get_session();

  if (session["user_id"].exists())
  {
    unsigned long user_id = session["user_id"];
    std::string   auth_token = session["auth_token"];

    std::cout << "User " << user_id << " logged with authentication token '" << auth_token << '"' << std::endl;
  }
  else
  {
    session["user_id"] = 1;
    session["auth_token"] = "dummy";
    std::cout << "The session didn't have any user data. Run the request again and it'll have some." << std::endl;
  }
}
```