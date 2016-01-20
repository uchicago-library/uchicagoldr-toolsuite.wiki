The uchicagoldr-primary library code abides by (or at least tries to abide by) the following conventions in order to foster ease of use, interoperability, and extensibility:

* PEP8
* Classes should be grouped into files on disk by their inheritance. The file name on disk should be the name of parent-most class contained in that file in all lowercase. 
  * Eg: `batch.py, item.py, ldrconfiguration.py`
* Classes should be named in camel case, including a capital first letter. When utilizing acronyms the acronyms should be in all uppercase.
  * Eg: `Batch, AccessionItem, LDRConfiguration`
* Variables should be named in snake case, and as often as possible be named informatively.
  * Eg: `this_is_a_variable_name, item, the_original_record`
* Method names should be in snake case.
  * Eg: `def get_record(self)`
* Public methods should, whenever possible and appropriate, return an instance of the `Output` class.
* Private methods should be proceeded by an underscore.
  * Eg: `def _private_method(self)`
* Exceptionally private methods should be proceeded by two underscores
  * Eg: `def __this_should_probably_never_be_called(self)`