# py_omdb

Load and inspect optiSLang OMDB files with Python:

```default
from py_omdb import PyOMDB

omdb = PyOMDB("/path/to/my.omdb")

for param_name in omdb.get_parameter_names():
    print(param_name)

for best_design in omdb.get_best_designs():
    print(best_design.get_id())
```

<a id="module-py_omdb"></a>

<a id="py_omdb.AttachedPath"></a>

## *class* py_omdb.AttachedPath

Bases: `instance`

<a id="py_omdb.AttachedPath.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_omdb.AttachedPath.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_omdb.AttachedPath.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_omdb', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <Boost.Python.function object at 0x255ca80>, 'path': <property object>, 'title': <property object>, 'auto_insert_placeholders': <property object>, '_\_annotations_\_': {}})*

<a id="py_omdb.AttachedPath.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_omdb.AttachedPath.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_omdb.AttachedPath.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_omdb.AttachedPath.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_omdb.AttachedPath.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_omdb.AttachedPath.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_omdb.AttachedPath.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_omdb.AttachedPath.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_omdb.AttachedPath.__init__"></a>

#### \_\_init_\_()

<a id="py_omdb.AttachedPath.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_omdb.AttachedPath.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_omdb.AttachedPath.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_omdb.AttachedPath.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_omdb.AttachedPath.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_omdb.AttachedPath.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_omdb.AttachedPath.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_omdb.AttachedPath.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_omdb.AttachedPath.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_omdb.AttachedPath.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_omdb.AttachedPath.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_omdb.AttachedPath.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_omdb.AttachedPath.auto_insert_placeholders"></a>

#### *property* auto_insert_placeholders

Automatically detect the design directory format and replace it by a placeholder.

<a id="py_omdb.AttachedPath.path"></a>

#### *property* path

Path to an external file.

<a id="py_omdb.AttachedPath.title"></a>

#### *property* title

User-defined title.

<a id="py_omdb.PyOMDB"></a>

## *class* py_omdb.PyOMDB

Bases: `instance`

<a id="py_omdb.PyOMDB.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_omdb.PyOMDB.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_omdb.PyOMDB.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_omdb', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 1496, '_\_init_\_': <Boost.Python.function object at 0x255d020>, 'get_parameter_names': <Boost.Python.function object at 0x255d0a0>, 'get_response_names': <Boost.Python.function object at 0x255d120>, 'get_signal_names': <Boost.Python.function object at 0x255d1a0>, 'get_surrogate_info_names': <Boost.Python.function object at 0x255d2a0>, 'extract_important_parameter_name_list': <Boost.Python.function object at 0x255d3a0>, 'get_best_subspaces': <Boost.Python.function object at 0x255d4a0>, 'save_to_file': <Boost.Python.function object at 0x255d520>, 'get_surrogate_info': <Boost.Python.function object at 0x255d620>, 'get_reference_design': <Boost.Python.function object at 0x255d6a0>, 'get_nominal_design': <Boost.Python.function object at 0x255d720>, 'check_consistency': <Boost.Python.function object at 0x255d7a0>, 'get_version': <Boost.Python.function object at 0x255d820>, 'get_version_str': <Boost.Python.function object at 0x255d8a0>, 'get_version_suffix': <Boost.Python.function object at 0x255d920>, 'get_build_date': <Boost.Python.function object at 0x255d9a0>, 'is_design_active': <Boost.Python.function object at 0x255daa0>, 'get_design_duplication': <Boost.Python.function object at 0x255dba0>, 'get_best_designs': <Boost.Python.function object at 0x255dc20>, 'attach_file_path': <Boost.Python.function object at 0x255dd20>, 'remove_file_path': <Boost.Python.function object at 0x255dda0>, 'get_attached_file_paths': <Boost.Python.function object at 0x255de20>, 'clear_meta_data': <Boost.Python.function object at 0x255dea0>, 'parameter_manager': <property object>, 'design_container': <property object>, 'algorithm_info': <property object>, 'criteria': <property object>, 'GetParameterNames': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetResponseNames': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetSurrogateInfoNames': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'ExtractImportantParameterNameList': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetBestSubspaces': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SaveToFile': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetSurrogateInfos': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetReferenceDesign': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetNominalDesign': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'CheckConsistency': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_omdb.PyOMDB.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_omdb.PyOMDB.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_omdb.PyOMDB.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_omdb.PyOMDB.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_omdb.PyOMDB.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_omdb.PyOMDB.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_omdb.PyOMDB.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_omdb.PyOMDB.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_omdb.PyOMDB.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

#### \_\_init_\_(arg2: str)

