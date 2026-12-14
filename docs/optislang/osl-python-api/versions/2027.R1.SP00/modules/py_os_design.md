# py_os_design

Functionality to handle individual designs and DOEs. These can either emerge from Actor calculation results or be manually constructed.:

```default
import os
import numpy as np
import py_os_design as pod
from py_os_parameter import PyParameterManager
from py_omdb import PyOMDB


def f(x):
    s = np.sum(x)
    if s >= 0:
        return np.sqrt(s)
    else:
        return np.nan

# constants
dim = 4  # problem dimension
N = 12  # number of designs
start_design = 23   # design numbers to start with this number
param_names = ['x' + str(i) for i in range(dim)]
lower_bounds = np.array(dim * [-2.0], dtype=float)
upper_bounds = np.array(dim * [5.0], dtype=float)

# creating new design points
design_container = pod.PyOSDesignContainer()  # creating an empty new design container

for j in range(N):

    # creating an empty new design
    design = pod.PyOSDesign()  # creating a new design
    params = pod.PyOSDesignPoint()  # object for storing parameters for the new design
    resps = pod.PyOSDesignPoint()  # object for storing responses for the new design
    design_number = startdesign + j
    design.set_number(design_number) # new chosen design number
    design.set_run_status(pod.AWAITING)

    # setting input parameters
    x = lower_bounds + np.random.rand(dim) * (upper_bounds - lower_bounds)
    for i in range(dim):
        params.add(param_names[i], x[i])

    design.set_parameters(params)

    # setting response values
    y = f(x)
    resps.add('y', f(x))
    design.set_responses(resps)

    msg = 'iter {}: new design has parameters = {}'.format(j, x)
    msg += '    and responses = {}'.format(y)
    print(msg)

    # setting additional flags and infos
    if np.isnan(y):
        design.add_status(pod.RunInfoMeta(pod.SOLVER_FAIL))
    else:
        design.add_status(pod.RunInfoMeta(pod.NO_FAIL))

    design.set_run_status(pod.DONE)

    # add the design to the design container
    design_container.push_back(design)

# creating the parameter manager
pm = PyParameterManager()
for i, pname in enumerate(param_names):
    pm.add_deterministic_continuous_parameter(pname,
                                              lower_bounds[i],
                                              upper_bounds[i],
                                              0.5 * (lower_bounds[i] + upper_bounds[i]),
                                              0)

# store the design and parameter manager information in an .omdb file
db_file = PyOMDB()
db_file.design_container = design_container
db_file.parameter_manager = pm
db_file.check_consistency()
db_file.save_to_file(os.path.join(OSL_PROJECT_DIR, 'my_design_data.omdb')
```

<a id="module-py_os_design"></a>

<a id="py_os_design.DesignExporterCSV"></a>

## *class* py_os_design.DesignExporterCSV

