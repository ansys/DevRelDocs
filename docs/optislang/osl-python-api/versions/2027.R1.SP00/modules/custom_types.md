# custom_types

<a id="custom_types.HidSpecificInputData"></a>

## *class* custom_types.HidSpecificInputData

Bases: `instance`

An aggregate of input arguments per hid.

<a id="custom_types.HidSpecificInputData.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.HidSpecificInputData.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.HidSpecificInputData.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'An aggregate of input arguments per hid.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 368, '_\_init_\_': <Boost.Python.function object at 0x27ab180>, 'osl_variables': <property object>, 'working_dir_hierarchy': <property object>, 'input_slot_values': <property object>, 'hid': <property object>, 'working_directory': <property object>, 'input_file': <property object>, 'reference_file': <property object>, 'reference_file_is_relative_to_working_directory': <property object>, 'input_file_encoding': <property object>, 'reference_file_encoding': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.HidSpecificInputData.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.HidSpecificInputData.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.HidSpecificInputData.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.HidSpecificInputData.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.HidSpecificInputData.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.HidSpecificInputData.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.HidSpecificInputData.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.HidSpecificInputData.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.HidSpecificInputData.__init__"></a>

#### \_\_init_\_()

<a id="custom_types.HidSpecificInputData.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.HidSpecificInputData.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.HidSpecificInputData.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.HidSpecificInputData.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.HidSpecificInputData.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.HidSpecificInputData.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.HidSpecificInputData.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.HidSpecificInputData.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.HidSpecificInputData.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.HidSpecificInputData.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.HidSpecificInputData.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.HidSpecificInputData.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.HidSpecificInputData.hid"></a>

#### *property* hid

Hierarchical  ID of a design variation, for example, [0.99.4]

<a id="custom_types.HidSpecificInputData.input_file"></a>

#### *property* input_file

Input file.

<a id="custom_types.HidSpecificInputData.input_file_encoding"></a>

#### *property* input_file_encoding

Input file encoding.

<a id="custom_types.HidSpecificInputData.input_slot_values"></a>

#### *property* input_slot_values

A dict where slot names are keys and items are the slot values.

<a id="custom_types.HidSpecificInputData.osl_variables"></a>

#### *property* osl_variables

A dict where the keys are optiSLang application specific variables names and items their respective values.

<a id="custom_types.HidSpecificInputData.reference_file"></a>

#### *property* reference_file

Reference file.

<a id="custom_types.HidSpecificInputData.reference_file_encoding"></a>

#### *property* reference_file_encoding

Reference file encoding.

<a id="custom_types.HidSpecificInputData.reference_file_is_relative_to_working_directory"></a>

#### *property* reference_file_is_relative_to_working_directory

Whether “reference_file” is specified relative to working directory.

<a id="custom_types.HidSpecificInputData.working_dir_hierarchy"></a>

#### *property* working_dir_hierarchy

The nodes working directory hierarchy.

<a id="custom_types.HidSpecificInputData.working_directory"></a>

#### *property* working_directory

String. The nodes working directory.

<a id="custom_types.HidSpecificInputDataIntegrations"></a>

## *class* custom_types.HidSpecificInputDataIntegrations