<a id="py_omdb.PyOMDB.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_omdb.PyOMDB.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_omdb.PyOMDB.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_omdb.PyOMDB.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_omdb.PyOMDB.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_omdb.PyOMDB.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_omdb.PyOMDB.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_omdb.PyOMDB.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_omdb.PyOMDB.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_omdb.PyOMDB.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_omdb.PyOMDB.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_omdb.PyOMDB.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_omdb.PyOMDB.algorithm_info"></a>

#### *property* algorithm_info

Structure providing information about the underlying algorithm that lead to the results.

<a id="py_omdb.PyOMDB.attach_file_path"></a>

#### attach_file_path(file: [AttachedPath](#py_omdb.AttachedPath))

#### attach_file_path((id.UUID)id, file: AttachedPath)

[0] Attach a path to an external file.

[1] Attach a path to an external file by id.

<a id="py_omdb.PyOMDB.check_consistency"></a>

#### check_consistency()

Must be called after changes to OMDB.

<a id="py_omdb.PyOMDB.clear_meta_data"></a>

#### clear_meta_data()

Clear the monitoring meta data.

<a id="py_omdb.PyOMDB.criteria"></a>

#### *property* criteria

Criteria contained in monitoring database

<a id="py_omdb.PyOMDB.design_container"></a>

#### *property* design_container

Design container contained in monitoring database

<a id="py_omdb.PyOMDB.get_attached_file_paths"></a>

#### get_attached_file_paths() → dict

Return a dictionay with ids as keys and attached paths as values.

<a id="py_omdb.PyOMDB.get_build_date"></a>

#### get_build_date() → str

Return the build date of the application this database file has been created with.

<a id="py_omdb.PyOMDB.get_design_duplication"></a>

#### get_design_duplication() → object

#### get_design_duplication() → object

<a id="py_omdb.PyOMDB.get_surrogate_info"></a>

#### get_surrogate_info(, design_set: str]) → [SurrogateInfoContainerList](#py_omdb.SurrogateInfoContainerList)

<a id="py_omdb.PyOMDB.get_version"></a>

#### get_version() → int

Return the version of the application this database file has been created with in the format 0xMMNNPP (MM = major, NN = minor, PP = maintenance).

<a id="py_omdb.PyOMDB.get_version_str"></a>

#### get_version_str() → str

Return the version of the application this database file has been created with.

<a id="py_omdb.PyOMDB.get_version_suffix"></a>

#### get_version_suffix() → str

Return the version suffix of the application this database file has been created with.

<a id="py_omdb.PyOMDB.is_design_active"></a>

#### is_design_active() → bool

#### is_design_active() → bool

[0] Returns whether a design is active.

[1] Returns whether a design is active.

<a id="py_omdb.PyOMDB.parameter_manager"></a>

#### *property* parameter_manager

Parameter manager contained in monitoring database

<a id="py_omdb.PyOMDB.remove_file_path"></a>

#### remove_file_path()

Remove attached file path by id.

<a id="py_omdb.PyOMDB.save_to_file"></a>

#### save_to_file()

<a id="py_omdb.PySurrogateInfo"></a>

## *class* py_omdb.PySurrogateInfo

Bases: `instance`

<a id="py_omdb.PySurrogateInfo.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_omdb.PySurrogateInfo.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_omdb.PySurrogateInfo.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_omdb', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, 'get_important_parameter_names': <Boost.Python.function object at 0x2560c60>, 'get_params_sorted_by_cop': <Boost.Python.function object at 0x2560cc0>, 'has_cop': <Boost.Python.function object at 0x2560d20>, 'get_cop': <Boost.Python.function object at 0x2560d80>, 'has_single_cop': <Boost.Python.function object at 0x2560de0>, 'get_single_cop': <Boost.Python.function object at 0x2560e40>, 'get_name': <Boost.Python.function object at 0x2560ea0>, 'get_testing_type': <Boost.Python.function object at 0x2560f20>, 'get_response_component_name': <Boost.Python.function object at 0x2560fa0>, 'is_response_scalar': <Boost.Python.function object at 0x255c230>, 'is_response_signal': <Boost.Python.function object at 0x255c2b0>, 'is_response_field': <Boost.Python.function object at 0x255c330>, 'is_response_classification': <Boost.Python.function object at 0x255c3b0>, 'GetImportantParameterNames': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetParamsSortedByCoP': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'HasCoP': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetCoP': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'HasSingleCoP': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetSingleCoP': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetName': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetTestingType': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsResponseScalar': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsResponseSignal': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsResponseField': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsResponseClassification': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_omdb.PySurrogateInfo.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_omdb.PySurrogateInfo.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_omdb.PySurrogateInfo.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_omdb.PySurrogateInfo.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_omdb.PySurrogateInfo.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_omdb.PySurrogateInfo.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_omdb.PySurrogateInfo.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_omdb.PySurrogateInfo.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_omdb.PySurrogateInfo.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_omdb.PySurrogateInfo.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_omdb.PySurrogateInfo.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_omdb.PySurrogateInfo.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_omdb.PySurrogateInfo.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_omdb.PySurrogateInfo.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_omdb.PySurrogateInfo.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_omdb.PySurrogateInfo.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_omdb.PySurrogateInfo.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_omdb.PySurrogateInfo.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_omdb.PySurrogateInfo.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_omdb.PySurrogateInfo.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_omdb.PySurrogateInfo.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_omdb.PySurrogateInfo.get_cop"></a>

