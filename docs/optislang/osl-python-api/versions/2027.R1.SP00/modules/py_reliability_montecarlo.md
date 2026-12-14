# py_reliability_montecarlo

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo"></a>

## *class* py_reliability_montecarlo.ReliabilityMonteCarlo

Bases: [`ReliabilityBase`](reliability.md#reliability.ReliabilityBase)

This algorithm implements Monte Carlo sampling.
The algorithm can be controlled either by a predefined number of samples, or by a desired accuracy (c.o.v.) of the estimator of Pf (or of (1-Pf) if Pf>0.5). In the latter case, the number of required samples will be selected by the algorithm during the iteration. The convergence test is carried out after each request of n parallel designs. If the desired accuracy can not be reached within the maximum allowed number of samples, the algorithm terminates without success.
If any of the solver requests fails (success_info=false for a specific design) the algorithm either ignores this design, or it counts it as a failure event.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_reliability_montecarlo', '_\_doc_\_': 'This algorithm implements Monte Carlo sampling.\\nThe algorithm can be controlled either by a predefined number of samples, or by a desired accuracy (c.o.v.) of the estimator of Pf (or of (1-Pf) if Pf>0.5). In the latter case, the number of required samples will be selected by the algorithm during the iteration. The convergence test is carried out after each request of n parallel designs. If the desired accuracy can not be reached within the maximum allowed number of samples, the algorithm terminates without success.\\nIf any of the solver requests fails (success_info=false for a specific design) the algorithm either ignores this design, or it counts it as a failure event.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2118010>, '_\_annotations_\_': {}})*

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__init__"></a>

#### \_\_init_\_()

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.adapt"></a>

#### adapt()

Creates internally the next set of designs. This is called within the loop after Appraise and prepares the next call of get_next_designs.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.appraise"></a>

#### appraise()

Performs a search step by the internal reliability algorithm. This is called after simulation and setting results and used inputs. The method reads all given information (and eventually performs one internal search step). After calling this method it should be possible to check the state of the iteration by is_terminated().

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.can_provide_probability_of_failure"></a>

#### can_provide_probability_of_failure() → bool

Returns true when the probability of failure can be calculated.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.finalize"></a>

#### finalize()

Finalizes the iteration. Does whatever is neccessary to finalize - delete pointers, collect data…

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_estimators_std_dev"></a>

#### get_estimators_std_dev() → float

Returns the standard deviation of the estimator of the probability of failure. It should be called after finalize(). If this quantity does not make sense (i.e. in case of FORM), it returns zero.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_iteration_name"></a>

#### get_iteration_name() → str

Returns the name of the current iteration.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_num_computed_samples"></a>

#### get_num_computed_samples() → int

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_num_function_calls"></a>

#### get_num_function_calls() → int

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_num_safety_margins"></a>

#### get_num_safety_margins() → int

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_num_successfully_computed_samples"></a>

#### get_num_successfully_computed_samples() → int

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_probability_of_failure"></a>

#### get_probability_of_failure() → float

Returns the probability of failure.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.get_reliability_index"></a>

#### get_reliability_index() → float

The default implementation calls GetProbabilityOfFailure and computes beta from that. It should be called after finalize().

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.has_several_iterations"></a>

#### has_several_iterations() → bool

Returns True if the algorithm produces several design sets.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.has_total_design_set"></a>

#### has_total_design_set() → bool

Returns True if the algorithm produces a total design set.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.initialize"></a>

#### initialize(arg2: [SettingsBase](PyOptimizerBase.md#PyOptimizerBase.SettingsBase))

(re)sets the algorithm using the given definition data (“settings”). It must be called at least once before starting the iteration loop. It may be called several times during the lifetime of an algorithm object (then clears old data, reallocates and resets).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.is_converged"></a>

#### is_converged() → bool

Returns true if the iteration loop has converged. This method returns true if the algorithm has terminated and converged.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.is_terminated"></a>

#### is_terminated() → bool

Returns true if the iteration loop must be terminated. This method returns true if the algorithm has finished. If it either converged (or diverged or any other termination criterion is satisfied).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.restart"></a>

#### restart()

(re)sets the algorithm without touching the settings and maybe time-consuming pre-calculations. Initialize must be called at least once before.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.set_criteria_success_info"></a>

#### set_criteria_success_info()

