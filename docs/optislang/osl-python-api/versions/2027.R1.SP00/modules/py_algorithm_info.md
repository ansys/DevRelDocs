# py_algorithm_info

<a id="py_algorithm_info.AlgorithmInfo"></a>

## *class* py_algorithm_info.AlgorithmInfo

Bases: `instance`

<a id="py_algorithm_info.AlgorithmInfo.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_algorithm_info.AlgorithmInfo.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_algorithm_info.AlgorithmInfo.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_algorithm_info', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2790510>, 'get_seed_value': <Boost.Python.function object at 0x2790590>, 'is_deterministic_sampling': <Boost.Python.function object at 0x2790610>, 'is_stochastic_sampling': <Boost.Python.function object at 0x2790690>, 'get_type': <Boost.Python.function object at 0x2790710>, 'is_sensitivity_info': <Boost.Python.function object at 0x2790790>, 'is_optimization_info': <Boost.Python.function object at 0x2790810>, 'is_robustness_info': <Boost.Python.function object at 0x2790890>, 'is_reliability_info': <Boost.Python.function object at 0x2790910>, 'is_mop_info': <Boost.Python.function object at 0x2790990>, 'is_only_mop_info': <Boost.Python.function object at 0x2790a10>, 'get_mop_info': <Boost.Python.function object at 0x2790a90>, 'is_adaptive_mop_info': <Boost.Python.function object at 0x2790b10>, 'is_mop3_info': <Boost.Python.function object at 0x2790b90>, 'is_only_mop3_info': <Boost.Python.function object at 0x2790c10>, 'get_mop3_info': <Boost.Python.function object at 0x2790c90>, 'is_dual_mop_info': <Boost.Python.function object at 0x2790d10>, 'set_algo_info_type': <Boost.Python.function object at 0x2790d90>, 'add_detailed_info': <Boost.Python.function object at 0x2790e10>, 'has_best_design_infos': <Boost.Python.function object at 0x2790e90>, 'add_signal_info': <Boost.Python.function object at 0x2790f10>, 'add_signal_info_y_data': <Boost.Python.function object at 0x2790f90>, 'clear_signal_info': <Boost.Python.function object at 0x2791010>, 'get_signal_info_signal_names': <Boost.Python.function object at 0x2791090>, 'get_signal_info_channel_names': <Boost.Python.function object at 0x2791110>, 'get_signal_info_data_names': <Boost.Python.function object at 0x2791190>, 'IsMOPInfo': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetMOPInfo': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_algorithm_info.AlgorithmInfo.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_algorithm_info.AlgorithmInfo.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_algorithm_info.AlgorithmInfo.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_algorithm_info.AlgorithmInfo.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_algorithm_info.AlgorithmInfo.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_algorithm_info.AlgorithmInfo.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_algorithm_info.AlgorithmInfo.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_algorithm_info.AlgorithmInfo.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_algorithm_info.AlgorithmInfo.__init__"></a>

#### \_\_init_\_()

<a id="py_algorithm_info.AlgorithmInfo.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_algorithm_info.AlgorithmInfo.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_algorithm_info.AlgorithmInfo.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_algorithm_info.AlgorithmInfo.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_algorithm_info.AlgorithmInfo.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_algorithm_info.AlgorithmInfo.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_algorithm_info.AlgorithmInfo.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_algorithm_info.AlgorithmInfo.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_algorithm_info.AlgorithmInfo.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_algorithm_info.AlgorithmInfo.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_algorithm_info.AlgorithmInfo.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_algorithm_info.AlgorithmInfo.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_algorithm_info.AlgorithmInfo.add_detailed_info"></a>

#### add_detailed_info(detailed: DetailedAlgorithmInfo info)

Adds detailed info.

<a id="py_algorithm_info.AlgorithmInfo.add_signal_info"></a>

#### add_signal_info(signal: str name, abscissa: list)

Add new signal info by name and abscissa values. Skip if signal info is already present.

<a id="py_algorithm_info.AlgorithmInfo.add_signal_info_y_data"></a>

#### add_signal_info_y_data(signal: str name, channel: str name, data: str name, data: str part name, channel: list values)

Add new channel values to an existing signal info.

