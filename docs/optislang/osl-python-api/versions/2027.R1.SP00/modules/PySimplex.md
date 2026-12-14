# PySimplex

<a id="PySimplex.OptimizerSettingsSimplex"></a>

## *class* PySimplex.OptimizerSettingsSimplex

Bases: [`SettingsBase`](PyOptimizerBase.md#PyOptimizerBase.SettingsBase)

<a id="PySimplex.OptimizerSettingsSimplex.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PySimplex.OptimizerSettingsSimplex.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PySimplex.OptimizerSettingsSimplex.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PySimplex', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x22e8160>, 'set_start_range': <Boost.Python.function object at 0x22e81e0>, 'set_min_objective_diff': <Boost.Python.function object at 0x2367bb0>, 'set_min_parameter_diff': <Boost.Python.function object at 0x2367c30>, 'set_min_iteration_test': <Boost.Python.function object at 0x251a090>, 'set_max_iteration': <Boost.Python.function object at 0x251a110>, 'get_start_range': <Boost.Python.function object at 0x24dc720>, 'get_min_objective_diff': <Boost.Python.function object at 0x24dc7a0>, 'get_min_parameter_diff': <Boost.Python.function object at 0x2404320>, 'get_min_iteration_test': <Boost.Python.function object at 0x24043a0>, 'get_max_iteration': <Boost.Python.function object at 0x1b2b690>, 'SetStartRange': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMinObjectiveDiff': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMinParameterDiff': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMinIterationTest': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMaxIteration': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="PySimplex.OptimizerSettingsSimplex.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PySimplex.OptimizerSettingsSimplex.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PySimplex.OptimizerSettingsSimplex.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PySimplex.OptimizerSettingsSimplex.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PySimplex.OptimizerSettingsSimplex.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PySimplex.OptimizerSettingsSimplex.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PySimplex.OptimizerSettingsSimplex.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PySimplex.OptimizerSettingsSimplex.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PySimplex.OptimizerSettingsSimplex.__init__"></a>

#### \_\_init_\_()

<a id="PySimplex.OptimizerSettingsSimplex.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PySimplex.OptimizerSettingsSimplex.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PySimplex.OptimizerSettingsSimplex.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PySimplex.OptimizerSettingsSimplex.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PySimplex.OptimizerSettingsSimplex.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PySimplex.OptimizerSettingsSimplex.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PySimplex.OptimizerSettingsSimplex.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PySimplex.OptimizerSettingsSimplex.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PySimplex.OptimizerSettingsSimplex.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PySimplex.OptimizerSettingsSimplex.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PySimplex.OptimizerSettingsSimplex.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PySimplex.OptimizerSettingsSimplex.__weakref__"></a>

#### \_\_weakref_\_

<a id="PySimplex.OptimizerSettingsSimplex.get_max_iteration"></a>

#### get_max_iteration() → int

Get number of maximum iterations.

<a id="PySimplex.OptimizerSettingsSimplex.get_min_iteration_test"></a>

#### get_min_iteration_test() → int

Get number of minimum iterations before test.

<a id="PySimplex.OptimizerSettingsSimplex.get_min_objective_diff"></a>

#### get_min_objective_diff() → float

Get tolerance for objective test.

<a id="PySimplex.OptimizerSettingsSimplex.get_min_parameter_diff"></a>

#### get_min_parameter_diff() → float

Get tolerance for parameter test: convergence test.

<a id="PySimplex.OptimizerSettingsSimplex.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PySimplex.OptimizerSettingsSimplex.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PySimplex.OptimizerSettingsSimplex.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PySimplex.OptimizerSettingsSimplex.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PySimplex.OptimizerSettingsSimplex.get_start_range"></a>

#### get_start_range() → float

Get start range for Simplex.

<a id="PySimplex.OptimizerSettingsSimplex.set_defaults"></a>

#### set_defaults()

<a id="PySimplex.OptimizerSettingsSimplex.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PySimplex.OptimizerSettingsSimplex.set_max_iteration"></a>

#### set_max_iteration(arg2: int)

Set number of maximum iterations.

<a id="PySimplex.OptimizerSettingsSimplex.set_min_iteration_test"></a>

#### set_min_iteration_test(arg2: int)

Set number of minimum iterations before test.

<a id="PySimplex.OptimizerSettingsSimplex.set_min_objective_diff"></a>

#### set_min_objective_diff(arg2: float)

Set tolerance for objective test.

<a id="PySimplex.OptimizerSettingsSimplex.set_min_parameter_diff"></a>

#### set_min_parameter_diff(arg2: float)

Set tolerance for parameter test: convergence test.

<a id="PySimplex.OptimizerSettingsSimplex.set_num_inequalities"></a>

#### set_num_inequalities(arg1: [PyOptimizerBase.SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase), arg2: int)

<a id="PySimplex.OptimizerSettingsSimplex.set_num_inputs"></a>

#### set_num_inputs(arg1: [PyOptimizerBase.SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase), arg2: int)

<a id="PySimplex.OptimizerSettingsSimplex.set_num_objectives"></a>

#### set_num_objectives(arg1: [PyOptimizerBase.SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase), arg2: int)

<a id="PySimplex.OptimizerSettingsSimplex.set_start_designs"></a>

#### set_start_designs()

<a id="PySimplex.OptimizerSettingsSimplex.set_start_range"></a>

#### set_start_range(arg2: float)

Set start range for Simplex.

<a id="PySimplex.OptimizerSettingsSimplex.set_upper_bounds"></a>

#### set_upper_bounds()

<a id="PySimplex.Simplex"></a>

## *class* PySimplex.Simplex

Bases: [`OptimizerBase`](PyOptimizerBase.md#PyOptimizerBase.OptimizerBase)

<a id="PySimplex.Simplex.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PySimplex.Simplex.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PySimplex.Simplex.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PySimplex', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 1136, '_\_init_\_': <Boost.Python.function object at 0x248e270>, 'get_best_design_history': <Boost.Python.function object at 0x20db7c0>, 'get_iteration_history': <Boost.Python.function object at 0x20db840>, 'get_iteration_number': <Boost.Python.function object at 0x21800d0>, 'GetBestDesignHistory': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetIterationHistory': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetIterationNumber': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="PySimplex.Simplex.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PySimplex.Simplex.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PySimplex.Simplex.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PySimplex.Simplex.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PySimplex.Simplex.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PySimplex.Simplex.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PySimplex.Simplex.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PySimplex.Simplex.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PySimplex.Simplex.__init__"></a>

#### \_\_init_\_()

<a id="PySimplex.Simplex.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PySimplex.Simplex.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PySimplex.Simplex.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PySimplex.Simplex.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PySimplex.Simplex.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PySimplex.Simplex.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PySimplex.Simplex.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PySimplex.Simplex.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PySimplex.Simplex.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PySimplex.Simplex.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PySimplex.Simplex.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PySimplex.Simplex.__weakref__"></a>

#### \_\_weakref_\_

<a id="PySimplex.Simplex.adapt"></a>

#### adapt()

<a id="PySimplex.Simplex.appraise"></a>

#### appraise()

<a id="PySimplex.Simplex.finalize"></a>

#### finalize()

<a id="PySimplex.Simplex.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PySimplex.Simplex.get_iteration_number"></a>

#### get_iteration_number() → int

<a id="PySimplex.Simplex.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PySimplex.Simplex.initialize"></a>

#### initialize(arg2: PyOptimizerBase.SettingsBase)

<a id="PySimplex.Simplex.is_converged"></a>

#### is_converged() → bool

<a id="PySimplex.Simplex.is_terminated"></a>

#### is_terminated() → bool

<a id="PySimplex.Simplex.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PySimplex.Simplex.set_equalities"></a>

#### set_equalities()

<a id="PySimplex.Simplex.set_inequalities"></a>

#### set_inequalities()

<a id="PySimplex.Simplex.set_inputs"></a>

#### set_inputs()

<a id="PySimplex.Simplex.set_objectives"></a>

#### set_objectives()

<a id="PySimplex.Simplex.set_terminated"></a>

#### set_terminated()
