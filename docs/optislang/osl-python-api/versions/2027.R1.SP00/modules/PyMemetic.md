# PyMemetic

<a id="PyMemetic.Memetic"></a>

## *class* PyMemetic.Memetic

Bases: [`OptimizerBase`](PyOptimizerBase.md#PyOptimizerBase.OptimizerBase)

<a id="PyMemetic.Memetic.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyMemetic.Memetic.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyMemetic.Memetic.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyMemetic', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 4336, '_\_init_\_': <Boost.Python.function object at 0x2793990>, '_\_annotations_\_': {}})*

<a id="PyMemetic.Memetic.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyMemetic.Memetic.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyMemetic.Memetic.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyMemetic.Memetic.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyMemetic.Memetic.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyMemetic.Memetic.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyMemetic.Memetic.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyMemetic.Memetic.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyMemetic.Memetic.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: [MemeticSettings](#PyMemetic.MemeticSettings))

<a id="PyMemetic.Memetic.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyMemetic.Memetic.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyMemetic.Memetic.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyMemetic.Memetic.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyMemetic.Memetic.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyMemetic.Memetic.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyMemetic.Memetic.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyMemetic.Memetic.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyMemetic.Memetic.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyMemetic.Memetic.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyMemetic.Memetic.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyMemetic.Memetic.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyMemetic.Memetic.adapt"></a>

#### adapt()

<a id="PyMemetic.Memetic.appraise"></a>

#### appraise()

<a id="PyMemetic.Memetic.finalize"></a>

#### finalize()

<a id="PyMemetic.Memetic.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyMemetic.Memetic.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyMemetic.Memetic.initialize"></a>

#### initialize(arg2: PyOptimizerBase.SettingsBase)

<a id="PyMemetic.Memetic.is_converged"></a>

#### is_converged() → bool

<a id="PyMemetic.Memetic.is_terminated"></a>

#### is_terminated() → bool

<a id="PyMemetic.Memetic.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyMemetic.Memetic.set_equalities"></a>

#### set_equalities()

<a id="PyMemetic.Memetic.set_inequalities"></a>

#### set_inequalities()

<a id="PyMemetic.Memetic.set_inputs"></a>

#### set_inputs()

<a id="PyMemetic.Memetic.set_objectives"></a>

#### set_objectives()

<a id="PyMemetic.Memetic.set_terminated"></a>

#### set_terminated()

<a id="PyMemetic.MemeticSettings"></a>

## *class* PyMemetic.MemeticSettings

Bases: [`SettingsBase`](PyOptimizerBase.md#PyOptimizerBase.SettingsBase)

<a id="PyMemetic.MemeticSettings.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyMemetic.MemeticSettings.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyMemetic.MemeticSettings.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyMemetic', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x27932a0>, 'set_parameter_types': <Boost.Python.function object at 0x2793320>, 'set_seed': <Boost.Python.function object at 0x27933a0>, 'set_inner_optimizer_settings': <Boost.Python.function object at 0x2793420>, 'set_outer_optimizer_settings': <Boost.Python.function object at 0x27934a0>, 'SetParameterTypes': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetSeed': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetInnerOptimizerSettings': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetOuterOptimizerSettings': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="PyMemetic.MemeticSettings.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyMemetic.MemeticSettings.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyMemetic.MemeticSettings.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyMemetic.MemeticSettings.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyMemetic.MemeticSettings.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyMemetic.MemeticSettings.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyMemetic.MemeticSettings.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyMemetic.MemeticSettings.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyMemetic.MemeticSettings.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

<a id="PyMemetic.MemeticSettings.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyMemetic.MemeticSettings.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyMemetic.MemeticSettings.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyMemetic.MemeticSettings.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyMemetic.MemeticSettings.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyMemetic.MemeticSettings.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyMemetic.MemeticSettings.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyMemetic.MemeticSettings.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyMemetic.MemeticSettings.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyMemetic.MemeticSettings.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyMemetic.MemeticSettings.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyMemetic.MemeticSettings.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyMemetic.MemeticSettings.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyMemetic.MemeticSettings.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyMemetic.MemeticSettings.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyMemetic.MemeticSettings.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyMemetic.MemeticSettings.set_defaults"></a>

#### set_defaults()

<a id="PyMemetic.MemeticSettings.set_inner_optimizer_settings"></a>

#### set_inner_optimizer_settings()

<a id="PyMemetic.MemeticSettings.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyMemetic.MemeticSettings.set_num_inequalities"></a>

#### set_num_inequalities(arg1: [PyOptimizerBase.SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase), arg2: int)

<a id="PyMemetic.MemeticSettings.set_num_inputs"></a>

#### set_num_inputs(arg1: [PyOptimizerBase.SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase), arg2: int)

<a id="PyMemetic.MemeticSettings.set_num_objectives"></a>

#### set_num_objectives(arg1: [PyOptimizerBase.SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase), arg2: int)

<a id="PyMemetic.MemeticSettings.set_outer_optimizer_settings"></a>

#### set_outer_optimizer_settings()

<a id="PyMemetic.MemeticSettings.set_parameter_types"></a>

#### set_parameter_types()

<a id="PyMemetic.MemeticSettings.set_seed"></a>

#### set_seed(arg2: int)

<a id="PyMemetic.MemeticSettings.set_start_designs"></a>

#### set_start_designs()

<a id="PyMemetic.MemeticSettings.set_upper_bounds"></a>

#### set_upper_bounds()
