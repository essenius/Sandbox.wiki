Welcome to the Sandbox wiki!

|Add To At|Add the content of an object into another object
:--|:--
in:|the object to add,<br/>the object to be added to,<br/>the locator where it needs to be added
Out:|whether or not the operation succeeded
Example(s):|	|\| Add \| $contributor \| to \| $article \| at \| //a:entry[2]//m:properties \|
Note:|not supported for text objects

Classes In|Return a list of classes in an assembly
:--|:--
In: | the path to the assembly
Out:| list of classes in that assembly
Example(s):|	|\| show \| classes in \| RestTests.dll \|

|table|
|--|
|<table><tr><th>Add To At</th><th>Add the content of an object into another object</th</tr><tr><td>in: the object to add,<br/>the object to be added to,<br/>the locator where it needs to be added</td><td>Out: whether or not the operation succeeded</td></tr><tr><td>Example(s):</td><td>\| Add \| $contributor \| to \| $article \| at \| //a:entry[2]//m:properties \|</td></tr><tr><td>Note:</td><td>not supported for text objects</td></tr></table>|
||
|<table><tr><th>Classes In</th><th>Return a list of classes in an assembly</th</tr><tr><td>In: the path to the assembly</td><td>Out: list of classes in that assembly</td></tr><tr><td>Example(s):</td><td>\| show \| classes in \| RestTests.dll \|</td></tr></table>|

### Create Object From

|Create Object From|Create a new object from a string. It will establish the format by trying to parse it into each of the supported formats, and using the format for which parsing succeeds.|
:--|:--
In|the string to be transformed
Out|the object, to be assigned to a FitNesse symbol
Example(s)|\| $body= \| Create Object From \| {} \|
Note:| Parsing a string to text always succeeds. So if the string can’t be parsed to JSON or XML, it will return as a TEXT object


**Create Object From**|Create a new object of a specified type from a string
* In: the required object type, <br/>the string to be transformed
* Out: the object, to be assigned to a FitNesse symbol
* Example(s):	|\| $body= \| create \| text \| object from \| {} \|
* Note: |Valid values for object type are json, text and xml
