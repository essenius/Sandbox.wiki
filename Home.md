Welcome to the Sandbox wiki!

One|Two
--|--
**Add To At**|<div style="width:600px">Add the content of an object into another object</div>
in: the object to add,<br/>the object to be added to,<br/>the locator where it needs to be added|Out: whether or not the operation succeeded
Example(s):	|\| Add \| $contributor \| to \| $article \| at \| //a:entry[2]//m:properties \|
Note:|not supported for text objects
||
**Classes In**|<div style="width:600px">Return a list of classes in an assembly</div>
In: the path to the assembly|Out: list of classes in that assembly
Example(s):	|\| show \| classes in \| RestTests.dll \|
||
**Create Object From**|Create a new object from a string. It will establish the format by trying to parse it into each of the supported formats, and using the format for which parsing succeeds. 
In: the string to be transformed|Out: the object, to be assigned to a FitNesse symbol
Example(s):	|\| $body= \| Create Object From \| {} \|
Note:| Parsing a string to text always succeeds. So if the string can’t be parsed to JSON or XML, it will return as a TEXT object
