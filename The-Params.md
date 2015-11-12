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

### Uploaded files
```C++
void route_endpoint(Crails::Params& params)
{
  const Crails::Params::File* avatar_file = params.uploaded_file("avatar");
}
```