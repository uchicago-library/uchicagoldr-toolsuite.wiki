# Style Guidelines for the uchicagoldr Code Base #

* When possible code should abide by the guidelines established by [PEP8](http://legacy.python.org/dev/peps/pep-0008/)
* Classes should be named in camel case, including a capital first letter. When utilizing acronyms the acronyms should be in all uppercase.
  * Eg: `Stager, LDRConfiguration`
* Variables should be named in snake case, and as often as possible be named informatively.
  * Eg: `this_is_a_variable_name, item, the_original_record`
* Method names should be in snake case.
  * Eg: `def get_record(self)`
* Private methods should be proceeded by an underscore.
  * Eg: `def _private_method(self)`
* In the interest of making portable code, classes should aim to provide as much functionality through "special" functions as possible by implementing when appropriate...
  * \_\_str\_\_()
  * \_\_repr\_\_()
  * \_\_eq\_\_()
  * \_\_iter\_\_()
  * etc.
* Finalized work should include documentation at least at the docstring level.
  * Docstrings should attempt to abide by [PEP 257](https://www.python.org/dev/peps/pep-0257/) and [PEP 287](https://www.python.org/dev/peps/pep-0287/)
  * See a description of [requirements here](https://github.com/uchicago-library/uchicagoldr-primary/wiki/Doc-string-Guidelines)
* Imports should be arranged as follows at the top of a module
  * Imports of builtins
    * eg: ```from sys import argv```
  * Imports from third party libraries
    * eg: ```from magic import from_file```
  * Imports from project libraries
    * eg: ```from uchicagoldr.stager import Stager```

