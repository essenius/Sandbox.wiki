Welcome to the Sandbox wiki!

||\| Add \| *object* \| To \| *object* \| At \| *locator* \||
--|:--
Description:|Add the content of an object into another object
In:|the object to add, the object to be added to, the locator where it needs to be added
Out:|whether or not the operation succeeded
Example(s):|	|\| Add \| $contributor \| to \| $article \| at \| //a:entry[2]//m:properties \|
Note:|not supported for text objects

||\| Classes In \| *assembly path* \||
--|:--
Description:|Return a list of classes in an assembly|
In:| the path to the assembly
Out:| list of classes in that assembly
Example(s):|	|\| show \| classes in \| RestTests.dll \|

|| \| Create Object From \| *string* \||
--|:--
Description:|Create a new object from a string. It will establish the format by trying to parse it into each of the supported formats, and using the format for which parsing succeeds.
In:|the string to be transformed
Out:|the object, to be assigned to a FitNesse symbol
Example(s):|\| $body= \| Create Object From \| {} \|
Note:| Parsing a string to text always succeeds. So if the string can’t be parsed to JSON or XML, it will return as a TEXT object

|| \| Create \| *object type* \| Object From \| *string* \||
--|:--
Description:|Create a new object of a specified type from a string
In:|the required object type, the string to be transformed
Out:|the object, to be assigned to a FitNesse symbol
Example(s):|\| $body= \| create \| text \| object from \| {} \|
Note:|Valid values for *object type* are json, text and xml
