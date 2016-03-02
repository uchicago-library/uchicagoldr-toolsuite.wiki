
* Container classes
** AccessionDirectory
superclass: Batch
*** attributes
| name      | type | description |
|-----------+------+-------------|
| root_path | str  |             |
| accession | str  |             |
|-----------+------+-------------|
*** methods
| name                              | visibility | parameters      | output    |
|-----------------------------------+------------+-----------------+-----------|
| add_items                         | public     | Item            | none      |
| get_accession                     | public     | none            | str       |
| set_accession                     | public     | str             | none      |
| get_root_path                     | public     | none            | str       |
| mint_accession_identifier         | public     | none            | str       |
| convert_to_relative_path          | public     | str, a_path=str | none      |
| set_root_path                     | public     | str             | none      |
| find_accession_from_relative_path | public     | a_path=str      | str       |
| collect_from_directory_tree       | public     | str, str        | none      |
| walk_directory_picking_files      | public     | str             | generator |
|-----------------------------------+------------+-----------------+-----------|
** Batch
*** attributes
|-------+------+-------------|
| name  | type | description |
|-------+------+-------------|
| items | list |             |
|-------+------+-------------|
*** methods
| name                 | private | parameters | output              |
|----------------------+---------+------------+---------------------|
| add_item             | public  | Item       | (Boolean,Exception) |
| get_item_by_index    | public  | int        | Item                |
| get_item             | public  | Item       | Item                |
| remove_item_by_index | public  | int        | Item                |
| pop_item_by_index    | public  | int        | Item                |
| remove_item          | public  | Item       | none                |
| pop_items            | public  | list       | none                |
| set_items            | public  | list       | none                |
| set_items_gen        | public  | generator  | none                |
| set_items_iter       | public  | iterator   | none                |
| get_items            | public  | none       | Item                |
|----------------------+---------+------------+---------------------|
** Directory
superclass: Batch
*** attributes
| name           | type | description |
|----------------+------+-------------|
| directory_path | str  |             |
|----------------+------+-------------|
*** methods
| name                         | private | parameters | output    |
|------------------------------+---------+------------+-----------|
| walk_directory_picking_files | public  | none       | generator |
| populate                     | public  | none       | none      |
| add_item                     | public  | Item       | none      |
| clean_out_directory_tree     | public  | none       | none      |
|------------------------------+---------+------------+-----------|
** FileWalker
*** attributes
| name  | type | description |
|-------+------+-------------|
| items | list |             |
|-------+------+-------------|
*** methods
| name           | private | parameters | output    |
|----------------+---------+------------+-----------|
| walk_directory | public  | none       | generator |
|----------------+---------+------------+-----------|
** MoveableItems
*** attributes
| name  | type   | description |
|-------+--------+-------------|
| items | list   |             |
|-------+--------+-------------|
*** methods
| name     | private | parameters | output  |
|----------+---------+------------+---------|
| add_item | public  | Item       | boolean |
|----------+---------+------------+---------|
** StagingDirectory
superclass: Batch
*** attributes
| name           | type    | description |
|----------------+---------+-------------|
| ark            | str     |             |
| ead            | str     |             |
| accno          | str     |             |
| data_path      | str     |             |
| admin_path     | str     |             |
| exists_on_disk | boolean |             |
|----------------+---------+-------------|
*** methods
| name                      | private | parameters                                                         | output                        |
|---------------------------+---------+--------------------------------------------------------------------+-------------------------------|
| spawn                     | public  | none                                                               | none                          |
| get_data_path             | public  | none                                                               | str                           |
| set_data_path             | public  | str                                                                | none                          |
| get_admin_path            | public  | none                                                               | str                           |
| set_admin_path            | public  | str                                                                | none                          |
| get_exists_on_disk        | public  | none                                                               | boolean                       |
| set_exists_on_disk        | public  | boolean                                                            | none                          |
| validate                  | public  | none                                                               | (boolean, str, str, str, str) |
| validate_organization     | private | (str, list, list)                                                  | (boolean, dict)               |
| read_fixity_log           | private | str                                                                | dict                          |
| validate_contained_folder | private | str                                                                | (boolean, dict)               |
| audit                     | public  | str                                                                | (boolean, dict)               |
| ingest                    | public  | str, prefix=str, containingFolder=str, rehash=boolean, pattern=str | none                          |
| getImmediateSubDirs       | private | str                                                                | list                          |
| move_files_into_staging   | private | str, str, str, str                                                 | IOData                        |
| hash_files_at_origin      | private | str, str, str, str                                                 | none                          |
| write_fixity_log          | private | str, str, str                                                      | none                          |
|---------------------------+---------+--------------------------------------------------------------------+-------------------------------|
* Node classes
** AccessionItem
superclass: Item
*** attributes
| name               | type | description |
|--------------------+------+-------------|
| root               | str  |             |
| accession          | str  |             |
| canonical_filepath | str  |             |
| destination        |      |             |
|--------------------+------+-------------|
*** methods
| name                                       | private | parameters | output |   |
|--------------------------------------------+---------+------------+--------+---|
| get_root_path                              |         | none       | str    |   |
| set_root_path                              |         | str        | none   |   |
| find_canonical_filepath                    |         | none       | str    |   |
| set_canonical_filepath                     |         | str        | none   |   |
| get_canonical_filepath                     |         | none       | str    |   |
| find_file_accession                        |         | none       | str    |   |
| set_accession                              |         | str        | none   |   |
| get_accession                              |         | none       | str    |   |
| set_destination_path                       |         | str        | none   |   |
| move_into_new_locaiton                     |         | none       | none   |   |
| copy_source_directory_tree_to_destionation |         | none       | none   |   |
| clean_out_source_directory_tree            |         | none       | none   |   |
| set_destionation_ownership                 |         | str,str    | none   |   |
|--------------------------------------------+---------+------------+--------+---|
** Item
*** attributes
| name      | type | description |
|-----------+------+-------------|
| filepath  | str  |             |
| can_read  |      |             |
| file_size | int  |             |
| mimetype  | str  |             |
|-----------+------+-------------|
*** methods
| name                                  | private | parameter          | output                                 |
|---------------------------------------+---------+--------------------+----------------------------------------|
| test_readability                      |         | none               | boolean                                |
| set_readability                       |         | str                | none                                   |
| read_file                             |         | none               | none                                   |
| read_file_binary                      |         | none               | IOData                                 |
| find_md5_hash                         |         | none               | str                                    |
| find_sha256_hash                      |         | none               | str                                    |
| find_hash_of_file                     |         | str, blocksize=int | bool                                   |
| set_md5                               |         | str                | none                                   |
| set_sha256                            |         | str                | none                                   |
| get_md5                               |         | none               | str                                    |
| get_sha256                            |         | none               | str                                    |
| get_file_path                         |         | none               | str                                    |
| set_file_path                         |         | none               | str                                    |
| find_file_name                        |         | none               | str                                    |
| find_file_name_no_extension           |         | none               | str                                    |
| find_file_extension                   |         | none               | str                                    |
| set_file_extension                    |         | str                | none                                   |
| get_file_extension                    |         | none               | str                                    |
| find_file_size                        |         | none               | int                                    |
| set_file_size                         |         | int                | none                                   |
| get_file_size                         |         | str                | int                                    |
| find_file_mime_type_from_extension    |         | none               | str or (boolean,Exception)             |
| find_file_mime_type_from_magic_number |         | none               | str or (boolean,Exception)             |
| set_file_mime_type                    |         | str                | none                                   |
| get_file_mime_type                    |         | none               | str                                    |
| find_technical_metadata               |         | none               | boolean                                |
| find_matching_object_pattern          |         | str                | namedtuple with attributes status,data |
|---------------------------------------+---------+--------------------+----------------------------------------|
** MoveableItem
superclass: Item
*** attributes
| name             | type | description |
|------------------+------+-------------|
| destination      | str  |             |
| root_path        | str  |             |
| destination_root | str  |             |
| filepath         | str  |             |
| can_read         | str  |             |
| sha256           | str  |             |
|------------------+------+-------------|
*** methods
| name                            | private | parmaeter | output                                  |
|---------------------------------+---------+-----------+-----------------------------------------|
| calculate_destionation_location |         | none      | str                                     |
| set_destination_path            |         | str       | none                                    |
| copy_into_new_location          |         | none      | nametuple with attribute status,message |
| copy_source_directory_tree      |         | none      | none                                    |
| set_destination_ownership       |         | str       | (boolean, Exception)                    |
| set_destination_group           |         | str       | (boolean, Exception                     |
|---------------------------------+---------+-----------+-----------------------------------------|
