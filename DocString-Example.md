# modules

Modules are the files containing the code. Each module should have the following information delineated at the top of the file

1. author = who is writing this code?
2. email = how do I contact this person with questions?
3. company = the company employing this person.
4. copyright = a statement of copyright about the code: it will likely be the name of the company employing the coder and the year
5. publication = the date in ISO-8601 format that this code was created or finalized
6. version = the current version of this code expressed as X.Y.Z where X is the major version, Y is the minor version and Z is the patch version.

These should be defined as internal variables like so
* \__author\__
* \__email\__
* \__company\__
* \__copyright\__
* \__publication\__
* \__version\__

A module must also have a short description (1-3 sentences) describing what the purpose of this module is.

# classes

A class should be described with a multi-line doc-string describing the attributes of the class.

# methods

A method should have a multi-line doc-string describing the arguments and keyword arguments passed to this method with the type and purpose of that argument. It should also have a 1-3 sentence description of what this method does and why it is present in the code.

# constructors

A constructor method should have a multi-line doc-string describing all of the activity occurring in object initialization to make this object a usable object.  It should also delineate the arguments and keyword arguments passed to the initialization function.