# PyARSM

<a id="PyARSM.Arsm"></a>

## *class* PyARSM.Arsm

Bases: [`OptimizerBase`](PyOptimizerBase.md#PyOptimizerBase.OptimizerBase)

<a id="PyARSM.Arsm.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyARSM.Arsm.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyARSM.Arsm.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyARSM', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 1912, '_\_init_\_': <Boost.Python.function object at 0x2580aa0>, 'set_terminated': <Boost.Python.function object at 0x2580b20>, 'set_responses': <Boost.Python.function object at 0x2580ba0>, 'get_iteration_number': <Boost.Python.function object at 0x2580c20>, 'SetTerminated': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetResponses': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetIterationNumber': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="PyARSM.Arsm.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyARSM.Arsm.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyARSM.Arsm.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyARSM.Arsm.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyARSM.Arsm.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyARSM.Arsm.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyARSM.Arsm.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyARSM.Arsm.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyARSM.Arsm.__init__"></a>

#### \_\_init_\_(arg2: [OptimizerSettingsARSM](#PyARSM.OptimizerSettingsARSM))

<a id="PyARSM.Arsm.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyARSM.Arsm.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyARSM.Arsm.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyARSM.Arsm.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyARSM.Arsm.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyARSM.Arsm.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyARSM.Arsm.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyARSM.Arsm.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyARSM.Arsm.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyARSM.Arsm.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyARSM.Arsm.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyARSM.Arsm.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyARSM.Arsm.adapt"></a>

#### adapt()

<a id="PyARSM.Arsm.appraise"></a>

#### appraise()

<a id="PyARSM.Arsm.finalize"></a>

#### finalize()

<a id="PyARSM.Arsm.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyARSM.Arsm.get_iteration_number"></a>

#### get_iteration_number() → int

<a id="PyARSM.Arsm.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyARSM.Arsm.initialize"></a>

#### initialize(arg2: SettingsBase)

<a id="PyARSM.Arsm.is_converged"></a>

#### is_converged() → bool

<a id="PyARSM.Arsm.is_terminated"></a>

#### is_terminated() → bool

<a id="PyARSM.Arsm.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyARSM.Arsm.set_equalities"></a>

#### set_equalities()

<a id="PyARSM.Arsm.set_inequalities"></a>

#### set_inequalities()

<a id="PyARSM.Arsm.set_inputs"></a>

#### set_inputs()

<a id="PyARSM.Arsm.set_objectives"></a>

#### set_objectives()

<a id="PyARSM.Arsm.set_responses"></a>

#### set_responses()

<a id="PyARSM.Arsm.set_terminated"></a>

#### set_terminated()

<a id="PyARSM.OptimizerSettingsARSM"></a>

## *class* PyARSM.OptimizerSettingsARSM

Bases: [`SettingsBase`](PyOptimizerBase.md#PyOptimizerBase.SettingsBase)

<a id="PyARSM.OptimizerSettingsARSM.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyARSM.OptimizerSettingsARSM.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyARSM.OptimizerSettingsARSM.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyARSM', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x257fb00>, 'set_evaluate_criteria': <Boost.Python.function object at 0x257fb60>, 'set_order': <Boost.Python.function object at 0x257fbe0>, 'set_box_cox': <Boost.Python.function object at 0x257fc60>, 'set_mixed_terms': <Boost.Python.function object at 0x257fce0>, 'set_start_range': <Boost.Python.function object at 0x257fd60>, 'set_min_objective_diff': <Boost.Python.function object at 0x257fde0>, 'set_min_parameter_diff': <Boost.Python.function object at 0x257fe60>, 'set_min_iteration': <Boost.Python.function object at 0x257fee0>, 'set_max_iteration': <Boost.Python.function object at 0x257ff60>, 'set_min_range': <Boost.Python.function object at 0x257ffe0>, 'set_doe_settings': <Boost.Python.function object at 0x2580060>, 'get_order': <Boost.Python.function object at 0x25800e0>, 'get_start_range': <Boost.Python.function object at 0x2580160>, 'get_min_iteration': <Boost.Python.function object at 0x25801e0>, 'get_max_iteration': <Boost.Python.function object at 0x2580260>, 'get_min_range': <Boost.Python.function object at 0x25802e0>, 'get_min_objective_diff': <Boost.Python.function object at 0x2580360>, 'get_min_parameter_diff': <Boost.Python.function object at 0x25803e0>, 'get_doe_settings': <Boost.Python.function object at 0x2580460>, 'SetEvaluateCriteria': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetOrder': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetBoxCox': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMixedTerms': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetStartRange': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMinObjectiveDiff': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMinParameterDiff': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetMaxIteration': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetDOESettings': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="PyARSM.OptimizerSettingsARSM.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyARSM.OptimizerSettingsARSM.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyARSM.OptimizerSettingsARSM.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyARSM.OptimizerSettingsARSM.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyARSM.OptimizerSettingsARSM.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyARSM.OptimizerSettingsARSM.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyARSM.OptimizerSettingsARSM.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyARSM.OptimizerSettingsARSM.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyARSM.OptimizerSettingsARSM.__init__"></a>

#### \_\_init_\_()

<a id="PyARSM.OptimizerSettingsARSM.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyARSM.OptimizerSettingsARSM.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyARSM.OptimizerSettingsARSM.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyARSM.OptimizerSettingsARSM.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyARSM.OptimizerSettingsARSM.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyARSM.OptimizerSettingsARSM.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyARSM.OptimizerSettingsARSM.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyARSM.OptimizerSettingsARSM.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyARSM.OptimizerSettingsARSM.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyARSM.OptimizerSettingsARSM.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyARSM.OptimizerSettingsARSM.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyARSM.OptimizerSettingsARSM.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyARSM.OptimizerSettingsARSM.get_max_iteration"></a>

#### get_max_iteration() → int

<a id="PyARSM.OptimizerSettingsARSM.get_min_iteration"></a>

#### get_min_iteration() → int

<a id="PyARSM.OptimizerSettingsARSM.get_min_objective_diff"></a>

#### get_min_objective_diff() → float

<a id="PyARSM.OptimizerSettingsARSM.get_min_parameter_diff"></a>

#### get_min_parameter_diff() → float

<a id="PyARSM.OptimizerSettingsARSM.get_min_range"></a>

#### get_min_range() → float

<a id="PyARSM.OptimizerSettingsARSM.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyARSM.OptimizerSettingsARSM.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyARSM.OptimizerSettingsARSM.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyARSM.OptimizerSettingsARSM.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyARSM.OptimizerSettingsARSM.get_order"></a>

#### get_order() → int

<a id="PyARSM.OptimizerSettingsARSM.get_start_range"></a>

#### get_start_range() → float

<a id="PyARSM.OptimizerSettingsARSM.set_box_cox"></a>

#### set_box_cox(arg2: bool)

<a id="PyARSM.OptimizerSettingsARSM.set_defaults"></a>

#### set_defaults()

<a id="PyARSM.OptimizerSettingsARSM.set_doe_settings"></a>

#### set_doe_settings()

<a id="PyARSM.OptimizerSettingsARSM.set_evaluate_criteria"></a>

#### set_evaluate_criteria(arg2: bool)

<a id="PyARSM.OptimizerSettingsARSM.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyARSM.OptimizerSettingsARSM.set_max_iteration"></a>

#### set_max_iteration(arg2: int)

<a id="PyARSM.OptimizerSettingsARSM.set_min_iteration"></a>

#### set_min_iteration(arg2: int)

<a id="PyARSM.OptimizerSettingsARSM.set_min_objective_diff"></a>

#### set_min_objective_diff(arg2: float)

<a id="PyARSM.OptimizerSettingsARSM.set_min_parameter_diff"></a>

#### set_min_parameter_diff(arg2: float)

<a id="PyARSM.OptimizerSettingsARSM.set_min_range"></a>

#### set_min_range(arg2: float)

<a id="PyARSM.OptimizerSettingsARSM.set_mixed_terms"></a>

#### set_mixed_terms(arg2: bool)

<a id="PyARSM.OptimizerSettingsARSM.set_num_inequalities"></a>

#### set_num_inequalities(arg2: int)

<a id="PyARSM.OptimizerSettingsARSM.set_num_inputs"></a>

#### set_num_inputs(arg2: int)

<a id="PyARSM.OptimizerSettingsARSM.set_num_objectives"></a>

#### set_num_objectives(arg2: int)

<a id="PyARSM.OptimizerSettingsARSM.set_order"></a>

#### set_order(arg2: int)

<a id="PyARSM.OptimizerSettingsARSM.set_start_designs"></a>

#### set_start_designs()

<a id="PyARSM.OptimizerSettingsARSM.set_start_range"></a>

#### set_start_range(arg2: float)

<a id="PyARSM.OptimizerSettingsARSM.set_upper_bounds"></a>

#### set_upper_bounds()
