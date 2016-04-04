# modules

Modules are the files containing the code. Each module should have the following information delineated at the top of the file, below the import statements

1. author = who is writing this code?
2. email = how do I contact this person with questions?
3. company = the company employing this person.
4. copyright = a statement of copyright about the code: it will likely be the name of the company employing the coder and the year
5. publication = the date in ISO-8601 format that this code was created or finalized
6. version = the current version of this code expressed as X.Y.Z where X is the major version, Y is the minor version and Z is the patch version.

These should be defined as internal variables like so
```python
__author__ = "Your Name"
__email__ = "Your Email"
__company__ = "Your Company"
__copyright__ = "Copyright Text"
__publication__ = "ISO-8601 Date"
__version__ = "X.Y.Z"
```

A module must also have a short description (1-3 sentences) describing what the purpose of this module is.

# Classes

A class should be described with a multi-line doc-string describing the attributes of the class.

## Example
```python
"""
This line should be a concise stand alone summary.
More information can go in a couple more lines.

__Attributes__

* name (str): the name of this instance
* number_of_something (int): a number associated with this instance
"""
```

# methods/functions

A method should have a multi-line doc-string describing the arguments and keyword arguments passed to this method with the type and purpose of that argument. It should also have a 1-3 sentence description of what this method does and why it is present in the code.

## Example
```python
"""
This is an example method description. This line should be a short coherent summary.
This function writes to a file if one is specified in [to_file].
More info can go here, but try to keep it concise.

__Args__

1. a (int): the first arg. Its used for...
2. b (str): the second arg. Its used for...

__KWArgs__

* to_file (str): a filepath you could write to

__Returns__

* (list or None): a list full of things derived from arguments and attributes.
or None if the list is empty.
"""
```

# constructors

A constructor method should have a multi-line doc-string describing all of the activity occurring in object initialization to make this object a usable object.  It should also delineate the arguments and keyword arguments passed to the initialization function.

## Example
```python
"""
Initializes an instance of some class. This class is for stuff.

__Args__

1. name (str): The string that is loaded into the instances name attribute.
Used for determining blah blah blah....

__KWArgs__

* number_of_something (int): An integer whose value divided by two is loaded into the instances number_of_something attribute.
It is divided by two for this reason, and is used to do the following...
"""
```