#### get_cop() → float

<a id="py_omdb.PySurrogateInfo.get_name"></a>

#### get_name() → str

<a id="py_omdb.PySurrogateInfo.get_response_component_name"></a>

#### get_response_component_name() → str

<a id="py_omdb.PySurrogateInfo.get_single_cop"></a>

#### get_single_cop(parameter_name: str) → float

<a id="py_omdb.PySurrogateInfo.get_testing_type"></a>

#### get_testing_type() → [TestingType](#py_omdb.TestingType)

<a id="py_omdb.PySurrogateInfo.has_cop"></a>

#### has_cop() → bool

<a id="py_omdb.PySurrogateInfo.has_single_cop"></a>

#### has_single_cop(parameter_name: str) → bool

<a id="py_omdb.PySurrogateInfo.is_response_classification"></a>

#### is_response_classification() → bool

<a id="py_omdb.PySurrogateInfo.is_response_field"></a>

#### is_response_field() → bool

<a id="py_omdb.PySurrogateInfo.is_response_scalar"></a>

#### is_response_scalar() → bool

<a id="py_omdb.PySurrogateInfo.is_response_signal"></a>

#### is_response_signal() → bool

<a id="py_omdb.SurrogateInfoContainerList"></a>

## *class* py_omdb.SurrogateInfoContainerList

Bases: `instance`

<a id="py_omdb.SurrogateInfoContainerList.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_omdb.SurrogateInfoContainerList.__contains__"></a>

#### \_\_contains_\_(arg2: object) → bool

<a id="py_omdb.SurrogateInfoContainerList.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_omdb.SurrogateInfoContainerList.__delitem__"></a>

#### \_\_delitem_\_(arg2: object)

<a id="py_omdb.SurrogateInfoContainerList.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_omdb', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, '_\_len_\_': <Boost.Python.function object at 0x255c550>, '_\_setitem_\_': <Boost.Python.function object at 0x255c5d0>, '_\_delitem_\_': <Boost.Python.function object at 0x255c650>, '_\_getitem_\_': <Boost.Python.function object at 0x255c6d0>, '_\_contains_\_': <Boost.Python.function object at 0x255c750>, '_\_iter_\_': <Boost.Python.function object at 0x255c7e0>, 'append': <Boost.Python.function object at 0x255c860>, 'extend': <Boost.Python.function object at 0x255c8e0>, '_\_annotations_\_': {}})*

<a id="py_omdb.SurrogateInfoContainerList.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_omdb.SurrogateInfoContainerList.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_omdb.SurrogateInfoContainerList.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_omdb.SurrogateInfoContainerList.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_omdb.SurrogateInfoContainerList.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_omdb.SurrogateInfoContainerList.__getitem__"></a>

#### \_\_getitem_\_(arg2: object) → object

<a id="py_omdb.SurrogateInfoContainerList.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_omdb.SurrogateInfoContainerList.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_omdb.SurrogateInfoContainerList.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_omdb.SurrogateInfoContainerList.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_omdb.SurrogateInfoContainerList.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_omdb.SurrogateInfoContainerList.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_omdb.SurrogateInfoContainerList.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_omdb.SurrogateInfoContainerList.__len__"></a>

#### \_\_len_\_() → int

<a id="py_omdb.SurrogateInfoContainerList.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_omdb.SurrogateInfoContainerList.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_omdb.SurrogateInfoContainerList.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_omdb.SurrogateInfoContainerList.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_omdb.SurrogateInfoContainerList.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_omdb.SurrogateInfoContainerList.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_omdb.SurrogateInfoContainerList.__setitem__"></a>

#### \_\_setitem_\_(arg2: object, arg3: object)

<a id="py_omdb.SurrogateInfoContainerList.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_omdb.SurrogateInfoContainerList.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_omdb.SurrogateInfoContainerList.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_omdb.SurrogateInfoContainerList.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_omdb.SurrogateInfoContainerList.append"></a>

#### append(arg2: object)

<a id="py_omdb.SurrogateInfoContainerList.extend"></a>