<a id="py_algorithm_info.AlgorithmInfo.clear_signal_info"></a>

#### clear_signal_info()

Clear all existing signal information.

<a id="py_algorithm_info.AlgorithmInfo.get_mop3_info"></a>

#### get_mop3_info() → [MOP3Info](#py_algorithm_info.MOP3Info)

Returns detailed MOP3 info if present.

<a id="py_algorithm_info.AlgorithmInfo.get_mop_info"></a>

#### get_mop_info() → [MOPInfo](#py_algorithm_info.MOPInfo)

Returns detailed MOP info if present.

<a id="py_algorithm_info.AlgorithmInfo.get_seed_value"></a>

#### get_seed_value() → int

Returns the given seed value for the processed algorithm.

<a id="py_algorithm_info.AlgorithmInfo.has_best_design_infos"></a>

#### has_best_design_infos() → bool

Returns whether the detailed info has iteration best design infos.

<a id="py_algorithm_info.AlgorithmInfo.is_adaptive_mop_info"></a>

#### is_adaptive_mop_info() → bool

Returns whether the detailed info is of type AdaptiveMOP info.

<a id="py_algorithm_info.AlgorithmInfo.is_deterministic_sampling"></a>

#### is_deterministic_sampling() → bool

Returns whether the deterministic parameters were varied in this algorithm.

<a id="py_algorithm_info.AlgorithmInfo.is_dual_mop_info"></a>

#### is_dual_mop_info() → bool

Returns whether the detailed info is of type dual MOP (MOP and MOP3).

<a id="py_algorithm_info.AlgorithmInfo.is_mop3_info"></a>

#### is_mop3_info() → bool

Returns whether the detailed info is of type MOP3 info.

<a id="py_algorithm_info.AlgorithmInfo.is_mop_info"></a>

#### is_mop_info() → bool

Returns whether the detailed info is of type MOP info.

<a id="py_algorithm_info.AlgorithmInfo.is_only_mop3_info"></a>

#### is_only_mop3_info() → bool

Returns whether the detailed info is of type MOP3 info only.

<a id="py_algorithm_info.AlgorithmInfo.is_only_mop_info"></a>

#### is_only_mop_info() → bool

Returns whether the detailed info is of type MOP info only.

<a id="py_algorithm_info.AlgorithmInfo.is_optimization_info"></a>

#### is_optimization_info() → bool

Returns whether the detailed info is of type Optimization info.

<a id="py_algorithm_info.AlgorithmInfo.is_reliability_info"></a>

#### is_reliability_info() → bool

Returns whether the detailed info is of type Reliability info.

<a id="py_algorithm_info.AlgorithmInfo.is_robustness_info"></a>

#### is_robustness_info() → bool

Returns whether the detailed info is of type Robustness info.

<a id="py_algorithm_info.AlgorithmInfo.is_sensitivity_info"></a>

#### is_sensitivity_info() → bool

Returns whether the detailed info is of type Sensitivity info.

<a id="py_algorithm_info.AlgorithmInfo.is_stochastic_sampling"></a>

#### is_stochastic_sampling() → bool

Returns whether the stochastic parameters were varied in this algorithm.

<a id="py_algorithm_info.AlgorithmInfo.set_algo_info_type"></a>

#### set_algo_info_type((dynardo_py_algorithms.SupportedAlgorithms)algorithm type, reset: bool detailed info)

Sets the algorithm info type.

<a id="py_algorithm_info.DetailedAlgorithmInfo"></a>

## *class* py_algorithm_info.DetailedAlgorithmInfo

Bases: `instance`

<a id="py_algorithm_info.DetailedAlgorithmInfo.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_algorithm_info.DetailedAlgorithmInfo.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_algorithm_info', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, '_\_annotations_\_': {}})*

<a id="py_algorithm_info.DetailedAlgorithmInfo.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_algorithm_info.DetailedAlgorithmInfo.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_algorithm_info.DetailedAlgorithmInfo.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_algorithm_info.DetailedAlgorithmInfo.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_algorithm_info.DetailedAlgorithmInfo.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_algorithm_info.MOP3Info"></a>

## *class* py_algorithm_info.MOP3Info