Bases: [`DesignExporterGeneric`](#py_os_design.DesignExporterGeneric)

<a id="py_os_design.DesignExporterCSV.__call__"></a>

#### \_\_call_\_(path: PyOSDesign, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(path: PyOSDesignContainer, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignExporterCSV.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignExporterCSV.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignExporterCSV.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2552e70>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignExporterCSV.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignExporterCSV.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignExporterCSV.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignExporterCSV.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignExporterCSV.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignExporterCSV.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignExporterCSV.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignExporterCSV.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignExporterCSV.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignExporterCSV.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignExporterCSV.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignExporterCSV.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignExporterCSV.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignExporterCSV.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignExporterCSV.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignExporterCSV.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignExporterCSV.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignExporterCSV.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignExporterCSV.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignExporterCSV.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignExporterCSV.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignExporterGeneric"></a>

## *class* py_os_design.DesignExporterGeneric

Bases: `instance`

<a id="py_os_design.DesignExporterGeneric.__call__"></a>

#### \_\_call_\_(path: PyOSDesign, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(path: PyOSDesignContainer, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignExporterGeneric.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignExporterGeneric.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignExporterGeneric.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, '_\_call_\_': <Boost.Python.function object at 0x25520d0>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignExporterGeneric.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignExporterGeneric.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignExporterGeneric.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignExporterGeneric.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignExporterGeneric.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignExporterGeneric.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignExporterGeneric.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignExporterGeneric.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignExporterGeneric.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_os_design.DesignExporterGeneric.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignExporterGeneric.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignExporterGeneric.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignExporterGeneric.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignExporterGeneric.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignExporterGeneric.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignExporterGeneric.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignExporterGeneric.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignExporterGeneric.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignExporterGeneric.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignExporterGeneric.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignExporterGeneric.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignExporterJson"></a>

## *class* py_os_design.DesignExporterJson

Bases: [`DesignExporterGeneric`](#py_os_design.DesignExporterGeneric)

<a id="py_os_design.DesignExporterJson.__call__"></a>

#### \_\_call_\_(path: PyOSDesign, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(path: PyOSDesignContainer, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignExporterJson.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignExporterJson.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignExporterJson.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2553510>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignExporterJson.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignExporterJson.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignExporterJson.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignExporterJson.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignExporterJson.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignExporterJson.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignExporterJson.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignExporterJson.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignExporterJson.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignExporterJson.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignExporterJson.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignExporterJson.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignExporterJson.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignExporterJson.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignExporterJson.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignExporterJson.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignExporterJson.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignExporterJson.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignExporterJson.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignExporterJson.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignExporterJson.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignExporterOIA"></a>

## *class* py_os_design.DesignExporterOIA

Bases: [`DesignExporterGeneric`](#py_os_design.DesignExporterGeneric)

<a id="py_os_design.DesignExporterOIA.__call__"></a>

#### \_\_call_\_(path: PyOSDesign, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(path: PyOSDesignContainer, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignExporterOIA.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignExporterOIA.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignExporterOIA.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x25527a0>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignExporterOIA.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignExporterOIA.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignExporterOIA.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignExporterOIA.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignExporterOIA.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignExporterOIA.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignExporterOIA.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignExporterOIA.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignExporterOIA.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignExporterOIA.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignExporterOIA.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignExporterOIA.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignExporterOIA.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignExporterOIA.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignExporterOIA.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignExporterOIA.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignExporterOIA.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignExporterOIA.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignExporterOIA.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignExporterOIA.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignExporterOIA.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignImporterCSV"></a>

## *class* py_os_design.DesignImporterCSV

Bases: [`DesignImporterGeneric`](#py_os_design.DesignImporterGeneric)

<a id="py_os_design.DesignImporterCSV.__call__"></a>

#### \_\_call_\_(inputs: PyOSDesign, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(inputs: PyOSDesignContainer, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignImporterCSV.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignImporterCSV.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignImporterCSV.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x25514f0>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignImporterCSV.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignImporterCSV.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignImporterCSV.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignImporterCSV.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignImporterCSV.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignImporterCSV.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignImporterCSV.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignImporterCSV.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignImporterCSV.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignImporterCSV.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignImporterCSV.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignImporterCSV.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignImporterCSV.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignImporterCSV.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignImporterCSV.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignImporterCSV.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignImporterCSV.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignImporterCSV.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignImporterCSV.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignImporterCSV.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignImporterCSV.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignImporterGeneric"></a>

## *class* py_os_design.DesignImporterGeneric

Bases: `instance`

<a id="py_os_design.DesignImporterGeneric.__call__"></a>

#### \_\_call_\_(inputs: PyOSDesign, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(inputs: PyOSDesignContainer, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignImporterGeneric.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignImporterGeneric.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignImporterGeneric.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, '_\_call_\_': <Boost.Python.function object at 0x2550720>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignImporterGeneric.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignImporterGeneric.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignImporterGeneric.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignImporterGeneric.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignImporterGeneric.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignImporterGeneric.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignImporterGeneric.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignImporterGeneric.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignImporterGeneric.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_os_design.DesignImporterGeneric.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignImporterGeneric.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignImporterGeneric.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignImporterGeneric.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignImporterGeneric.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignImporterGeneric.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignImporterGeneric.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignImporterGeneric.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignImporterGeneric.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignImporterGeneric.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignImporterGeneric.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignImporterGeneric.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignImporterJson"></a>

## *class* py_os_design.DesignImporterJson

Bases: [`DesignImporterGeneric`](#py_os_design.DesignImporterGeneric)

<a id="py_os_design.DesignImporterJson.__call__"></a>

#### \_\_call_\_(inputs: PyOSDesign, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(inputs: PyOSDesignContainer, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignImporterJson.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignImporterJson.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignImporterJson.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2551b90>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignImporterJson.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignImporterJson.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignImporterJson.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignImporterJson.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignImporterJson.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignImporterJson.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignImporterJson.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignImporterJson.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignImporterJson.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignImporterJson.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignImporterJson.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignImporterJson.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignImporterJson.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignImporterJson.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignImporterJson.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignImporterJson.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignImporterJson.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignImporterJson.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignImporterJson.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignImporterJson.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignImporterJson.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignImporterOIA"></a>

## *class* py_os_design.DesignImporterOIA

Bases: [`DesignImporterGeneric`](#py_os_design.DesignImporterGeneric)

<a id="py_os_design.DesignImporterOIA.__call__"></a>

#### \_\_call_\_(inputs: PyOSDesign, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

#### \_\_call_\_(inputs: PyOSDesignContainer, criteria: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)path, (stdcpp_python_export.Path)logger) → bool

<a id="py_os_design.DesignImporterOIA.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.DesignImporterOIA.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignImporterOIA.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2550e20>, '_\_annotations_\_': {}})*

<a id="py_os_design.DesignImporterOIA.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignImporterOIA.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignImporterOIA.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.DesignImporterOIA.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignImporterOIA.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignImporterOIA.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignImporterOIA.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignImporterOIA.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignImporterOIA.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignImporterOIA.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignImporterOIA.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignImporterOIA.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignImporterOIA.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignImporterOIA.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignImporterOIA.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignImporterOIA.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignImporterOIA.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignImporterOIA.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.DesignImporterOIA.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignImporterOIA.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignImporterOIA.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.DesignRunStatus"></a>

## *class* py_os_design.DesignRunStatus

Bases: `enum`

**Enumeration**

<a id="py_os_design.DesignRunStatus.AWAITING"></a>

#### AWAITING *= py_os_design.DesignRunStatus.AWAITING*

<a id="py_os_design.DesignRunStatus.DONE"></a>

#### DONE *= py_os_design.DesignRunStatus.DONE*

<a id="py_os_design.DesignRunStatus.INPROCESS"></a>

#### INPROCESS *= py_os_design.DesignRunStatus.INPROCESS*

<a id="py_os_design.DesignRunStatus.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_design.DesignRunStatus.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_design.DesignRunStatus.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_design.DesignRunStatus.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_design.DesignRunStatus.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_design.DesignRunStatus.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_design.DesignRunStatus.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignRunStatus.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignRunStatus.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_design.DesignRunStatus.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignRunStatus.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_design.DesignRunStatus.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_design.DesignRunStatus.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_design.DesignRunStatus.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_design.DesignRunStatus.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignRunStatus.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignRunStatus.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_design.DesignRunStatus.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignRunStatus.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignRunStatus.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignRunStatus.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_design.DesignRunStatus.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignRunStatus.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignRunStatus.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_design.DesignRunStatus.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_design.DesignRunStatus.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignRunStatus.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_design.DesignRunStatus.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignRunStatus.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_design.DesignRunStatus.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_design.DesignRunStatus.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignRunStatus.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_design.DesignRunStatus.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignRunStatus.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_design.DesignRunStatus.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_design.DesignRunStatus.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_design.DesignRunStatus.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_design.DesignRunStatus.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_design.DesignRunStatus.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_design.DesignRunStatus.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_design.DesignRunStatus.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignRunStatus.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignRunStatus.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_design.DesignRunStatus.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_design.DesignRunStatus.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_design.DesignRunStatus.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_design.DesignRunStatus.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_design.DesignRunStatus.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_design.DesignRunStatus.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_design.DesignRunStatus.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_design.DesignRunStatus.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_design.DesignRunStatus.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_design.DesignRunStatus.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_design.DesignRunStatus.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_design.DesignRunStatus.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignRunStatus.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_design.DesignRunStatus.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignRunStatus.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_design.DesignRunStatus.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignRunStatus.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_design.DesignRunStatus.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_design.DesignRunStatus.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_design.DesignRunStatus.as_integer_ratio"></a>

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

<a id="py_os_design.DesignRunStatus.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_design.DesignRunStatus.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_design.DesignRunStatus.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_design.DesignRunStatus.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_design.DesignRunStatus.from_bytes"></a>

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

<a id="py_os_design.DesignRunStatus.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_design.DesignRunStatus.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_design.DesignRunStatus.name"></a>

#### name

<a id="py_os_design.DesignRunStatus.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_design.DesignRunStatus.real"></a>

#### real

the real part of a complex number

<a id="py_os_design.DesignRunStatus.to_bytes"></a>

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

<a id="py_os_design.DesignStatus"></a>

## *class* py_os_design.DesignStatus

Bases: `enum`

**Enumeration**

<a id="py_os_design.DesignStatus.CRITERIA_FAIL"></a>

#### CRITERIA_FAIL *= py_os_design.DesignStatus.CRITERIA_FAIL*

<a id="py_os_design.DesignStatus.NO_FAIL"></a>

#### NO_FAIL *= py_os_design.DesignStatus.NO_FAIL*

<a id="py_os_design.DesignStatus.NO_SOLVER_FAIL"></a>

#### NO_SOLVER_FAIL *= py_os_design.DesignStatus.NO_SOLVER_FAIL*

<a id="py_os_design.DesignStatus.RESPONSE_NAN"></a>

#### RESPONSE_NAN *= py_os_design.DesignStatus.RESPONSE_NAN*

<a id="py_os_design.DesignStatus.SOLVER_FAIL"></a>

#### SOLVER_FAIL *= py_os_design.DesignStatus.SOLVER_FAIL*

<a id="py_os_design.DesignStatus.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_design.DesignStatus.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_design.DesignStatus.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_design.DesignStatus.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_design.DesignStatus.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_design.DesignStatus.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_design.DesignStatus.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.DesignStatus.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.DesignStatus.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_design.DesignStatus.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.DesignStatus.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_design.DesignStatus.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_design.DesignStatus.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_design.DesignStatus.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_design.DesignStatus.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.DesignStatus.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.DesignStatus.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_design.DesignStatus.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.DesignStatus.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.DesignStatus.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.DesignStatus.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_design.DesignStatus.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.DesignStatus.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.DesignStatus.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_design.DesignStatus.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_design.DesignStatus.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.DesignStatus.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_design.DesignStatus.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.DesignStatus.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_design.DesignStatus.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_design.DesignStatus.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.DesignStatus.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_design.DesignStatus.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.DesignStatus.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_design.DesignStatus.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_design.DesignStatus.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_design.DesignStatus.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_design.DesignStatus.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_design.DesignStatus.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_design.DesignStatus.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_design.DesignStatus.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.DesignStatus.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.DesignStatus.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_design.DesignStatus.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_design.DesignStatus.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_design.DesignStatus.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_design.DesignStatus.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_design.DesignStatus.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_design.DesignStatus.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_design.DesignStatus.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_design.DesignStatus.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_design.DesignStatus.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_design.DesignStatus.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_design.DesignStatus.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_design.DesignStatus.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.DesignStatus.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_design.DesignStatus.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.DesignStatus.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_design.DesignStatus.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.DesignStatus.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_design.DesignStatus.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_design.DesignStatus.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_design.DesignStatus.as_integer_ratio"></a>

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

<a id="py_os_design.DesignStatus.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_design.DesignStatus.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_design.DesignStatus.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_design.DesignStatus.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_design.DesignStatus.from_bytes"></a>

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

<a id="py_os_design.DesignStatus.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_design.DesignStatus.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_design.DesignStatus.name"></a>

#### name

<a id="py_os_design.DesignStatus.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_design.DesignStatus.real"></a>

#### real

the real part of a complex number

<a id="py_os_design.DesignStatus.to_bytes"></a>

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

<a id="py_os_design.EntryType"></a>

## *class* py_os_design.EntryType

Bases: `enum`

**Enumeration**

<a id="py_os_design.EntryType.BOOL"></a>

#### BOOL *= py_os_design.EntryType.BOOL*

<a id="py_os_design.EntryType.INTEGER"></a>

#### INTEGER *= py_os_design.EntryType.INTEGER*

<a id="py_os_design.EntryType.REAL"></a>

#### REAL *= py_os_design.EntryType.REAL*

<a id="py_os_design.EntryType.STRING"></a>

#### STRING *= py_os_design.EntryType.STRING*

<a id="py_os_design.EntryType.UNINITIALIZED"></a>

#### UNINITIALIZED *= py_os_design.EntryType.UNINITIALIZED*

<a id="py_os_design.EntryType.VARIANT"></a>

#### VARIANT *= py_os_design.EntryType.VARIANT*

<a id="py_os_design.EntryType.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_design.EntryType.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_design.EntryType.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_design.EntryType.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_design.EntryType.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_design.EntryType.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_design.EntryType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.EntryType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.EntryType.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_design.EntryType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.EntryType.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_design.EntryType.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_design.EntryType.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_design.EntryType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_design.EntryType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.EntryType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.EntryType.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_design.EntryType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.EntryType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.EntryType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.EntryType.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_design.EntryType.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.EntryType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.EntryType.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_design.EntryType.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_design.EntryType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.EntryType.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_design.EntryType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.EntryType.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_design.EntryType.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_design.EntryType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.EntryType.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_design.EntryType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.EntryType.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_design.EntryType.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_design.EntryType.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_design.EntryType.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_design.EntryType.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_design.EntryType.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_design.EntryType.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_design.EntryType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.EntryType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.EntryType.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_design.EntryType.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_design.EntryType.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_design.EntryType.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_design.EntryType.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_design.EntryType.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_design.EntryType.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_design.EntryType.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_design.EntryType.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_design.EntryType.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_design.EntryType.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_design.EntryType.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_design.EntryType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.EntryType.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_design.EntryType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.EntryType.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_design.EntryType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.EntryType.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_design.EntryType.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_design.EntryType.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_design.EntryType.as_integer_ratio"></a>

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

<a id="py_os_design.EntryType.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_design.EntryType.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_design.EntryType.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_design.EntryType.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_design.EntryType.from_bytes"></a>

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

<a id="py_os_design.EntryType.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_design.EntryType.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_design.EntryType.name"></a>

#### name

<a id="py_os_design.EntryType.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_design.EntryType.real"></a>

#### real

the real part of a complex number

<a id="py_os_design.EntryType.to_bytes"></a>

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

<a id="py_os_design.PyOSDesign"></a>

## *class* py_os_design.PyOSDesign

Bases: `instance`

Represents a single design in a DOE. Usually consists of parameters, responses, criteria and additional status information.

<a id="py_os_design.PyOSDesign.IsDuplicated"></a>

#### IsDuplicated() → bool

<a id="py_os_design.PyOSDesign.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.PyOSDesign.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.PyOSDesign.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Represents a single design in a DOE. Usually consists of parameters, responses, criteria and additional status information.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 384, '_\_init_\_': <Boost.Python.function object at 0x254e0d0>, 'set_parameters': <Boost.Python.function object at 0x254e150>, 'set_responses': <Boost.Python.function object at 0x254e1d0>, 'set_criteria': <Boost.Python.function object at 0x254e250>, 'add_status': <Boost.Python.function object at 0x254e2d0>, 'set_run_status': <Boost.Python.function object at 0x254e350>, 'set_awaiting': <Boost.Python.function object at 0x254e3d0>, 'is_awaiting': <Boost.Python.function object at 0x254e450>, 'is_done': <Boost.Python.function object at 0x254e4d0>, 'is_succeeded': <Boost.Python.function object at 0x254e550>, 'is_incomplete': <Boost.Python.function object at 0x254e5d0>, 'is_failed': <Boost.Python.function object at 0x254e650>, 'is_violated': <Boost.Python.function object at 0x254e6d0>, 'is_feasible': <Boost.Python.function object at 0x254e750>, 'IsDuplicated': <Boost.Python.function object at 0x254e7d0>, 'needs_reevaluation': <Boost.Python.function object at 0x254e850>, 'has_error_state': <Boost.Python.function object at 0x254e8d0>, 'is_active': <Boost.Python.function object at 0x254e950>, 'add_missing_parameters': <Boost.Python.function object at 0x254e9d0>, 'add_missing_criteria': <Boost.Python.function object at 0x254ea50>, 'add_missing_responses': <Boost.Python.function object at 0x254ead0>, 'dominates': <Boost.Python.function object at 0x254eb50>, 'get_design_leaf_number': <Boost.Python.function object at 0x254ebd0>, 'get_workflow_id': <Boost.Python.function object at 0x254ec50>, 'get_design_type': <Boost.Python.function object at 0x254ecd0>, 'get_algorithm_iteration': <Boost.Python.function object at 0x254ed50>, 'set_id': <Boost.Python.function object at 0x254edd0>, 'set_workflow_id': <Boost.Python.function object at 0x254ee50>, 'set_duplication': <Boost.Python.function object at 0x254eed0>, 'set_design_type': <Boost.Python.function object at 0x254ef50>, 'get_parameters': <Boost.Python.function object at 0x254efd0>, 'get_responses': <Boost.Python.function object at 0x254f050>, 'get_criteria': <Boost.Python.function object at 0x254f0d0>, 'get_status': <Boost.Python.function object at 0x254f150>, 'get_id': <Boost.Python.function object at 0x254f1d0>, 'set_number': <Boost.Python.function object at 0x254f250>, 'get_run_status': <Boost.Python.function object at 0x254f2d0>, 'SetParameters': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetResponses': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetCriteria': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'AddStatus': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetRunStatus': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetAwaiting': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsAwaiting': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsDone': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsComplete': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'is_complete': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsIncomplete': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsViolated': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'HasEverythingFailed': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'has_everything_failed': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'NeedsReevaluation': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'HasErrorState': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsActive': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'AddMissingParameters': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'AddMissingCriteria': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'AddMissingResponses': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'Dominates': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetDesignLeafNumber': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetWorkflowId': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetDesignType': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetAlgorithmIteration': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetId': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetWorkflowId': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetDuplication': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetDesignType': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetParameters': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetResponses': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetCriteria': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetStatus': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetId': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetNumber': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_os_design.PyOSDesign.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.PyOSDesign.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.PyOSDesign.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.PyOSDesign.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.PyOSDesign.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.PyOSDesign.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.PyOSDesign.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.PyOSDesign.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.PyOSDesign.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.PyOSDesign.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.PyOSDesign.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.PyOSDesign.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.PyOSDesign.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.PyOSDesign.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.PyOSDesign.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.PyOSDesign.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.PyOSDesign.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.PyOSDesign.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.PyOSDesign.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.PyOSDesign.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.PyOSDesign.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.PyOSDesign.add_missing_criteria"></a>

#### add_missing_criteria(reference: [PyOSDesign](#py_os_design.PyOSDesign))

Add criteria from reference that are not defined in self.

<a id="py_os_design.PyOSDesign.add_missing_parameters"></a>

#### add_missing_parameters(reference: [PyOSDesign](#py_os_design.PyOSDesign))

Add parameters from reference that are not defined in self.

<a id="py_os_design.PyOSDesign.add_missing_responses"></a>

#### add_missing_responses(reference: [PyOSDesign](#py_os_design.PyOSDesign))

Add responses from reference that are not defined in self.

<a id="py_os_design.PyOSDesign.add_status"></a>

#### add_status(status: [RunInfoMeta](#py_os_design.RunInfoMeta))

<a id="py_os_design.PyOSDesign.dominates"></a>

#### dominates(design: [PyOSDesign](#py_os_design.PyOSDesign)) → bool

Whether the provided design dominates this design regarding fulfilment of criteria.

<a id="py_os_design.PyOSDesign.get_algorithm_iteration"></a>

#### get_algorithm_iteration() → int

<a id="py_os_design.PyOSDesign.get_design_leaf_number"></a>

#### get_design_leaf_number() → int

Return the leaf number of the design’s ID.

<a id="py_os_design.PyOSDesign.get_parameters"></a>

#### get_parameters() → [PyOSDesignPoint](#py_os_design.PyOSDesignPoint)

```python
for name, value in design.get_parameters():
    print(name, value.get())
```

<a id="py_os_design.PyOSDesign.get_responses"></a>

#### get_responses() → [PyOSDesignPoint](#py_os_design.PyOSDesignPoint)

```python
for name, value in design.get_responses():
    print(name, value.get_scalar())
```

<a id="py_os_design.PyOSDesign.get_run_status"></a>

#### get_run_status() → [DesignRunStatus](#py_os_design.DesignRunStatus)

<a id="py_os_design.PyOSDesign.get_status"></a>

#### get_status() → [RunInfoContainer](#py_os_design.RunInfoContainer)

<a id="py_os_design.PyOSDesign.has_error_state"></a>

#### has_error_state() → bool

<a id="py_os_design.PyOSDesign.is_active"></a>

#### is_active() → bool

<a id="py_os_design.PyOSDesign.is_awaiting"></a>

#### is_awaiting() → bool

<a id="py_os_design.PyOSDesign.is_done"></a>

#### is_done() → bool

<a id="py_os_design.PyOSDesign.is_failed"></a>

#### is_failed() → bool

<a id="py_os_design.PyOSDesign.is_feasible"></a>

#### is_feasible() → object

Return True if the design is feasible. Return False if it is not. Return None if feasibility is unknown.

<a id="py_os_design.PyOSDesign.is_incomplete"></a>

#### is_incomplete() → bool

<a id="py_os_design.PyOSDesign.is_succeeded"></a>

#### is_succeeded() → bool

<a id="py_os_design.PyOSDesign.is_violated"></a>

#### is_violated() → bool

<a id="py_os_design.PyOSDesign.needs_reevaluation"></a>

#### needs_reevaluation() → bool

<a id="py_os_design.PyOSDesign.set_awaiting"></a>

#### set_awaiting()

<a id="py_os_design.PyOSDesign.set_criteria"></a>

#### set_criteria()

<a id="py_os_design.PyOSDesign.set_design_type"></a>

#### set_design_type()

<a id="py_os_design.PyOSDesign.set_duplication"></a>

#### set_duplication()

Specifiy a duplicate of this design.

<a id="py_os_design.PyOSDesign.set_id"></a>

#### set_id()

<a id="py_os_design.PyOSDesign.set_number"></a>

#### set_number(number: int)

<a id="py_os_design.PyOSDesign.set_parameters"></a>

#### set_parameters(parameters: [PyOSDesignPoint](#py_os_design.PyOSDesignPoint))

```python
design = PyOSDesign()
params = PyOSDesignPoint()
params.add("input", 5)
design.set_parameters(params)
```

<a id="py_os_design.PyOSDesign.set_responses"></a>

#### set_responses(responses: [PyOSDesignPoint](#py_os_design.PyOSDesignPoint))

```python
design = PyOSDesign()
responses = PyOSDesignPoint()
responses.add("output", 200)
design.set_responses(responses)
```

<a id="py_os_design.PyOSDesign.set_run_status"></a>

#### set_run_status(status: [DesignRunStatus](#py_os_design.DesignRunStatus))

<a id="py_os_design.PyOSDesign.set_workflow_id"></a>

#### set_workflow_id()

<a id="py_os_design.PyOSDesignContainer"></a>

## *class* py_os_design.PyOSDesignContainer

Bases: `instance`

Provides access to designs within a DOE

```python
for des in design_container:
    print(des.is_succeeded())
```

<a id="py_os_design.PyOSDesignContainer.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.PyOSDesignContainer.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.PyOSDesignContainer.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Provides access to designs within a DOE\\n\\nExample:\\n\\nfor des in design_container:\\n    print(des.is_succeeded())', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x254faf0>, '_\_iter_\_': <Boost.Python.function object at 0x254fb80>, '_\_len_\_': <Boost.Python.function object at 0x254fc00>, 'push_back': <Boost.Python.function object at 0x254fc80>, 'has_design': <Boost.Python.function object at 0x254fd80>, 'get_design': <Boost.Python.function object at 0x254fe80>, 'rename_parameter': <Boost.Python.function object at 0x254ff00>, 'rename_response': <Boost.Python.function object at 0x254ff80>, 'append_designs': <Boost.Python.function object at 0x2550000>, 'set_design_awaiting': <Boost.Python.function object at 0x2550080>, 'set_designs_done': <Boost.Python.function object at 0x2550100>, 'get_best_designs': <Boost.Python.function object at 0x2550180>, 'RenameParameter': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'RenameResponse': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'AppendDesigns': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetDesignAwaiting': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetDesignsDone': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetBestDesigns': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_os_design.PyOSDesignContainer.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.PyOSDesignContainer.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.PyOSDesignContainer.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.PyOSDesignContainer.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.PyOSDesignContainer.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.PyOSDesignContainer.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.PyOSDesignContainer.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.PyOSDesignContainer.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.PyOSDesignContainer.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.PyOSDesignContainer.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.PyOSDesignContainer.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_os_design.PyOSDesignContainer.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.PyOSDesignContainer.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.PyOSDesignContainer.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.PyOSDesignContainer.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.PyOSDesignContainer.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.PyOSDesignContainer.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.PyOSDesignContainer.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.PyOSDesignContainer.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.PyOSDesignContainer.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.PyOSDesignContainer.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.PyOSDesignContainer.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.PyOSDesignContainer.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.PyOSDesignContainer.append_designs"></a>

#### append_designs(designs: [PyOSDesignContainer](#py_os_design.PyOSDesignContainer))

<a id="py_os_design.PyOSDesignContainer.get_best_designs"></a>

#### get_best_designs() → [PyOSDesignContainer](#py_os_design.PyOSDesignContainer)

<a id="py_os_design.PyOSDesignContainer.get_design"></a>

#### get_design((id.HID)id) → [PyOSDesign](#py_os_design.PyOSDesign)

<a id="py_os_design.PyOSDesignContainer.has_design"></a>

#### has_design((id.HID)id) → bool

<a id="py_os_design.PyOSDesignContainer.push_back"></a>

#### push_back(design: [PyOSDesign](#py_os_design.PyOSDesign))

<a id="py_os_design.PyOSDesignContainer.rename_parameter"></a>

#### rename_parameter(from: str, to: str, adapt_criteria: bool)

<a id="py_os_design.PyOSDesignContainer.rename_response"></a>

#### rename_response(from: str, to: str, adapt_criteria: bool)

<a id="py_os_design.PyOSDesignContainer.set_design_awaiting"></a>

#### set_design_awaiting()

<a id="py_os_design.PyOSDesignContainer.set_designs_done"></a>

#### set_designs_done(, force: bool=False])

<a id="py_os_design.PyOSDesignEntry"></a>

## *class* py_os_design.PyOSDesignEntry

Bases: `instance`

Wraps a single entry as part of a design.

```python
entry = PyOSDesignEntry(3.5)
entry.get_scalar().real
```

<a id="py_os_design.PyOSDesignEntry.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.PyOSDesignEntry.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.PyOSDesignEntry.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Wraps a single entry as part of a design.\\n\\nExample:\\n\\nentry = PyOSDesignEntry(3.5)\\nentry.get_scalar().real', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 80, '_\_init_\_': <Boost.Python.function object at 0x254ae60>, 'get': <Boost.Python.function object at 0x254aee0>, 'is_scalar': <Boost.Python.function object at 0x254af60>, 'get_scalar': <Boost.Python.function object at 0x254afe0>, 'get_variant': <Boost.Python.function object at 0x254b060>, 'get_domain_type': <Boost.Python.function object at 0x254b0e0>, 'is_uninitialized': <Boost.Python.function object at 0x254b160>, 'is_nan': <Boost.Python.function object at 0x254b1e0>, 'is_inf': <Boost.Python.function object at 0x254b260>, 'size': <Boost.Python.function object at 0x254b2e0>, 'IsScalar': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetScalar': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetVariant': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetDomainType': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsUninitialized': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsNaN': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsInf': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'Size': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_os_design.PyOSDesignEntry.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.PyOSDesignEntry.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.PyOSDesignEntry.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.PyOSDesignEntry.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.PyOSDesignEntry.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.PyOSDesignEntry.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.PyOSDesignEntry.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.PyOSDesignEntry.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.PyOSDesignEntry.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: object) → object

#### \_\_init_\_(arg2: [UninitializedType](#py_os_design.UninitializedType))

#### \_\_init_\_()

[1] Create a design entry by passing a builtin Python type. Accepted types are str, int, bool and float.

<a id="py_os_design.PyOSDesignEntry.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.PyOSDesignEntry.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.PyOSDesignEntry.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.PyOSDesignEntry.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.PyOSDesignEntry.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.PyOSDesignEntry.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.PyOSDesignEntry.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.PyOSDesignEntry.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.PyOSDesignEntry.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.PyOSDesignEntry.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.PyOSDesignEntry.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.PyOSDesignEntry.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.PyOSDesignEntry.get"></a>

#### get() → object

Extract as Python bultin type.

<a id="py_os_design.PyOSDesignEntry.get_domain_type"></a>

#### get_domain_type() → [EntryType](#py_os_design.EntryType)

Get the entry’s domain type.

<a id="py_os_design.PyOSDesignEntry.get_scalar"></a>

#### get_scalar() → complex

Try to extract as scalar.

<a id="py_os_design.PyOSDesignEntry.is_inf"></a>

#### is_inf() → bool

Whether the value is infinity.

<a id="py_os_design.PyOSDesignEntry.is_nan"></a>

#### is_nan() → bool

Whether the value is NaN.

<a id="py_os_design.PyOSDesignEntry.is_scalar"></a>

#### is_scalar() → bool

Whether entry is scalar.

<a id="py_os_design.PyOSDesignEntry.is_uninitialized"></a>

#### is_uninitialized() → bool

Whether the entry is not initialized with a value.

<a id="py_os_design.PyOSDesignEntry.size"></a>

#### size() → int

Get the entry’s size in case it is non-scalar.

<a id="py_os_design.PyOSDesignEntryVec"></a>

## *class* py_os_design.PyOSDesignEntryVec

Bases: `instance`

Array of design entries.

<a id="py_os_design.PyOSDesignEntryVec.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.PyOSDesignEntryVec.__contains__"></a>

#### \_\_contains_\_(arg2: object) → bool

<a id="py_os_design.PyOSDesignEntryVec.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.PyOSDesignEntryVec.__delitem__"></a>

#### \_\_delitem_\_(arg2: object)

<a id="py_os_design.PyOSDesignEntryVec.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Array of design entries.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x254b910>, '_\_len_\_': <Boost.Python.function object at 0x254b990>, '_\_setitem_\_': <Boost.Python.function object at 0x254ba10>, '_\_delitem_\_': <Boost.Python.function object at 0x254ba90>, '_\_getitem_\_': <Boost.Python.function object at 0x254bb10>, '_\_contains_\_': <Boost.Python.function object at 0x254bb90>, '_\_iter_\_': <Boost.Python.function object at 0x254bc20>, 'append': <Boost.Python.function object at 0x254bca0>, 'extend': <Boost.Python.function object at 0x254bd20>, 'size': <Boost.Python.function object at 0x254bda0>, 'push_back': <Boost.Python.function object at 0x254be20>, '_\_annotations_\_': {}})*

<a id="py_os_design.PyOSDesignEntryVec.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.PyOSDesignEntryVec.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.PyOSDesignEntryVec.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.PyOSDesignEntryVec.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.PyOSDesignEntryVec.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.PyOSDesignEntryVec.__getitem__"></a>

#### \_\_getitem_\_(arg2: object) → object

<a id="py_os_design.PyOSDesignEntryVec.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.PyOSDesignEntryVec.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.PyOSDesignEntryVec.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.PyOSDesignEntryVec.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.PyOSDesignEntryVec.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.PyOSDesignEntryVec.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_os_design.PyOSDesignEntryVec.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.PyOSDesignEntryVec.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.PyOSDesignEntryVec.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.PyOSDesignEntryVec.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.PyOSDesignEntryVec.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.PyOSDesignEntryVec.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.PyOSDesignEntryVec.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.PyOSDesignEntryVec.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.PyOSDesignEntryVec.__setitem__"></a>

#### \_\_setitem_\_(arg2: object, arg3: object)

<a id="py_os_design.PyOSDesignEntryVec.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.PyOSDesignEntryVec.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.PyOSDesignEntryVec.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.PyOSDesignEntryVec.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.PyOSDesignEntryVec.append"></a>

#### append(arg2: object)

<a id="py_os_design.PyOSDesignEntryVec.extend"></a>

#### extend(arg2: object)

<a id="py_os_design.PyOSDesignEntryVec.push_back"></a>

#### push_back(arg2: [PyOSDesignEntry](#py_os_design.PyOSDesignEntry))

<a id="py_os_design.PyOSDesignEntryVec.size"></a>

#### size() → int

<a id="py_os_design.PyOSDesignPoint"></a>

## *class* py_os_design.PyOSDesignPoint

Bases: `instance`

Collection of design entries keyed by name.

```python
dp = PyOSDesignPoint()
dp.add("param_01", 3.5)
dp.add("param_02", PyOSDesignEntry(4.5))
```

<a id="py_os_design.PyOSDesignPoint.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.PyOSDesignPoint.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.PyOSDesignPoint.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Collection of design entries keyed by name.\\n\\nExample:\\n\\ndp = PyOSDesignPoint()\\ndp.add("param_01", 3.5)\\ndp.add("param_02", PyOSDesignEntry(4.5))\\n', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 112, '_\_init_\_': <Boost.Python.function object at 0x254c3a0>, '_\_iter_\_': <Boost.Python.function object at 0x254c430>, '_\_getitem_\_': <Boost.Python.function object at 0x254c4b0>, '_\_setitem_\_': <Boost.Python.function object at 0x254c530>, '_\_len_\_': <Boost.Python.function object at 0x254c5b0>, 'add': <Boost.Python.function object at 0x254c730>, '_\_annotations_\_': {}})*

<a id="py_os_design.PyOSDesignPoint.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.PyOSDesignPoint.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.PyOSDesignPoint.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.PyOSDesignPoint.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.PyOSDesignPoint.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.PyOSDesignPoint.__getitem__"></a>

#### \_\_getitem_\_(arg2: str) → [PyOSDesignEntry](#py_os_design.PyOSDesignEntry)

<a id="py_os_design.PyOSDesignPoint.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.PyOSDesignPoint.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.PyOSDesignPoint.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.PyOSDesignPoint.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.PyOSDesignPoint.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.PyOSDesignPoint.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_os_design.PyOSDesignPoint.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.PyOSDesignPoint.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.PyOSDesignPoint.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.PyOSDesignPoint.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.PyOSDesignPoint.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.PyOSDesignPoint.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.PyOSDesignPoint.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.PyOSDesignPoint.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.PyOSDesignPoint.__setitem__"></a>

#### \_\_setitem_\_(arg2: str) → [PyOSDesignEntry](#py_os_design.PyOSDesignEntry)

<a id="py_os_design.PyOSDesignPoint.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.PyOSDesignPoint.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.PyOSDesignPoint.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.PyOSDesignPoint.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.PyOSDesignPoint.add"></a>

#### add(name: str, value: object)

#### add(name: str, (pyvariant.VariantD)value)

#### add(name: str, value: [PyOSDesignEntry](#py_os_design.PyOSDesignEntry))

[0] Extend design point using a Python builtin type. Accepted types are str, int, bool and float.

[1] Extend design point using an optiSLang variant.

[2] Extend design point using a design entry.

<a id="py_os_design.PyOSDesignPointContainer"></a>

## *class* py_os_design.PyOSDesignPointContainer

Bases: `instance`

Array of design points.

<a id="py_os_design.PyOSDesignPointContainer.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.PyOSDesignPointContainer.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.PyOSDesignPointContainer.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Array of design points.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x254ccb0>, '_\_iter_\_': <Boost.Python.function object at 0x254cd40>, '_\_len_\_': <Boost.Python.function object at 0x254cdc0>, 'push_back': <Boost.Python.function object at 0x254ce40>, '_\_annotations_\_': {}})*

<a id="py_os_design.PyOSDesignPointContainer.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.PyOSDesignPointContainer.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.PyOSDesignPointContainer.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.PyOSDesignPointContainer.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.PyOSDesignPointContainer.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.PyOSDesignPointContainer.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.PyOSDesignPointContainer.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.PyOSDesignPointContainer.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.PyOSDesignPointContainer.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.PyOSDesignPointContainer.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.PyOSDesignPointContainer.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_os_design.PyOSDesignPointContainer.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.PyOSDesignPointContainer.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.PyOSDesignPointContainer.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.PyOSDesignPointContainer.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.PyOSDesignPointContainer.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.PyOSDesignPointContainer.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.PyOSDesignPointContainer.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.PyOSDesignPointContainer.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.PyOSDesignPointContainer.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.PyOSDesignPointContainer.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.PyOSDesignPointContainer.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.PyOSDesignPointContainer.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.PyOSDesignPointContainer.push_back"></a>

#### push_back(arg2: [PyOSDesignPoint](#py_os_design.PyOSDesignPoint))

<a id="py_os_design.PyParameters"></a>

## py_os_design.PyParameters

alias of [`PyOSDesignPoint`](#py_os_design.PyOSDesignPoint)

<a id="py_os_design.PyResponses"></a>

## py_os_design.PyResponses

alias of [`PyOSDesignPoint`](#py_os_design.PyOSDesignPoint)

<a id="py_os_design.RunInfoContainer"></a>

## *class* py_os_design.RunInfoContainer

Bases: `instance`

<a id="py_os_design.RunInfoContainer.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.RunInfoContainer.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.RunInfoContainer.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x254d940>, '_\_iter_\_': <Boost.Python.function object at 0x254d9d0>, '_\_len_\_': <Boost.Python.function object at 0x254da50>, 'add_run_info': <Boost.Python.function object at 0x254dad0>, 'succeeded': <Boost.Python.function object at 0x254db50>, 'AddRunInfo': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'Succeeded': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_os_design.RunInfoContainer.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.RunInfoContainer.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.RunInfoContainer.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.RunInfoContainer.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.RunInfoContainer.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.RunInfoContainer.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.RunInfoContainer.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.RunInfoContainer.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.RunInfoContainer.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.RunInfoContainer.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.RunInfoContainer.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_os_design.RunInfoContainer.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.RunInfoContainer.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.RunInfoContainer.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.RunInfoContainer.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.RunInfoContainer.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.RunInfoContainer.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.RunInfoContainer.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.RunInfoContainer.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.RunInfoContainer.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.RunInfoContainer.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.RunInfoContainer.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.RunInfoContainer.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.RunInfoContainer.add_run_info"></a>

#### add_run_info(arg2: [RunInfoMeta](#py_os_design.RunInfoMeta))

<a id="py_os_design.RunInfoContainer.succeeded"></a>

#### succeeded() → bool

<a id="py_os_design.RunInfoMeta"></a>

## *class* py_os_design.RunInfoMeta

Bases: `instance`

<a id="py_os_design.RunInfoMeta.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.RunInfoMeta.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.RunInfoMeta.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 120, '_\_init_\_': <Boost.Python.function object at 0x254d3c0>, '_\_annotations_\_': {}})*

<a id="py_os_design.RunInfoMeta.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.RunInfoMeta.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.RunInfoMeta.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.RunInfoMeta.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.RunInfoMeta.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.RunInfoMeta.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.RunInfoMeta.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.RunInfoMeta.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.RunInfoMeta.__init__"></a>

#### \_\_init_\_(arg2: [DesignStatus](#py_os_design.DesignStatus))

<a id="py_os_design.RunInfoMeta.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.RunInfoMeta.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.RunInfoMeta.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.RunInfoMeta.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.RunInfoMeta.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.RunInfoMeta.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.RunInfoMeta.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.RunInfoMeta.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.RunInfoMeta.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.RunInfoMeta.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.RunInfoMeta.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.RunInfoMeta.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportAdditionalDimension"></a>

## *class* py_os_design.TextImportAdditionalDimension

Bases: `instance`

Additional dimension item.

<a id="py_os_design.TextImportAdditionalDimension.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportAdditionalDimension.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportAdditionalDimension.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Additional dimension item.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 88, '_\_init_\_': <Boost.Python.function object at 0x2556fa0>, 'name': <property object>, 'expression': <property object>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportAdditionalDimension.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportAdditionalDimension.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportAdditionalDimension.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportAdditionalDimension.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportAdditionalDimension.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportAdditionalDimension.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportAdditionalDimension.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportAdditionalDimension.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportAdditionalDimension.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

<a id="py_os_design.TextImportAdditionalDimension.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportAdditionalDimension.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportAdditionalDimension.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportAdditionalDimension.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportAdditionalDimension.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportAdditionalDimension.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportAdditionalDimension.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportAdditionalDimension.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportAdditionalDimension.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportAdditionalDimension.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportAdditionalDimension.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportAdditionalDimension.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportAdditionalDimension.expression"></a>

#### *property* expression

Expression for the additional dimension.

<a id="py_os_design.TextImportAdditionalDimension.name"></a>

#### *property* name

Name of the dimension to be added.

<a id="py_os_design.TextImportAdditionalDimensionVector"></a>

## *class* py_os_design.TextImportAdditionalDimensionVector

Bases: `instance`

<a id="py_os_design.TextImportAdditionalDimensionVector.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportAdditionalDimensionVector.__contains__"></a>

#### \_\_contains_\_(arg2: object) → bool

<a id="py_os_design.TextImportAdditionalDimensionVector.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportAdditionalDimensionVector.__delitem__"></a>

#### \_\_delitem_\_(arg2: object)

<a id="py_os_design.TextImportAdditionalDimensionVector.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x2557720>, '_\_len_\_': <Boost.Python.function object at 0x25577a0>, '_\_setitem_\_': <Boost.Python.function object at 0x2557820>, '_\_delitem_\_': <Boost.Python.function object at 0x25578a0>, '_\_getitem_\_': <Boost.Python.function object at 0x2557920>, '_\_contains_\_': <Boost.Python.function object at 0x25579a0>, '_\_iter_\_': <Boost.Python.function object at 0x2557c40>, 'append': <Boost.Python.function object at 0x2557ab0>, 'extend': <Boost.Python.function object at 0x2557b30>, 'size': <Boost.Python.function object at 0x2557bb0>, 'push_back': <Boost.Python.function object at 0x2557cc0>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportAdditionalDimensionVector.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportAdditionalDimensionVector.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportAdditionalDimensionVector.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportAdditionalDimensionVector.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportAdditionalDimensionVector.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportAdditionalDimensionVector.__getitem__"></a>

#### \_\_getitem_\_(arg2: object) → object

<a id="py_os_design.TextImportAdditionalDimensionVector.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportAdditionalDimensionVector.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportAdditionalDimensionVector.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportAdditionalDimensionVector.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.TextImportAdditionalDimensionVector.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportAdditionalDimensionVector.__iter__"></a>

#### \_\_iter_\_() → object

#### \_\_iter_\_() → object

<a id="py_os_design.TextImportAdditionalDimensionVector.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportAdditionalDimensionVector.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.TextImportAdditionalDimensionVector.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportAdditionalDimensionVector.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportAdditionalDimensionVector.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportAdditionalDimensionVector.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportAdditionalDimensionVector.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportAdditionalDimensionVector.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportAdditionalDimensionVector.__setitem__"></a>

#### \_\_setitem_\_(arg2: object, arg3: object)

<a id="py_os_design.TextImportAdditionalDimensionVector.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportAdditionalDimensionVector.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportAdditionalDimensionVector.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportAdditionalDimensionVector.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportAdditionalDimensionVector.append"></a>

#### append(arg2: object)

<a id="py_os_design.TextImportAdditionalDimensionVector.extend"></a>

#### extend(arg2: object)

<a id="py_os_design.TextImportAdditionalDimensionVector.push_back"></a>

#### push_back(arg2: [TextImportAdditionalDimension](#py_os_design.TextImportAdditionalDimension))

<a id="py_os_design.TextImportAdditionalDimensionVector.size"></a>

#### size() → int

<a id="py_os_design.TextImportDataType"></a>

## *class* py_os_design.TextImportDataType

Bases: `enum`

**Enumeration**

<a id="py_os_design.TextImportDataType.AutoDetect"></a>

#### AutoDetect *= py_os_design.TextImportDataType.AutoDetect*

<a id="py_os_design.TextImportDataType.Bool"></a>

#### Bool *= py_os_design.TextImportDataType.Bool*

<a id="py_os_design.TextImportDataType.Integer"></a>

#### Integer *= py_os_design.TextImportDataType.Integer*

<a id="py_os_design.TextImportDataType.Real"></a>

#### Real *= py_os_design.TextImportDataType.Real*

<a id="py_os_design.TextImportDataType.String"></a>

#### String *= py_os_design.TextImportDataType.String*

<a id="py_os_design.TextImportDataType.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_design.TextImportDataType.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_design.TextImportDataType.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_design.TextImportDataType.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_design.TextImportDataType.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_design.TextImportDataType.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_design.TextImportDataType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportDataType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportDataType.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_design.TextImportDataType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportDataType.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_design.TextImportDataType.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_design.TextImportDataType.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_design.TextImportDataType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_design.TextImportDataType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportDataType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportDataType.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_design.TextImportDataType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportDataType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportDataType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportDataType.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_design.TextImportDataType.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.TextImportDataType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportDataType.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_design.TextImportDataType.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_design.TextImportDataType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportDataType.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_design.TextImportDataType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportDataType.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_design.TextImportDataType.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_design.TextImportDataType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportDataType.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_design.TextImportDataType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportDataType.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_design.TextImportDataType.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_design.TextImportDataType.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_design.TextImportDataType.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_design.TextImportDataType.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_design.TextImportDataType.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_design.TextImportDataType.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_design.TextImportDataType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportDataType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportDataType.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_design.TextImportDataType.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_design.TextImportDataType.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_design.TextImportDataType.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_design.TextImportDataType.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_design.TextImportDataType.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_design.TextImportDataType.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_design.TextImportDataType.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_design.TextImportDataType.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_design.TextImportDataType.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_design.TextImportDataType.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_design.TextImportDataType.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_design.TextImportDataType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportDataType.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_design.TextImportDataType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportDataType.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_design.TextImportDataType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportDataType.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_design.TextImportDataType.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_design.TextImportDataType.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_design.TextImportDataType.as_integer_ratio"></a>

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

<a id="py_os_design.TextImportDataType.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_design.TextImportDataType.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_design.TextImportDataType.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_design.TextImportDataType.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_design.TextImportDataType.from_bytes"></a>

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

<a id="py_os_design.TextImportDataType.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_design.TextImportDataType.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_design.TextImportDataType.name"></a>

#### name

<a id="py_os_design.TextImportDataType.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_design.TextImportDataType.real"></a>

#### real

the real part of a complex number

<a id="py_os_design.TextImportDataType.to_bytes"></a>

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

<a id="py_os_design.TextImportDesignFilterType"></a>

## *class* py_os_design.TextImportDesignFilterType

Bases: `enum`

**Enumeration**

<a id="py_os_design.TextImportDesignFilterType.DontImport"></a>

#### DontImport *= py_os_design.TextImportDesignFilterType.DontImport*

<a id="py_os_design.TextImportDesignFilterType.ImportAsActivated"></a>

#### ImportAsActivated *= py_os_design.TextImportDesignFilterType.ImportAsActivated*

<a id="py_os_design.TextImportDesignFilterType.ImportAsDeactivated"></a>

#### ImportAsDeactivated *= py_os_design.TextImportDesignFilterType.ImportAsDeactivated*

<a id="py_os_design.TextImportDesignFilterType.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_design.TextImportDesignFilterType.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_design.TextImportDesignFilterType.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_design.TextImportDesignFilterType.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_design.TextImportDesignFilterType.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_design.TextImportDesignFilterType.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_design.TextImportDesignFilterType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportDesignFilterType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportDesignFilterType.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_design.TextImportDesignFilterType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportDesignFilterType.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_design.TextImportDesignFilterType.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_design.TextImportDesignFilterType.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_design.TextImportDesignFilterType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_design.TextImportDesignFilterType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportDesignFilterType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportDesignFilterType.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_design.TextImportDesignFilterType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportDesignFilterType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportDesignFilterType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportDesignFilterType.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_design.TextImportDesignFilterType.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.TextImportDesignFilterType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportDesignFilterType.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_design.TextImportDesignFilterType.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_design.TextImportDesignFilterType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportDesignFilterType.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_design.TextImportDesignFilterType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportDesignFilterType.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_design.TextImportDesignFilterType.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_design.TextImportDesignFilterType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportDesignFilterType.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_design.TextImportDesignFilterType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportDesignFilterType.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_design.TextImportDesignFilterType.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_design.TextImportDesignFilterType.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_design.TextImportDesignFilterType.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_design.TextImportDesignFilterType.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_design.TextImportDesignFilterType.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_design.TextImportDesignFilterType.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_design.TextImportDesignFilterType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportDesignFilterType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportDesignFilterType.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_design.TextImportDesignFilterType.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_design.TextImportDesignFilterType.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_design.TextImportDesignFilterType.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_design.TextImportDesignFilterType.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_design.TextImportDesignFilterType.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_design.TextImportDesignFilterType.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_design.TextImportDesignFilterType.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_design.TextImportDesignFilterType.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_design.TextImportDesignFilterType.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_design.TextImportDesignFilterType.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_design.TextImportDesignFilterType.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_design.TextImportDesignFilterType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportDesignFilterType.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_design.TextImportDesignFilterType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportDesignFilterType.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_design.TextImportDesignFilterType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportDesignFilterType.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_design.TextImportDesignFilterType.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_design.TextImportDesignFilterType.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_design.TextImportDesignFilterType.as_integer_ratio"></a>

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

<a id="py_os_design.TextImportDesignFilterType.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_design.TextImportDesignFilterType.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_design.TextImportDesignFilterType.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_design.TextImportDesignFilterType.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_design.TextImportDesignFilterType.from_bytes"></a>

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

<a id="py_os_design.TextImportDesignFilterType.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_design.TextImportDesignFilterType.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_design.TextImportDesignFilterType.name"></a>

#### name

<a id="py_os_design.TextImportDesignFilterType.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_design.TextImportDesignFilterType.real"></a>

#### real

the real part of a complex number

<a id="py_os_design.TextImportDesignFilterType.to_bytes"></a>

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

<a id="py_os_design.TextImportDimensionSettings"></a>

## *class* py_os_design.TextImportDimensionSettings

Bases: `instance`

Dimension settings item.

<a id="py_os_design.TextImportDimensionSettings.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportDimensionSettings.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportDimensionSettings.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Dimension settings item.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 120, '_\_init_\_': <Boost.Python.function object at 0x2558ef0>, 'name': <property object>, 'alias': <property object>, 'dimension_type': <property object>, 'data_type': <property object>, 'data_index': <property object>, 'vector_size': <property object>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportDimensionSettings.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportDimensionSettings.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportDimensionSettings.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportDimensionSettings.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportDimensionSettings.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportDimensionSettings.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportDimensionSettings.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportDimensionSettings.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportDimensionSettings.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

<a id="py_os_design.TextImportDimensionSettings.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportDimensionSettings.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportDimensionSettings.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportDimensionSettings.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportDimensionSettings.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportDimensionSettings.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportDimensionSettings.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportDimensionSettings.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportDimensionSettings.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportDimensionSettings.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportDimensionSettings.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportDimensionSettings.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportDimensionSettings.alias"></a>

#### *property* alias

Alternative name of the dimension.

<a id="py_os_design.TextImportDimensionSettings.data_index"></a>

#### *property* data_index

Index where the dimension is located in data set (header line).

<a id="py_os_design.TextImportDimensionSettings.data_type"></a>

#### *property* data_type

Data type: either AutoDetect (wathever data fits best), String, Bool, Integer or Real.

<a id="py_os_design.TextImportDimensionSettings.dimension_type"></a>

#### *property* dimension_type

Dimension type: either Parameter, Response, DesignId or DontImport.

<a id="py_os_design.TextImportDimensionSettings.name"></a>

#### *property* name

Name of the dimension.

<a id="py_os_design.TextImportDimensionSettings.vector_size"></a>

#### *property* vector_size

Vector size, when this is a vector response.

<a id="py_os_design.TextImportDimensionSettingsVector"></a>

## *class* py_os_design.TextImportDimensionSettingsVector

Bases: `instance`

<a id="py_os_design.TextImportDimensionSettingsVector.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportDimensionSettingsVector.__contains__"></a>

#### \_\_contains_\_(arg2: object) → bool

<a id="py_os_design.TextImportDimensionSettingsVector.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportDimensionSettingsVector.__delitem__"></a>

#### \_\_delitem_\_(arg2: object)

<a id="py_os_design.TextImportDimensionSettingsVector.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x2559a70>, '_\_len_\_': <Boost.Python.function object at 0x2559af0>, '_\_setitem_\_': <Boost.Python.function object at 0x2559b70>, '_\_delitem_\_': <Boost.Python.function object at 0x2559bf0>, '_\_getitem_\_': <Boost.Python.function object at 0x2559c70>, '_\_contains_\_': <Boost.Python.function object at 0x2559cf0>, '_\_iter_\_': <Boost.Python.function object at 0x2559f90>, 'append': <Boost.Python.function object at 0x2559e00>, 'extend': <Boost.Python.function object at 0x2559e80>, 'size': <Boost.Python.function object at 0x2559f00>, 'push_back': <Boost.Python.function object at 0x255a010>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportDimensionSettingsVector.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportDimensionSettingsVector.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportDimensionSettingsVector.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportDimensionSettingsVector.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportDimensionSettingsVector.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportDimensionSettingsVector.__getitem__"></a>

#### \_\_getitem_\_(arg2: object) → object

<a id="py_os_design.TextImportDimensionSettingsVector.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportDimensionSettingsVector.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportDimensionSettingsVector.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportDimensionSettingsVector.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.TextImportDimensionSettingsVector.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportDimensionSettingsVector.__iter__"></a>

#### \_\_iter_\_() → object

#### \_\_iter_\_() → object

<a id="py_os_design.TextImportDimensionSettingsVector.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportDimensionSettingsVector.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.TextImportDimensionSettingsVector.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportDimensionSettingsVector.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportDimensionSettingsVector.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportDimensionSettingsVector.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportDimensionSettingsVector.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportDimensionSettingsVector.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportDimensionSettingsVector.__setitem__"></a>

#### \_\_setitem_\_(arg2: object, arg3: object)

<a id="py_os_design.TextImportDimensionSettingsVector.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportDimensionSettingsVector.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportDimensionSettingsVector.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportDimensionSettingsVector.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportDimensionSettingsVector.append"></a>

#### append(arg2: object)

<a id="py_os_design.TextImportDimensionSettingsVector.extend"></a>

#### extend(arg2: object)

<a id="py_os_design.TextImportDimensionSettingsVector.push_back"></a>

#### push_back(arg2: [TextImportDimensionSettings](#py_os_design.TextImportDimensionSettings))

<a id="py_os_design.TextImportDimensionSettingsVector.size"></a>

#### size() → int

<a id="py_os_design.TextImportDimensionType"></a>

## *class* py_os_design.TextImportDimensionType

Bases: `enum`

**Enumeration**

<a id="py_os_design.TextImportDimensionType.DesignId"></a>

#### DesignId *= py_os_design.TextImportDimensionType.DesignId*

<a id="py_os_design.TextImportDimensionType.DontImport"></a>

#### DontImport *= py_os_design.TextImportDimensionType.DontImport*

<a id="py_os_design.TextImportDimensionType.Parameter"></a>

#### Parameter *= py_os_design.TextImportDimensionType.Parameter*

<a id="py_os_design.TextImportDimensionType.Response"></a>

#### Response *= py_os_design.TextImportDimensionType.Response*

<a id="py_os_design.TextImportDimensionType.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_design.TextImportDimensionType.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_design.TextImportDimensionType.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_design.TextImportDimensionType.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_design.TextImportDimensionType.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_design.TextImportDimensionType.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_design.TextImportDimensionType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportDimensionType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportDimensionType.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_design.TextImportDimensionType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportDimensionType.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_design.TextImportDimensionType.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_design.TextImportDimensionType.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_design.TextImportDimensionType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_design.TextImportDimensionType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportDimensionType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportDimensionType.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_design.TextImportDimensionType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportDimensionType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportDimensionType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportDimensionType.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_design.TextImportDimensionType.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.TextImportDimensionType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportDimensionType.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_design.TextImportDimensionType.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_design.TextImportDimensionType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportDimensionType.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_design.TextImportDimensionType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportDimensionType.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_design.TextImportDimensionType.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_design.TextImportDimensionType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportDimensionType.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_design.TextImportDimensionType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportDimensionType.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_design.TextImportDimensionType.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_design.TextImportDimensionType.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_design.TextImportDimensionType.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_design.TextImportDimensionType.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_design.TextImportDimensionType.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_design.TextImportDimensionType.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_design.TextImportDimensionType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportDimensionType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportDimensionType.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_design.TextImportDimensionType.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_design.TextImportDimensionType.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_design.TextImportDimensionType.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_design.TextImportDimensionType.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_design.TextImportDimensionType.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_design.TextImportDimensionType.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_design.TextImportDimensionType.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_design.TextImportDimensionType.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_design.TextImportDimensionType.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_design.TextImportDimensionType.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_design.TextImportDimensionType.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_design.TextImportDimensionType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportDimensionType.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_design.TextImportDimensionType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportDimensionType.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_design.TextImportDimensionType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportDimensionType.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_design.TextImportDimensionType.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_design.TextImportDimensionType.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_design.TextImportDimensionType.as_integer_ratio"></a>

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

<a id="py_os_design.TextImportDimensionType.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_design.TextImportDimensionType.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_design.TextImportDimensionType.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_design.TextImportDimensionType.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_design.TextImportDimensionType.from_bytes"></a>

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

<a id="py_os_design.TextImportDimensionType.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_design.TextImportDimensionType.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_design.TextImportDimensionType.name"></a>

#### name

<a id="py_os_design.TextImportDimensionType.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_design.TextImportDimensionType.real"></a>

#### real

the real part of a complex number

<a id="py_os_design.TextImportDimensionType.to_bytes"></a>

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

<a id="py_os_design.TextImportReplaceValues"></a>

## *class* py_os_design.TextImportReplaceValues

Bases: `instance`

Replace text item.

<a id="py_os_design.TextImportReplaceValues.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportReplaceValues.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportReplaceValues.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Replace text item.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 128, '_\_init_\_': <Boost.Python.function object at 0x2555a80>, 'text': <property object>, 'replacement': <property object>, 'complete': <property object>, 'dimension': <property object>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportReplaceValues.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportReplaceValues.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportReplaceValues.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportReplaceValues.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportReplaceValues.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportReplaceValues.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportReplaceValues.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportReplaceValues.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportReplaceValues.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

<a id="py_os_design.TextImportReplaceValues.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportReplaceValues.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportReplaceValues.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportReplaceValues.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportReplaceValues.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportReplaceValues.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportReplaceValues.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportReplaceValues.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportReplaceValues.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportReplaceValues.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportReplaceValues.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportReplaceValues.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportReplaceValues.complete"></a>

#### *property* complete

Value has to fit complete if True, else also wordparts will be replaced.

<a id="py_os_design.TextImportReplaceValues.dimension"></a>

#### *property* dimension

When replacement should only be done in one column, put dimension name in here, else leave empty for replacement in all dimensions.

<a id="py_os_design.TextImportReplaceValues.replacement"></a>

#### *property* replacement

Replacement text.

<a id="py_os_design.TextImportReplaceValues.text"></a>

#### *property* text

Text to be replaced.

<a id="py_os_design.TextImportReplaceValuesVector"></a>

## *class* py_os_design.TextImportReplaceValuesVector

Bases: `instance`

<a id="py_os_design.TextImportReplaceValuesVector.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportReplaceValuesVector.__contains__"></a>

#### \_\_contains_\_(arg2: object) → bool

<a id="py_os_design.TextImportReplaceValuesVector.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportReplaceValuesVector.__delitem__"></a>

#### \_\_delitem_\_(arg2: object)

<a id="py_os_design.TextImportReplaceValuesVector.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x2556400>, '_\_len_\_': <Boost.Python.function object at 0x2556480>, '_\_setitem_\_': <Boost.Python.function object at 0x2556500>, '_\_delitem_\_': <Boost.Python.function object at 0x2556580>, '_\_getitem_\_': <Boost.Python.function object at 0x2556600>, '_\_contains_\_': <Boost.Python.function object at 0x2556680>, '_\_iter_\_': <Boost.Python.function object at 0x2556920>, 'append': <Boost.Python.function object at 0x2556790>, 'extend': <Boost.Python.function object at 0x2556810>, 'size': <Boost.Python.function object at 0x2556890>, 'push_back': <Boost.Python.function object at 0x25569a0>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportReplaceValuesVector.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportReplaceValuesVector.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportReplaceValuesVector.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportReplaceValuesVector.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportReplaceValuesVector.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportReplaceValuesVector.__getitem__"></a>

#### \_\_getitem_\_(arg2: object) → object

<a id="py_os_design.TextImportReplaceValuesVector.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportReplaceValuesVector.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportReplaceValuesVector.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportReplaceValuesVector.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.TextImportReplaceValuesVector.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportReplaceValuesVector.__iter__"></a>

#### \_\_iter_\_() → object

#### \_\_iter_\_() → object

<a id="py_os_design.TextImportReplaceValuesVector.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportReplaceValuesVector.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_design.TextImportReplaceValuesVector.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportReplaceValuesVector.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportReplaceValuesVector.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportReplaceValuesVector.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportReplaceValuesVector.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportReplaceValuesVector.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportReplaceValuesVector.__setitem__"></a>

#### \_\_setitem_\_(arg2: object, arg3: object)

<a id="py_os_design.TextImportReplaceValuesVector.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportReplaceValuesVector.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportReplaceValuesVector.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportReplaceValuesVector.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportReplaceValuesVector.append"></a>

#### append(arg2: object)

<a id="py_os_design.TextImportReplaceValuesVector.extend"></a>

#### extend(arg2: object)

<a id="py_os_design.TextImportReplaceValuesVector.push_back"></a>

#### push_back(arg2: [TextImportReplaceValues](#py_os_design.TextImportReplaceValues))

<a id="py_os_design.TextImportReplaceValuesVector.size"></a>

#### size() → int

<a id="py_os_design.TextImportSettings"></a>

## *class* py_os_design.TextImportSettings

Bases: `instance`

Settings object for determining settings for text import.

<a id="py_os_design.TextImportSettings.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.TextImportSettings.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.TextImportSettings.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': 'Settings object for determining settings for text import.', '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 384, '_\_init_\_': <Boost.Python.function object at 0x255a610>, 'import_settings': <Boost.Python.function object at 0x255a690>, 'export_settings': <Boost.Python.function object at 0x255a710>, 'read_from_beginning': <property object>, 'is_read_from_line_offset': <property object>, 'read_from_line_offset': <property object>, 'is_read_from_marker': <property object>, 'read_from_marker': <property object>, 'delimiters': <property object>, 'design_layout_horizontal': <property object>, 'assume_has_header': <property object>, 'header_line': <property object>, 'lines': <property object>, 'row_increment': <property object>, 'column_maximum': <property object>, 'column_include': <property object>, 'column_exclude': <property object>, 'column_increment': <property object>, 'replace_entries': <property object>, 'additional_columns': <property object>, 'import_incomplete_designs_as': <property object>, 'import_designs_with_infinity_as': <property object>, 'import_designs_with_nan_as': <property object>, 'automatically_indentify_vector_responses': <property object>, 'dimension_settings': <property object>, 'start_design_id_numbering_with': <property object>, 'import_duplicated_designs': <property object>, 'import_deactivated_designs': <property object>, '_\_annotations_\_': {}})*

<a id="py_os_design.TextImportSettings.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.TextImportSettings.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.TextImportSettings.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.TextImportSettings.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.TextImportSettings.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.TextImportSettings.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.TextImportSettings.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.TextImportSettings.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.TextImportSettings.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_()

<a id="py_os_design.TextImportSettings.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.TextImportSettings.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.TextImportSettings.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.TextImportSettings.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.TextImportSettings.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.TextImportSettings.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.TextImportSettings.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.TextImportSettings.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.TextImportSettings.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.TextImportSettings.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.TextImportSettings.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.TextImportSettings.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.TextImportSettings.additional_columns"></a>

#### *property* additional_columns

Vector with additional dimensions, defined by name and expression.

<a id="py_os_design.TextImportSettings.assume_has_header"></a>

#### *property* assume_has_header

Determine the existance of a header line.

<a id="py_os_design.TextImportSettings.automatically_indentify_vector_responses"></a>

#### *property* automatically_indentify_vector_responses

Dimension names e.g. “response_name[%d]” will be grouped together as one vector response “response_name”.

<a id="py_os_design.TextImportSettings.column_exclude"></a>

#### *property* column_exclude

Columns to exclude.

<a id="py_os_design.TextImportSettings.column_include"></a>

#### *property* column_include

Columns to include.

<a id="py_os_design.TextImportSettings.column_increment"></a>

#### *property* column_increment

Import every nth column - has to be strictly positive.

<a id="py_os_design.TextImportSettings.column_maximum"></a>

#### *property* column_maximum

The last column to be read.

<a id="py_os_design.TextImportSettings.delimiters"></a>

#### *property* delimiters

Delimiters to split the lines.

<a id="py_os_design.TextImportSettings.design_layout_horizontal"></a>

#### *property* design_layout_horizontal

Set True for horizontal layout. Else False.

<a id="py_os_design.TextImportSettings.dimension_settings"></a>

#### *property* dimension_settings

Define the dimensions.

<a id="py_os_design.TextImportSettings.export_settings"></a>

#### export_settings()

Export text import settings to file.

<a id="py_os_design.TextImportSettings.header_line"></a>

#### *property* header_line

Line number of header line.

<a id="py_os_design.TextImportSettings.import_deactivated_designs"></a>

#### *property* import_deactivated_designs

Import deactivated designs, or not.

<a id="py_os_design.TextImportSettings.import_designs_with_infinity_as"></a>

#### *property* import_designs_with_infinity_as

Designs containing infinity values will be imported either as activated or deactivated, or won’t be imported.

<a id="py_os_design.TextImportSettings.import_designs_with_nan_as"></a>

#### *property* import_designs_with_nan_as

Designs containing nan values will be imported either as activated or deactivated, or won’t be imported.

<a id="py_os_design.TextImportSettings.import_duplicated_designs"></a>

#### *property* import_duplicated_designs

Import duplicated designs, or not.

<a id="py_os_design.TextImportSettings.import_incomplete_designs_as"></a>

#### *property* import_incomplete_designs_as

Incomplete designs will be imported either as activated or deactivated, or won’t be imported.

<a id="py_os_design.TextImportSettings.import_settings"></a>

#### import_settings()

Import text import settings from file.

<a id="py_os_design.TextImportSettings.is_read_from_line_offset"></a>

#### *property* is_read_from_line_offset

Read the text file from line is active.

<a id="py_os_design.TextImportSettings.is_read_from_marker"></a>

#### *property* is_read_from_marker

Read the text file from marker is active.

<a id="py_os_design.TextImportSettings.lines"></a>

#### *property* lines

Lines to include.

<a id="py_os_design.TextImportSettings.read_from_beginning"></a>

#### *property* read_from_beginning

Read the text file from beginning.

<a id="py_os_design.TextImportSettings.read_from_line_offset"></a>

#### *property* read_from_line_offset

Read the text file from given line.

<a id="py_os_design.TextImportSettings.read_from_marker"></a>

#### *property* read_from_marker

Read the text file from marker.

<a id="py_os_design.TextImportSettings.replace_entries"></a>

#### *property* replace_entries

Vector with entries for replacing text entries.

<a id="py_os_design.TextImportSettings.row_increment"></a>

#### *property* row_increment

Import every nth line - has to be strictly positive.

<a id="py_os_design.TextImportSettings.start_design_id_numbering_with"></a>

#### *property* start_design_id_numbering_with

When no design id dimension is chosen, design numbering starts with this id.

<a id="py_os_design.UninitializedType"></a>

## *class* py_os_design.UninitializedType

Bases: `instance`

<a id="py_os_design.UninitializedType.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_design.UninitializedType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_design.UninitializedType.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_design', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 32, '_\_init_\_': <Boost.Python.function object at 0x254a760>, '_\_annotations_\_': {}})*

<a id="py_os_design.UninitializedType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_design.UninitializedType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_design.UninitializedType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_design.UninitializedType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_design.UninitializedType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_design.UninitializedType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_design.UninitializedType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_design.UninitializedType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_design.UninitializedType.__init__"></a>

#### \_\_init_\_()

<a id="py_os_design.UninitializedType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_design.UninitializedType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_design.UninitializedType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_design.UninitializedType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_design.UninitializedType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_design.UninitializedType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_design.UninitializedType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_design.UninitializedType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_design.UninitializedType.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_design.UninitializedType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_design.UninitializedType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_design.UninitializedType.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_design.calculate_criteria"></a>

## py_os_design.calculate_criteria(design: PyOSDesign) → [PyOSDesign](#py_os_design.PyOSDesign)

Returns the given design with calculated criteria values. For the calculation an internally initialized calculator is used.

<a id="py_os_design.calculate_criteria_container"></a>

## py_os_design.calculate_criteria_container(design_container: PyOSDesignContainer) → [PyOSDesignContainer](#py_os_design.PyOSDesignContainer)

Returns the given design container with calculated criteria values for all containing designs.

<a id="py_os_design.calculate_criteria_with_calc"></a>

## py_os_design.calculate_criteria_with_calc(design: PyOSDesign, calculator: object) → [PyOSDesign](#py_os_design.PyOSDesign)

Returns the given design with calculated criteria values. For the calculation the externally initialized calculator is used.

<a id="py_os_design.calculate_dependent_container"></a>

## py_os_design.calculate_dependent_container(design_container: PyOSDesignContainer, (py_os_parameter.PyParameterManager)parameter_manager)

Calculates the dependent input parameter values for all designs of the given design container.

<a id="py_os_design.create_nvp_design_entry"></a>

## py_os_design.create_nvp_design_entry(name: str, value: [PyOSDesignEntry](#py_os_design.PyOSDesignEntry)) → object

Create entry pair with name and value.

<a id="py_os_design.designs_to_python_object"></a>

## py_os_design.designs_to_python_object(designs: PyOSDesignContainer) → object

<a id="py_os_design.export_designs_to_csv"></a>

## py_os_design.export_designs_to_csv(designs: PyOSDesignContainer, (stdcpp_python_export.Path)file, delimiter: str)

<a id="py_os_design.export_designs_to_json"></a>

## py_os_design.export_designs_to_json(designs: PyOSDesignContainer, (stdcpp_python_export.Path)path)

<a id="py_os_design.import_designs_from_csv"></a>

## py_os_design.import_designs_from_csv(inputs: PyOSDesignPoint, (py_os_criterion.PyOSCriterionContainer)criteria, (stdcpp_python_export.Path)file, delimiter: str) → [PyOSDesignContainer](#py_os_design.PyOSDesignContainer)

<a id="py_os_design.import_designs_from_json"></a>

## py_os_design.import_designs_from_json((stdcpp_python_export.Path)path) → [PyOSDesignContainer](#py_os_design.PyOSDesignContainer)

<a id="py_os_design.read_design_from_file"></a>

## py_os_design.read_design_from_file((stdcpp_python_export.Path)file, parsed_filename: str) → [PyOSDesign](#py_os_design.PyOSDesign)

<a id="py_os_design.write_design_to_file"></a>

## py_os_design.write_design_to_file(design: PyOSDesign, (stdcpp_python_export.Path)file, inputs_only: bool, source_file: str)