Bases: [`HidSpecificInputData`](#custom_types.HidSpecificInputData)

<a id="custom_types.HidSpecificInputDataIntegrations.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.HidSpecificInputDataIntegrations.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.HidSpecificInputDataIntegrations.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 576, '_\_init_\_': <Boost.Python.function object at 0x27ab920>, 'parameter_values': <property object>, 'reference_file_path': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.HidSpecificInputDataIntegrations.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.HidSpecificInputDataIntegrations.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.HidSpecificInputDataIntegrations.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.HidSpecificInputDataIntegrations.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.HidSpecificInputDataIntegrations.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.HidSpecificInputDataIntegrations.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.HidSpecificInputDataIntegrations.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.HidSpecificInputDataIntegrations.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.HidSpecificInputDataIntegrations.__init__"></a>

#### \_\_init_\_()

<a id="custom_types.HidSpecificInputDataIntegrations.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.HidSpecificInputDataIntegrations.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.HidSpecificInputDataIntegrations.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.HidSpecificInputDataIntegrations.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.HidSpecificInputDataIntegrations.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.HidSpecificInputDataIntegrations.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.HidSpecificInputDataIntegrations.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.HidSpecificInputDataIntegrations.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.HidSpecificInputDataIntegrations.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.HidSpecificInputDataIntegrations.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.HidSpecificInputDataIntegrations.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.HidSpecificInputDataIntegrations.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.HidSpecificInputDataIntegrations.hid"></a>

#### *property* hid

Hierarchical  ID of a design variation, for example, [0.99.4]

<a id="custom_types.HidSpecificInputDataIntegrations.input_file"></a>

#### *property* input_file

Input file.

<a id="custom_types.HidSpecificInputDataIntegrations.input_file_encoding"></a>

#### *property* input_file_encoding

Input file encoding.

<a id="custom_types.HidSpecificInputDataIntegrations.input_slot_values"></a>

#### *property* input_slot_values

A dict where slot names are keys and items are the slot values.

<a id="custom_types.HidSpecificInputDataIntegrations.osl_variables"></a>

#### *property* osl_variables

A dict where the keys are optiSLang application specific variables names and items their respective values.

<a id="custom_types.HidSpecificInputDataIntegrations.parameter_values"></a>

#### *property* parameter_values

Parameter values of a specific HId.

<a id="custom_types.HidSpecificInputDataIntegrations.reference_file"></a>

#### *property* reference_file

Reference file.

<a id="custom_types.HidSpecificInputDataIntegrations.reference_file_encoding"></a>

#### *property* reference_file_encoding

Reference file encoding.

<a id="custom_types.HidSpecificInputDataIntegrations.reference_file_is_relative_to_working_directory"></a>

#### *property* reference_file_is_relative_to_working_directory

Whether “reference_file” is specified relative to working directory.

<a id="custom_types.HidSpecificInputDataIntegrations.reference_file_path"></a>

#### *property* reference_file_path

RelativeSplittedPath to the reference file.

<a id="custom_types.HidSpecificInputDataIntegrations.working_dir_hierarchy"></a>

#### *property* working_dir_hierarchy

The nodes working directory hierarchy.

<a id="custom_types.HidSpecificInputDataIntegrations.working_directory"></a>

#### *property* working_directory

String. The nodes working directory.

<a id="custom_types.HidSpecificOutputData"></a>

## *class* custom_types.HidSpecificOutputData

Bases: `instance`

An aggregate of output arguments per hid.

<a id="custom_types.HidSpecificOutputData.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.HidSpecificOutputData.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.HidSpecificOutputData.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'An aggregate of output arguments per hid.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 128, '_\_init_\_': <Boost.Python.function object at 0x27ac360>, 'status': <property object>, 'output_slot_values': <property object>, 'hid': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.HidSpecificOutputData.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.HidSpecificOutputData.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.HidSpecificOutputData.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.HidSpecificOutputData.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.HidSpecificOutputData.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.HidSpecificOutputData.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.HidSpecificOutputData.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.HidSpecificOutputData.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.HidSpecificOutputData.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

#### \_\_init_\_((id.HID)arg2, arg3: RunStatus)

#### \_\_init_\_(arg2: [HidSpecificInputData](#custom_types.HidSpecificInputData))

#### \_\_init_\_(arg2: [HidSpecificInputData](#custom_types.HidSpecificInputData), arg3: [RunStatus](#custom_types.RunStatus))

#### \_\_init_\_((id.HID)hid, run_status: RunStatus, output_slot_values: dict) → object

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData), run_status: [RunStatus](#custom_types.RunStatus), output_slot_values: dict) → object

[5] Create a HidSpecificOutputData instance.

[6] Create a HidSpecificOutputData instance.

<a id="custom_types.HidSpecificOutputData.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.HidSpecificOutputData.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.HidSpecificOutputData.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.HidSpecificOutputData.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.HidSpecificOutputData.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.HidSpecificOutputData.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.HidSpecificOutputData.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.HidSpecificOutputData.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.HidSpecificOutputData.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.HidSpecificOutputData.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.HidSpecificOutputData.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.HidSpecificOutputData.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.HidSpecificOutputData.hid"></a>

#### *property* hid

Hierarchical  ID of a design variation, for example, [0.99.4]

<a id="custom_types.HidSpecificOutputData.output_slot_values"></a>

#### *property* output_slot_values

A dict where keys are the output slot names and items are the output slot values.

<a id="custom_types.HidSpecificOutputData.status"></a>

#### *property* status

RunStatus object.

<a id="custom_types.HidSpecificOutputDataIntegrations"></a>

## *class* custom_types.HidSpecificOutputDataIntegrations

Bases: [`HidSpecificOutputData`](#custom_types.HidSpecificOutputData)

An aggregate of output arguments per hid. Specialization for integration node.

<a id="custom_types.HidSpecificOutputDataIntegrations.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.HidSpecificOutputDataIntegrations.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.HidSpecificOutputDataIntegrations.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'An aggregate of output arguments per hid. Specialization for integration node.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 312, '_\_init_\_': <Boost.Python.function object at 0x27b1780>, 'responses': <property object>, 'adapted_parameter_values': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.HidSpecificOutputDataIntegrations.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.HidSpecificOutputDataIntegrations.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.HidSpecificOutputDataIntegrations.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.HidSpecificOutputDataIntegrations.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.HidSpecificOutputDataIntegrations.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.HidSpecificOutputDataIntegrations.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.HidSpecificOutputDataIntegrations.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.HidSpecificOutputDataIntegrations.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.HidSpecificOutputDataIntegrations.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

#### \_\_init_\_((id.HID)hid, run_status: RunStatus)

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData))

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData), run_status: [RunStatus](#custom_types.RunStatus))

#### \_\_init_\_((id.HID)hid, run_status: RunStatus, output_slot_values: dict) → object

#### \_\_init_\_((id.HID)hid, run_status: RunStatus, output_slot_values: dict, (py_os_design.PyOSDesignPoint)response_values) → object

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData), run_status: [RunStatus](#custom_types.RunStatus), output_slot_values: dict) → object

#### \_\_init_\_(input_data: HidSpecificInputData, run_status: RunStatus, output_slot_values: dict, (py_os_design.PyOSDesignPoint)response_values) → object

[1] Create a HidSpecificOutputDataIntegrations instance.

[2] Create a HidSpecificOutputDataIntegrations instance.

[3] Create a HidSpecificOutputDataIntegrations instance.

[4] Create a HidSpecificOutputDataIntegrations instance.

[5] Create a HidSpecificOutputDataIntegrations instance.

[6] Create a HidSpecificOutputDataIntegrations instance.

[7] Create a HidSpecificOutputDataIntegrations instance.

[8] Create a HidSpecificOutputDataIntegrations instance.

<a id="custom_types.HidSpecificOutputDataIntegrations.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.HidSpecificOutputDataIntegrations.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.HidSpecificOutputDataIntegrations.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.HidSpecificOutputDataIntegrations.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.HidSpecificOutputDataIntegrations.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.HidSpecificOutputDataIntegrations.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.HidSpecificOutputDataIntegrations.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.HidSpecificOutputDataIntegrations.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.HidSpecificOutputDataIntegrations.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.HidSpecificOutputDataIntegrations.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.HidSpecificOutputDataIntegrations.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.HidSpecificOutputDataIntegrations.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.HidSpecificOutputDataIntegrations.adapted_parameter_values"></a>

#### *property* adapted_parameter_values

Adapted parameter values of a specific HId.

<a id="custom_types.HidSpecificOutputDataIntegrations.hid"></a>

#### *property* hid

Hierarchical  ID of a design variation, for example, [0.99.4]

<a id="custom_types.HidSpecificOutputDataIntegrations.output_slot_values"></a>

#### *property* output_slot_values

A dict where keys are the output slot names and items are the output slot values.

<a id="custom_types.HidSpecificOutputDataIntegrations.responses"></a>

#### *property* responses

Response values of a specific HId.

<a id="custom_types.HidSpecificOutputDataIntegrations.status"></a>

#### *property* status

RunStatus object.

<a id="custom_types.HidSpecificOutputDataMop"></a>

## *class* custom_types.HidSpecificOutputDataMop

Bases: [`HidSpecificOutputData`](#custom_types.HidSpecificOutputData)

An aggregate of output arguments per hid. Specialization for MOP node.

<a id="custom_types.HidSpecificOutputDataMop.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.HidSpecificOutputDataMop.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.HidSpecificOutputDataMop.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'An aggregate of output arguments per hid. Specialization for MOP node.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 208, '_\_init_\_': <Boost.Python.function object at 0x27b4340>, 'resulting_parameter_manager': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.HidSpecificOutputDataMop.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.HidSpecificOutputDataMop.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.HidSpecificOutputDataMop.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.HidSpecificOutputDataMop.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.HidSpecificOutputDataMop.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.HidSpecificOutputDataMop.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.HidSpecificOutputDataMop.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.HidSpecificOutputDataMop.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.HidSpecificOutputDataMop.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

#### \_\_init_\_((id.HID)hid, run_status: RunStatus)

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData))

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData), run_status: [RunStatus](#custom_types.RunStatus))

#### \_\_init_\_((id.HID)hid, run_status: RunStatus, output_slot_values: dict) → object

#### \_\_init_\_((id.HID)hid, run_status: RunStatus, output_slot_values: dict, (py_os_parameter.PyParameterManager)resulting_parameter_manager) → object

#### \_\_init_\_(input_data: [HidSpecificInputData](#custom_types.HidSpecificInputData), run_status: [RunStatus](#custom_types.RunStatus), output_slot_values: dict) → object

#### \_\_init_\_(input_data: HidSpecificInputData, run_status: RunStatus, output_slot_values: dict, (py_os_parameter.PyParameterManager)resulting_parameter_manager) → object

[1] Create a HidSpecificOutputDataMop instance.

[2] Create a HidSpecificOutputDataMop instance.

[3] Create a HidSpecificOutputDataMop instance.

[4] Create a HidSpecificOutputDataMop instance.

[5] Create a HidSpecificOutputDataMop instance.

[6] Create a HidSpecificOutputDataMop instance.

[7] Create a HidSpecificOutputDataMop instance.

[8] Create a HidSpecificOutputDataMop instance.

<a id="custom_types.HidSpecificOutputDataMop.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.HidSpecificOutputDataMop.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.HidSpecificOutputDataMop.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.HidSpecificOutputDataMop.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.HidSpecificOutputDataMop.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.HidSpecificOutputDataMop.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.HidSpecificOutputDataMop.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.HidSpecificOutputDataMop.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.HidSpecificOutputDataMop.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.HidSpecificOutputDataMop.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.HidSpecificOutputDataMop.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.HidSpecificOutputDataMop.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.HidSpecificOutputDataMop.hid"></a>

#### *property* hid

Hierarchical  ID of a design variation, for example, [0.99.4]

<a id="custom_types.HidSpecificOutputDataMop.output_slot_values"></a>

#### *property* output_slot_values

A dict where keys are the output slot names and items are the output slot values.

<a id="custom_types.HidSpecificOutputDataMop.resulting_parameter_manager"></a>

#### *property* resulting_parameter_manager

A class for managing parameters.

<a id="custom_types.HidSpecificOutputDataMop.status"></a>

#### *property* status

RunStatus object.

<a id="custom_types.InputDefinition"></a>

## *class* custom_types.InputDefinition

Bases: [`ValueDefinition`](#custom_types.ValueDefinition)

Defining the inputs.

<a id="custom_types.InputDefinition.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.InputDefinition.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.InputDefinition.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'Defining the inputs.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 304, '_\_init_\_': <Boost.Python.function object at 0x27b2b50>, 'lower_bound': <property object>, 'upper_bound': <property object>, 'discrete_states': <property object>, 'random_variable_type': <property object>, 'mean': <property object>, 'standard_deviation': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.InputDefinition.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.InputDefinition.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.InputDefinition.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.InputDefinition.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.InputDefinition.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.InputDefinition.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.InputDefinition.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.InputDefinition.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.InputDefinition.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: str, (py_os_design.PyOSDesignEntry)arg3)

<a id="custom_types.InputDefinition.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.InputDefinition.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.InputDefinition.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.InputDefinition.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.InputDefinition.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.InputDefinition.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.InputDefinition.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.InputDefinition.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.InputDefinition.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.InputDefinition.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.InputDefinition.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.InputDefinition.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.InputDefinition.additional_data"></a>

#### *property* additional_data

Extend the list view of detected inputs and outputs by additional columns                                                                                   where “key” is the column headers and “item” is the corresponding field value.                                                                                   A tree structure for grouping the data can be build here as well:                                                                                   Providing “”entry_n” : “ANodeLabel””, where n can be 1-9, the current ValueDefinition is                                                                                   assigned to the specified group.

<a id="custom_types.InputDefinition.discrete_states"></a>

#### *property* discrete_states

None or a list of design entries.

<a id="custom_types.InputDefinition.lower_bound"></a>

#### *property* lower_bound

The lower bound or None.

<a id="custom_types.InputDefinition.mean"></a>

#### *property* mean

The value’s mean or None.

<a id="custom_types.InputDefinition.name"></a>

#### *property* name

None( (custom_types.ValueDefinition)arg1) -> str :

> C++ signature :
> : std::_\_cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> > {lvalue} None(dynardo::integration::ValueDefinition {lvalue})

<a id="custom_types.InputDefinition.random_variable_type"></a>

#### *property* random_variable_type

The random variable’s type or None.

<a id="custom_types.InputDefinition.standard_deviation"></a>

#### *property* standard_deviation

The standard deviation or None.

<a id="custom_types.InputDefinition.upper_bound"></a>

#### *property* upper_bound

The upper bound or None.

<a id="custom_types.InputDefinition.value"></a>

#### *property* value

None( (custom_types.ValueDefinition)arg1) -> py_os_design.PyOSDesignEntry :

> C++ signature :
> : dynardo::CDesignEntry {lvalue} None(dynardo::integration::ValueDefinition {lvalue})

<a id="custom_types.OutputDefinition"></a>

## *class* custom_types.OutputDefinition

Bases: [`ValueDefinition`](#custom_types.ValueDefinition)

Defining the outputs.

<a id="custom_types.OutputDefinition.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.OutputDefinition.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.OutputDefinition.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'Defining the outputs.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 200, '_\_init_\_': <Boost.Python.function object at 0x27b38b0>, '_\_annotations_\_': {}})*

<a id="custom_types.OutputDefinition.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.OutputDefinition.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.OutputDefinition.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.OutputDefinition.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.OutputDefinition.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.OutputDefinition.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.OutputDefinition.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.OutputDefinition.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.OutputDefinition.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: str)

#### \_\_init_\_(arg2: str, (py_os_design.PyOSDesignEntry)arg3)

<a id="custom_types.OutputDefinition.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.OutputDefinition.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.OutputDefinition.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.OutputDefinition.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.OutputDefinition.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.OutputDefinition.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.OutputDefinition.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.OutputDefinition.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.OutputDefinition.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.OutputDefinition.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.OutputDefinition.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.OutputDefinition.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.OutputDefinition.additional_data"></a>

#### *property* additional_data

Extend the list view of detected inputs and outputs by additional columns                                                                                   where “key” is the column headers and “item” is the corresponding field value.                                                                                   A tree structure for grouping the data can be build here as well:                                                                                   Providing “”entry_n” : “ANodeLabel””, where n can be 1-9, the current ValueDefinition is                                                                                   assigned to the specified group.

<a id="custom_types.OutputDefinition.name"></a>

#### *property* name

None( (custom_types.ValueDefinition)arg1) -> str :

> C++ signature :
> : std::_\_cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> > {lvalue} None(dynardo::integration::ValueDefinition {lvalue})

<a id="custom_types.OutputDefinition.value"></a>

#### *property* value

None( (custom_types.ValueDefinition)arg1) -> py_os_design.PyOSDesignEntry :

> C++ signature :
> : dynardo::CDesignEntry {lvalue} None(dynardo::integration::ValueDefinition {lvalue})

<a id="custom_types.RunStatus"></a>

## *class* custom_types.RunStatus

Bases: `instance`

An object for documenting success and loggin purpose.

<a id="custom_types.RunStatus.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.RunStatus.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.RunStatus.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'An object for documenting success and loggin purpose.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 64, '_\_init_\_': <Boost.Python.function object at 0x27abcc0>, 'success': <property object>, 'message': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.RunStatus.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.RunStatus.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.RunStatus.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.RunStatus.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.RunStatus.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.RunStatus.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.RunStatus.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.RunStatus.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.RunStatus.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: bool)

#### \_\_init_\_(arg2: bool, arg3: str)

<a id="custom_types.RunStatus.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.RunStatus.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.RunStatus.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.RunStatus.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.RunStatus.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.RunStatus.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.RunStatus.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.RunStatus.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.RunStatus.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.RunStatus.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.RunStatus.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.RunStatus.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.RunStatus.message"></a>

#### *property* message

Message for logging purpose.

<a id="custom_types.RunStatus.success"></a>

#### *property* success

Flag for documenting success.

<a id="custom_types.ValueDefinition"></a>

## *class* custom_types.ValueDefinition

Bases: `instance`

Common base for InputValueDefintion and OutputDefinition

<a id="custom_types.ValueDefinition.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="custom_types.ValueDefinition.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="custom_types.ValueDefinition.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'custom_types', '_\_doc_\_': 'Common base for InputValueDefintion and OutputDefinition', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, 'name': <property object>, 'value': <property object>, 'additional_data': <property object>, '_\_annotations_\_': {}})*

<a id="custom_types.ValueDefinition.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="custom_types.ValueDefinition.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="custom_types.ValueDefinition.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="custom_types.ValueDefinition.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="custom_types.ValueDefinition.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="custom_types.ValueDefinition.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="custom_types.ValueDefinition.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="custom_types.ValueDefinition.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="custom_types.ValueDefinition.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="custom_types.ValueDefinition.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="custom_types.ValueDefinition.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="custom_types.ValueDefinition.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="custom_types.ValueDefinition.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="custom_types.ValueDefinition.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="custom_types.ValueDefinition.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="custom_types.ValueDefinition.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="custom_types.ValueDefinition.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="custom_types.ValueDefinition.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="custom_types.ValueDefinition.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="custom_types.ValueDefinition.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="custom_types.ValueDefinition.__weakref__"></a>

#### \_\_weakref_\_

<a id="custom_types.ValueDefinition.additional_data"></a>

#### *property* additional_data

Extend the list view of detected inputs and outputs by additional columns                                                                                   where “key” is the column headers and “item” is the corresponding field value.                                                                                   A tree structure for grouping the data can be build here as well:                                                                                   Providing “”entry_n” : “ANodeLabel””, where n can be 1-9, the current ValueDefinition is                                                                                   assigned to the specified group.

<a id="custom_types.ValueDefinition.name"></a>

#### *property* name

None( (custom_types.ValueDefinition)arg1) -> str :

> C++ signature :
> : std::_\_cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t> > {lvalue} None(dynardo::integration::ValueDefinition {lvalue})

<a id="custom_types.ValueDefinition.value"></a>

#### *property* value

None( (custom_types.ValueDefinition)arg1) -> py_os_design.PyOSDesignEntry :

> C++ signature :
> : dynardo::CDesignEntry {lvalue} None(dynardo::integration::ValueDefinition {lvalue})