Bases: [`DetailedAlgorithmInfo`](#py_algorithm_info.DetailedAlgorithmInfo)

<a id="py_algorithm_info.MOP3Info.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_algorithm_info.MOP3Info.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_algorithm_info.MOP3Info.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_algorithm_info', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x278fbf0>, 'mop3_sdb': <property object>, 'mop3_configuration': <property object>, 'mop3_design_ids': <property object>, 'mop3_parameter_manager': <property object>, '_\_annotations_\_': {}})*

<a id="py_algorithm_info.MOP3Info.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_algorithm_info.MOP3Info.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_algorithm_info.MOP3Info.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_algorithm_info.MOP3Info.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_algorithm_info.MOP3Info.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_algorithm_info.MOP3Info.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_algorithm_info.MOP3Info.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_algorithm_info.MOP3Info.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_algorithm_info.MOP3Info.__init__"></a>

#### \_\_init_\_()

<a id="py_algorithm_info.MOP3Info.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_algorithm_info.MOP3Info.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_algorithm_info.MOP3Info.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_algorithm_info.MOP3Info.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_algorithm_info.MOP3Info.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_algorithm_info.MOP3Info.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_algorithm_info.MOP3Info.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_algorithm_info.MOP3Info.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_algorithm_info.MOP3Info.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_algorithm_info.MOP3Info.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_algorithm_info.MOP3Info.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_algorithm_info.MOP3Info.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_algorithm_info.MOP3Info.mop3_configuration"></a>

#### *property* mop3_configuration

Configuration file (string) for MOP3.

<a id="py_algorithm_info.MOP3Info.mop3_design_ids"></a>

#### *property* mop3_design_ids

Design IDs (string list/id vector) for MOP3.

<a id="py_algorithm_info.MOP3Info.mop3_parameter_manager"></a>

#### *property* mop3_parameter_manager

Parameter Manager (parameter_manager) for MOP3.

<a id="py_algorithm_info.MOP3Info.mop3_sdb"></a>

#### *property* mop3_sdb

Sdb file (string) for MOP3.

<a id="py_algorithm_info.MOPInfo"></a>

## *class* py_algorithm_info.MOPInfo

Bases: [`DetailedAlgorithmInfo`](#py_algorithm_info.DetailedAlgorithmInfo)

<a id="py_algorithm_info.MOPInfo.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_algorithm_info.MOPInfo.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_algorithm_info.MOPInfo.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_algorithm_info', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, 'has_cv_values': <Boost.Python.function object at 0x278deb0>, 'HasCVValues': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_algorithm_info.MOPInfo.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_algorithm_info.MOPInfo.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_algorithm_info.MOPInfo.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_algorithm_info.MOPInfo.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_algorithm_info.MOPInfo.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_algorithm_info.MOPInfo.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_algorithm_info.MOPInfo.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_algorithm_info.MOPInfo.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_algorithm_info.MOPInfo.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_algorithm_info.MOPInfo.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_algorithm_info.MOPInfo.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_algorithm_info.MOPInfo.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_algorithm_info.MOPInfo.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_algorithm_info.MOPInfo.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_algorithm_info.MOPInfo.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_algorithm_info.MOPInfo.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_algorithm_info.MOPInfo.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_algorithm_info.MOPInfo.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_algorithm_info.MOPInfo.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_algorithm_info.MOPInfo.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_algorithm_info.MOPInfo.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_algorithm_info.MOPInfo.has_cv_values"></a>

#### has_cv_values() → bool

Returns whether cross validation values are present.

<a id="py_algorithm_info.PyAlgorithmInfo"></a>

## py_algorithm_info.PyAlgorithmInfo

alias of [`AlgorithmInfo`](#py_algorithm_info.AlgorithmInfo)

<a id="py_algorithm_info.PyDetailedAlgorithmInfo"></a>

## py_algorithm_info.PyDetailedAlgorithmInfo

alias of [`DetailedAlgorithmInfo`](#py_algorithm_info.DetailedAlgorithmInfo)

<a id="py_algorithm_info.PyMOPInfo"></a>

## py_algorithm_info.PyMOPInfo

alias of [`MOPInfo`](#py_algorithm_info.MOPInfo)