Sets the success flags of the actually computed designs. It must be called before Appraise. The input argument tells the algorithm for which design point vector the external solver failed (or returned senseless results).

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.set_inputs"></a>

#### set_inputs()

Sets the design point vectors of the actually computed designs. It must be called before Appraise.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.set_safety_margins"></a>

#### set_safety_margins()

Sets the safety margin function(s) of the actually computed designs. It must be called before Appraise.

<a id="py_reliability_montecarlo.ReliabilityMonteCarlo.set_success_info_as_failure_event"></a>

#### set_success_info_as_failure_event()

Sets the failure event flags of the actually computed designs without successful solver run. It must be called before Appraise. The input argument tells the algorithm for which design point vector the value success_info_[i]=false can be interpreted as a failure event.

<a id="py_reliability_montecarlo.SettingsMonteCarlo"></a>

## *class* py_reliability_montecarlo.SettingsMonteCarlo

Bases: [`SettingsBase`](reliability.md#reliability.SettingsBase)

Reliability algorithm settings for Monte Carlo.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_reliability_montecarlo', '_\_doc_\_': 'Reliability algorithm settings for Monte Carlo.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x23fb410>, 'num_total_samples': <property object>, 'num_designs_per_sample': <property object>, 'min_num_samples': <property object>, 'accuracy': <property object>, 'automatic_sample_size': <property object>, 'scaling_factor': <property object>, '_\_annotations_\_': {}})*

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_((py_random_variables.RVSet)arg2, arg3: int)

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_reliability_montecarlo.SettingsMonteCarlo.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_reliability_montecarlo.SettingsMonteCarlo.accuracy"></a>

#### *property* accuracy

None( (py_reliability_montecarlo.SettingsMonteCarlo)arg1) -> float :

> C++ signature :
> : double None(dynardo::algorithm::reliability::ReliabilitySettingsMonteCarlo<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.automatic_sample_size"></a>

#### *property* automatic_sample_size

None( (py_reliability_montecarlo.SettingsMonteCarlo)arg1) -> bool :

> C++ signature :
> : bool None(dynardo::algorithm::reliability::ReliabilitySettingsMonteCarlo<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.check_settings"></a>

#### check_settings()

Check if settings are correct. Raises an error if they are not.

<a id="py_reliability_montecarlo.SettingsMonteCarlo.min_num_samples"></a>

#### *property* min_num_samples

None( (py_reliability_montecarlo.SettingsMonteCarlo)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsMonteCarlo<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.num_designs_per_sample"></a>

#### *property* num_designs_per_sample

None( (py_reliability_montecarlo.SettingsMonteCarlo)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsMonteCarlo<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.num_estimated_function_calls"></a>

#### *property* num_estimated_function_calls

None( (reliability.SettingsBase)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.num_inputs"></a>

#### *property* num_inputs

None( (reliability.SettingsBase)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.num_safety_margins"></a>

#### *property* num_safety_margins

None( (reliability.SettingsBase)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.num_total_samples"></a>

#### *property* num_total_samples

None( (py_reliability_montecarlo.SettingsMonteCarlo)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsMonteCarlo<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.rand_generator_seed"></a>

#### *property* rand_generator_seed

None( (reliability.SettingsBase)arg1) -> int :

> C++ signature :
> : unsigned long None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.rvset"></a>

#### *property* rvset

None( (reliability.SettingsBase)arg1) -> py_random_variables.RVSet :

> C++ signature :
> : boost::shared_ptr<dynardo::algorithm::RVSet> None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.scaling_factor"></a>

#### *property* scaling_factor

None( (py_reliability_montecarlo.SettingsMonteCarlo)arg1) -> float :

> C++ signature :
> : double None(dynardo::algorithm::reliability::ReliabilitySettingsMonteCarlo<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.set_defaults"></a>

#### set_defaults()

<a id="py_reliability_montecarlo.SettingsMonteCarlo.write_histories"></a>

#### *property* write_histories

None( (reliability.SettingsBase)arg1) -> bool :

> C++ signature :
> : bool None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})

<a id="py_reliability_montecarlo.SettingsMonteCarlo.write_input_importance"></a>

#### *property* write_input_importance

None( (reliability.SettingsBase)arg1) -> bool :

> C++ signature :
> : bool None(dynardo::algorithm::reliability::ReliabilitySettingsBase<double> {lvalue})