#### extend(arg2: object)

<a id="py_omdb.TestingType"></a>

## *class* py_omdb.TestingType

Bases: `enum`

**Enumeration**

<a id="py_omdb.TestingType.CROSSVALIDATION"></a>

#### CROSSVALIDATION *= py_omdb.TestingType.CROSSVALIDATION*

<a id="py_omdb.TestingType.LEAVEONEOUT"></a>

#### LEAVEONEOUT *= py_omdb.TestingType.LEAVEONEOUT*

<a id="py_omdb.TestingType.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_omdb.TestingType.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_omdb.TestingType.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_omdb.TestingType.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_omdb.TestingType.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_omdb.TestingType.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_omdb.TestingType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_omdb.TestingType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_omdb.TestingType.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_omdb.TestingType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_omdb.TestingType.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_omdb.TestingType.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_omdb.TestingType.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_omdb.TestingType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_omdb.TestingType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_omdb.TestingType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_omdb.TestingType.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_omdb.TestingType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_omdb.TestingType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_omdb.TestingType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_omdb.TestingType.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_omdb.TestingType.__init__"></a>

#### \_\_init_\_()

<a id="py_omdb.TestingType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_omdb.TestingType.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_omdb.TestingType.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_omdb.TestingType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_omdb.TestingType.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_omdb.TestingType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_omdb.TestingType.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_omdb.TestingType.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_omdb.TestingType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_omdb.TestingType.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_omdb.TestingType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_omdb.TestingType.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_omdb.TestingType.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_omdb.TestingType.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_omdb.TestingType.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_omdb.TestingType.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_omdb.TestingType.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_omdb.TestingType.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_omdb.TestingType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_omdb.TestingType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_omdb.TestingType.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_omdb.TestingType.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_omdb.TestingType.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_omdb.TestingType.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_omdb.TestingType.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_omdb.TestingType.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_omdb.TestingType.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_omdb.TestingType.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_omdb.TestingType.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_omdb.TestingType.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_omdb.TestingType.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_omdb.TestingType.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_omdb.TestingType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_omdb.TestingType.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_omdb.TestingType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_omdb.TestingType.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_omdb.TestingType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_omdb.TestingType.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_omdb.TestingType.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_omdb.TestingType.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_omdb.TestingType.as_integer_ratio"></a>

#### as_integer_ratio()

Return a pair of integers, whose ratio is equal to the original int.

The ratio is in lowest terms and has a positive denominator.

```pycon
>>> (10).as_integer_ratio()
(10, 1)
>>> (-10).as_integer_ratio()
(-10, 1)
>>> (0).as_integer_ratio()
(0, 1)
```

<a id="py_omdb.TestingType.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_omdb.TestingType.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_omdb.TestingType.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_omdb.TestingType.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_omdb.TestingType.from_bytes"></a>

#### from_bytes(byteorder='big', \*, signed=False)

Return the integer represented by the given array of bytes.

bytes
: Holds the array of bytes to convert.  The argument must either
  support the buffer protocol or be an iterable object producing
  bytes.  Bytes and bytearray are examples of built-in objects that
  support the buffer protocol.

byteorder
: The byte order used to represent the integer.  If byteorder is
  ‘big’, the most significant byte is at the beginning of the byte
  array.  If byteorder is ‘little’, the most significant byte is at
  the end of the byte array.  To request the native byte order of
  the host system, use sys.byteorder as the byte order value.
  Default is to use ‘big’.

signed
: Indicates whether two’s complement is used to represent the
  integer.

<a id="py_omdb.TestingType.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_omdb.TestingType.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_omdb.TestingType.name"></a>

#### name

<a id="py_omdb.TestingType.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_omdb.TestingType.real"></a>

#### real

the real part of a complex number

<a id="py_omdb.TestingType.to_bytes"></a>

#### to_bytes(length=1, byteorder='big', \*, signed=False)

Return an array of bytes representing an integer.

length
: Length of bytes object to use.  An OverflowError is raised if
  the integer is not representable with the given number of bytes.
  Default is length 1.

byteorder
: The byte order used to represent the integer.  If byteorder is
  ‘big’, the most significant byte is at the beginning of the byte
  array.  If byteorder is ‘little’, the most significant byte is at
  the end of the byte array.  To request the native byte order of
  the host system, use sys.byteorder as the byte order value.
  Default is to use ‘big’.

signed
: Determines whether two’s complement is used to represent the
  integer.  If signed is False and a negative integer is given,
  an OverflowError is raised.

<a id="py_omdb.write_cop_matrix_to_file"></a>

## py_omdb.write_cop_matrix_to_file(omdb: PyOMDB, (stdcpp_python_export.Path)file)

Write COP matrix from omdb to file.
