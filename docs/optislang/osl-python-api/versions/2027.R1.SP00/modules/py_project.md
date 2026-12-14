# py_project

This module provides access to project settings.

Placeholders in project can be constructed in the following way (based on a oscillator example):

```default
# complete example in examples 02_python_examples/01_console/placeholders/create_oscillator_plus_placeholder.py
# reduced snippet with only one parameter

import py_placeholder

# create some placeholders
sensi = find_actor("oscillator")
project.create_placeholder_from_actor_property( actor_uuid = sensi.uuid, property_id = 'ParameterManager', create_as_expression = True )

project.set_placeholder( name='P_D_ref_val', user_level=py_placeholder.PLACEHOLDER_USERLEVEL_COMPUTATION_ENGINEER, value=0.02, value_type=py_placeholder.PLACEHOLDER_TYPE_REAL )
project.set_placeholder( name='P_D_lower_bound', user_level=py_placeholder.PLACEHOLDER_USERLEVEL_COMPUTATION_ENGINEER, value=0.01, value_type=py_placeholder.PLACEHOLDER_TYPE_REAL )
project.set_placeholder( name='P_D_upper_bound', user_level=py_placeholder.PLACEHOLDER_USERLEVEL_COMPUTATION_ENGINEER, value=0.03, value_type=py_placeholder.PLACEHOLDER_TYPE_REAL )

# Modify parameter manager
pm_expression_string = """
    {
    "parameter_container" :
    [
        {
            "deterministic_property" : {
                "domain_type" : { "value" : "real" },
                "kind" : { "value" : "continuous" },
                "lower_bound" : $(P_D_lower_bound),
                "upper_bound" : $(P_D_upper_bound)
            },
            "name" : "D",
            "reference_value" : $(P_D_ref_val),
            "type" : { "value" : "deterministic" }
        }
    ]
}"""
# Set placeholder expression for parameter manager back to project
project.set_placeholder( name = 'ParameterManager', overwrite = True, expression = pm_expression_string )
```

<a id="module-py_project"></a>

<a id="py_project.OSLFileProvider"></a>

## *class* py_project.OSLFileProvider

Bases: [`FileProvider`](py_file_access.md#py_file_access.FileProvider)

<a id="py_project.OSLFileProvider.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.OSLFileProvider.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.OSLFileProvider.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, '_\_annotations_\_': {}})*

<a id="py_project.OSLFileProvider.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.OSLFileProvider.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.OSLFileProvider.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.OSLFileProvider.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.OSLFileProvider.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.OSLFileProvider.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.OSLFileProvider.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.OSLFileProvider.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.OSLFileProvider.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_project.OSLFileProvider.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.OSLFileProvider.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_project.OSLFileProvider.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.OSLFileProvider.__len__"></a>

#### \_\_len_\_() → int

<a id="py_project.OSLFileProvider.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.OSLFileProvider.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.OSLFileProvider.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.OSLFileProvider.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.OSLFileProvider.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.OSLFileProvider.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.OSLFileProvider.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.OSLFileProvider.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.OSLFileProvider.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.OSLFileProvider.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.OSLFileProvider.file_access_types"></a>

#### *property* file_access_types

List available types of file access.

<a id="py_project.OSLFileProvider.get_item"></a>

#### get_item(arg2: [FileProviderId](py_file_access.md#py_file_access.FileProviderId)) → [FileProviderItem](py_file_access.md#py_file_access.FileProviderItem)

Get item by ID.

<a id="py_project.OSLFileProvider.set_item"></a>

#### set_item(arg2: [FileProviderItem](py_file_access.md#py_file_access.FileProviderItem)) → bool

Set item.

<a id="py_project.Project"></a>

## *class* py_project.Project

Bases: `instance`

<a id="py_project.Project.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.Project.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.Project.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, 'get_actions': <Boost.Python.function object at 0x27a5e70>, 'set_actions': <Boost.Python.function object at 0x27a5ef0>, 'name': <property object>, 'project_dir': <property object>, 'project_path': <property object>, 'project_working_dir': <property object>, 'reference_files_dir': <property object>, 'settings': <property object>, 'get_state': <Boost.Python.function object at 0x27a62f0>, 'get_run_scenario': <Boost.Python.function object at 0x27a6370>, 'get_root_system': <Boost.Python.function object at 0x27a63f0>, 'get_protocol_file_path': <Boost.Python.function object at 0x27a6470>, 'get_file_provider': <Boost.Python.function object at 0x27a64f0>, 'get_maximum_threads': <Boost.Python.function object at 0x27a6570>, 'set_maximum_threads': <Boost.Python.function object at 0x27a65f0>, 'set_placeholder': <Boost.Python.function object at 0x27a6f90>, 'get_placeholder_ids': <Boost.Python.function object at 0x27a7010>, 'get_placeholder': <Boost.Python.function object at 0x27a7600>, 'create_placeholder_from_actor_property': <Boost.Python.function object at 0x27a7980>, 'remove_placeholder': <Boost.Python.function object at 0x27a7a00>, 'rename_placeholder': <Boost.Python.function object at 0x27a7a80>, 'assign_placeholder': <Boost.Python.function object at 0x27a7b00>, 'unassign_placeholder': <Boost.Python.function object at 0x27a7b80>, 'get_maximum_treads': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'set_maximum_treads': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_project.Project.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.Project.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.Project.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.Project.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.Project.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.Project.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.Project.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.Project.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.Project.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_project.Project.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.Project.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.Project.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.Project.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.Project.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.Project.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.Project.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.Project.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.Project.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.Project.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.Project.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.Project.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.Project.assign_placeholder"></a>

#### assign_placeholder((id.UUID)actor_uuid, property_id: str, placeholder_id: str)

Assign a placeholder in this project.

Parameters

actor_uuid
: Unique id to the actor

property_id
: Property ID.

placeholder_id
: Placeholder ID.

Raises

RuntimeError
: Raised when placeholder does not exist, or
  when property does not exist, or
  when placeholder type and property type does not match.

<a id="py_project.Project.create_placeholder_from_actor_property"></a>

#### create_placeholder_from_actor_property((id.UUID)actor_uuid, property_id: str) → str

Create placeholder from actor property with new id if id already exist

Parameters

actor_uuid
: Unique id to the actor.

property_id
: Name of the actor property.

create_as_expression
: Decide if the placeholder is created as value or as macro expression. False by default.

Returns

str
: Actual ID of the generated placeholder.

Raises

RuntimeError
: Raised when property id is not accessible at actor.

<a id="py_project.Project.get_actions"></a>

#### get_actions() → [ProjectActions](#py_project.ProjectActions)

Get defined actions for project.

<a id="py_project.Project.get_file_provider"></a>

#### get_file_provider() → [OSLFileProvider](#py_project.OSLFileProvider)

Get central file registration for project.

<a id="py_project.Project.get_maximum_threads"></a>

#### get_maximum_threads() → int

Get the maximum number of threads used by this project.

<a id="py_project.Project.get_placeholder"></a>

#### get_placeholder(placeholder_id: str) → dict

Get placeholder by id from this project as dict.

Parameters

placeholder_id
: Placeholder ID.

Returns

dict
name : str

> Placeholder ID.

user_level
: User level.

description
: Placeholder description.

range
: Placeholder range.

value
: Placeholder value. Datatype should match with the type argument.

type
: Placeholder type.

expression
: Placeholder macro expression.

Raises

RuntimeError
: Raised when the placeholder does not exist.

<a id="py_project.Project.get_run_scenario"></a>

#### get_run_scenario() → [ProjectRunScenario](#py_project.ProjectRunScenario)

Get run scenario for project.

<a id="py_project.Project.get_state"></a>

#### get_state() → [ProjectStatus](#py_project.ProjectStatus)

Get state of project.

<a id="py_project.Project.name"></a>

#### *property* name

The project’s name as displayed.

<a id="py_project.Project.project_dir"></a>

#### *property* project_dir

The project directory. Empty string if the project has not yet been saved.

<a id="py_project.Project.project_path"></a>

#### *property* project_path

The project file path. Empty string if the project has not yet been saved.

<a id="py_project.Project.project_working_dir"></a>

#### *property* project_working_dir

The project working dir path. Empty string if the project has not yet been saved.

<a id="py_project.Project.reference_files_dir"></a>

#### *property* reference_files_dir

The reference files directory path.

<a id="py_project.Project.remove_placeholder"></a>

#### remove_placeholder(placeholder_id: str)

Remove a placeholder from this project.

Parameters

placeholder_id
: Placeholder ID.

<a id="py_project.Project.rename_placeholder"></a>

#### rename_placeholder(existing_placdeholder_id: str, new_placdeholder_id: str)

Rename a placeholder in this project.

Parameters

placeholder_id
: Placeholder ID.

new_placeholder_id
: New placeholder ID.

Raises

RuntimeError
: Raised when placeholder does not exist.

<a id="py_project.Project.set_actions"></a>

#### set_actions(actions: [ProjectActions](#py_project.ProjectActions))

Set defined actions for project.

<a id="py_project.Project.set_maximum_threads"></a>

#### set_maximum_threads(num_threads: int)

Get the maximum number of threads used by this project.

<a id="py_project.Project.set_placeholder"></a>

#### set_placeholder(, name: object=None [, user_level: object=None [, description: object=None [, range: object=None [, value: object=None [, value_type: object=None [, expression: object=None [, overwrite: bool=False]]]]]]]]) → str

Create a new placeholder or overwrite an existing one.

Parameters:
name : str, optional

> Placeholder ID. In case of creating a new placeholder, the ID may be adapted to maintain ID uniqueness. None by default.

user_level
: User level. py_placeholder.PLACEHOLDER_USERLEVEL_FLOW_ENGINEER by default.

description
: Placeholder description. None by default.

range
: Placeholder range. None by default.

value
: Placeholder value. Datatype should match with the type argument. Mutual exclusive with the expression argument. None by default

type
: Placeholder type. py_placeholder.PLACEHOLDER_TYPE_RAW by default.

expression
: Placeholder macro expression. Mutual exclusive with the value argument. None by default.

overwrite
: In case overwrite is True and placeholder is found by name, specified attributes will be overwritten. A new placeholder is created otherwise. False by default.

Returns

str
: Actual ID of the generated/modified placeholder.

Raises

RuntimeError
: Raised when the placeholder cannot be created/modified.

<a id="py_project.Project.settings"></a>

#### *property* settings

Project settings.

<a id="py_project.Project.unassign_placeholder"></a>

#### unassign_placeholder((id.UUID)actor_uuid, placeholder: str id)

Remove a placeholder assignment in this project.

Parameters

actor_uuid
: Unique id to the actor

property_id
: Property ID.

<a id="py_project.ProjectAction"></a>

## *class* py_project.ProjectAction

Bases: `instance`

<a id="py_project.ProjectAction.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.ProjectAction.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectAction.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, 'name': <property object>, 'type': <Boost.Python.function object at 0x27a07c0>, 'point': <property object>, '_\_annotations_\_': {}})*

<a id="py_project.ProjectAction.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectAction.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectAction.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.ProjectAction.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectAction.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectAction.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectAction.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectAction.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectAction.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="py_project.ProjectAction.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectAction.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectAction.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectAction.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectAction.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectAction.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectAction.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectAction.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectAction.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.ProjectAction.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectAction.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectAction.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.ProjectAction.name"></a>

#### *property* name

Action name.

<a id="py_project.ProjectAction.point"></a>

#### *property* point

Action point.

<a id="py_project.ProjectAction.type"></a>

#### type() → [ProjectActionType](#py_project.ProjectActionType)

Action type.

<a id="py_project.ProjectActionList"></a>

## *class* py_project.ProjectActionList

Bases: `instance`

<a id="py_project.ProjectActionList.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.ProjectActionList.__contains__"></a>

#### \_\_contains_\_(arg2: object) → bool

<a id="py_project.ProjectActionList.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectActionList.__delitem__"></a>

#### \_\_delitem_\_(arg2: object)

<a id="py_project.ProjectActionList.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x27a12f0>, '_\_len_\_': <Boost.Python.function object at 0x27a1370>, '_\_setitem_\_': <Boost.Python.function object at 0x27a13f0>, '_\_delitem_\_': <Boost.Python.function object at 0x27a1470>, '_\_getitem_\_': <Boost.Python.function object at 0x27a14f0>, '_\_contains_\_': <Boost.Python.function object at 0x27a1570>, '_\_iter_\_': <Boost.Python.function object at 0x27a1600>, 'append': <Boost.Python.function object at 0x27a1680>, 'extend': <Boost.Python.function object at 0x27a1700>, 'size': <Boost.Python.function object at 0x27a1780>, 'push': <Boost.Python.function object at 0x27a1800>, '_\_annotations_\_': {}})*

<a id="py_project.ProjectActionList.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectActionList.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectActionList.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.ProjectActionList.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectActionList.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectActionList.__getitem__"></a>

#### \_\_getitem_\_(arg2: object) → object

<a id="py_project.ProjectActionList.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectActionList.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectActionList.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectActionList.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectActionList.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectActionList.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_project.ProjectActionList.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectActionList.__len__"></a>

#### \_\_len_\_() → int

<a id="py_project.ProjectActionList.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectActionList.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectActionList.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectActionList.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectActionList.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectActionList.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectActionList.__setitem__"></a>

#### \_\_setitem_\_(arg2: object, arg3: object)

<a id="py_project.ProjectActionList.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.ProjectActionList.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectActionList.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectActionList.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.ProjectActionList.append"></a>

#### append(arg2: object)

<a id="py_project.ProjectActionList.extend"></a>

#### extend(arg2: object)

<a id="py_project.ProjectActionList.push"></a>

#### push(action: [ProjectAction](#py_project.ProjectAction))

<a id="py_project.ProjectActionList.size"></a>

#### size() → int

<a id="py_project.ProjectActionPoint"></a>

## *class* py_project.ProjectActionPoint

Bases: `enum`

**Enumeration**

Enumerates possible project action points.

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ANY"></a>

#### PROJECT_ACTION_POINT_ANY *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ANY*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_NONE"></a>

#### PROJECT_ACTION_POINT_NONE *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_NONE*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_ABOUT_TO_START"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_ABOUT_TO_START *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_ABOUT_TO_START*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_OPEN"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_OPEN *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_OPEN*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_OPENED"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_OPENED *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_OPENED*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_SAVE"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_SAVE *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_SAVE*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_SAVED"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_SAVED *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_SAVED*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_STARTED"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_STARTED *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_STARTED*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_STOPPED"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_STOPPED *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_STOPPED*

<a id="py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_STOP_REQUESTED"></a>

#### PROJECT_ACTION_POINT_ON_PROJECT_STOP_REQUESTED *= py_project.ProjectActionPoint.PROJECT_ACTION_POINT_ON_PROJECT_STOP_REQUESTED*

<a id="py_project.ProjectActionPoint.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectActionPoint.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectActionPoint.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectActionPoint.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectActionPoint.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectActionPoint.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectActionPoint.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectActionPoint.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectActionPoint.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectActionPoint.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectActionPoint.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectActionPoint.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectActionPoint.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectActionPoint.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectActionPoint.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectActionPoint.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectActionPoint.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectActionPoint.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectActionPoint.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectActionPoint.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectActionPoint.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectActionPoint.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectActionPoint.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectActionPoint.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectActionPoint.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectActionPoint.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectActionPoint.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectActionPoint.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectActionPoint.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectActionPoint.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectActionPoint.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectActionPoint.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectActionPoint.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectActionPoint.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectActionPoint.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectActionPoint.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectActionPoint.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectActionPoint.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectActionPoint.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectActionPoint.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectActionPoint.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectActionPoint.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectActionPoint.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectActionPoint.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectActionPoint.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectActionPoint.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectActionPoint.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectActionPoint.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectActionPoint.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectActionPoint.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectActionPoint.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectActionPoint.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectActionPoint.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectActionPoint.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectActionPoint.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectActionPoint.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectActionPoint.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectActionPoint.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectActionPoint.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectActionPoint.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectActionPoint.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectActionPoint.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectActionPoint.as_integer_ratio"></a>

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

<a id="py_project.ProjectActionPoint.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectActionPoint.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectActionPoint.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectActionPoint.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectActionPoint.from_bytes"></a>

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

<a id="py_project.ProjectActionPoint.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectActionPoint.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectActionPoint.name"></a>

#### name

<a id="py_project.ProjectActionPoint.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectActionPoint.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectActionPoint.to_bytes"></a>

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

<a id="py_project.ProjectActionRunScript"></a>

## *class* py_project.ProjectActionRunScript

Bases: [`ProjectAction`](#py_project.ProjectAction)

<a id="py_project.ProjectActionRunScript.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.ProjectActionRunScript.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectActionRunScript.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x27a0be0>, 'script': <property object>, '_\_annotations_\_': {}})*

<a id="py_project.ProjectActionRunScript.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectActionRunScript.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectActionRunScript.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.ProjectActionRunScript.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectActionRunScript.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectActionRunScript.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectActionRunScript.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectActionRunScript.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectActionRunScript.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: str, arg3: str, arg4: [ProjectActionPoint](#py_project.ProjectActionPoint))

<a id="py_project.ProjectActionRunScript.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectActionRunScript.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectActionRunScript.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectActionRunScript.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectActionRunScript.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectActionRunScript.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectActionRunScript.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectActionRunScript.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectActionRunScript.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.ProjectActionRunScript.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectActionRunScript.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectActionRunScript.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.ProjectActionRunScript.name"></a>

#### *property* name

Action name.

<a id="py_project.ProjectActionRunScript.point"></a>

#### *property* point

Action point.

<a id="py_project.ProjectActionRunScript.script"></a>

#### *property* script

Script content to execute.

<a id="py_project.ProjectActionRunScript.type"></a>

#### type() → [ProjectActionType](#py_project.ProjectActionType)

Action type.

<a id="py_project.ProjectActionRunScriptFile"></a>

## *class* py_project.ProjectActionRunScriptFile

Bases: [`ProjectAction`](#py_project.ProjectAction)

<a id="py_project.ProjectActionRunScriptFile.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.ProjectActionRunScriptFile.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectActionRunScriptFile.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x27a1050>, 'script': <property object>, '_\_annotations_\_': {}})*

<a id="py_project.ProjectActionRunScriptFile.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectActionRunScriptFile.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectActionRunScriptFile.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.ProjectActionRunScriptFile.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectActionRunScriptFile.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectActionRunScriptFile.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectActionRunScriptFile.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectActionRunScriptFile.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectActionRunScriptFile.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: str, (py_file_access.ProvidedPath)arg3, arg4: ProjectActionPoint)

<a id="py_project.ProjectActionRunScriptFile.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectActionRunScriptFile.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectActionRunScriptFile.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectActionRunScriptFile.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectActionRunScriptFile.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectActionRunScriptFile.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectActionRunScriptFile.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectActionRunScriptFile.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectActionRunScriptFile.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.ProjectActionRunScriptFile.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectActionRunScriptFile.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectActionRunScriptFile.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.ProjectActionRunScriptFile.name"></a>

#### *property* name

Action name.

<a id="py_project.ProjectActionRunScriptFile.point"></a>

#### *property* point

Action point.

<a id="py_project.ProjectActionRunScriptFile.script"></a>

#### *property* script

Script file to execute.

<a id="py_project.ProjectActionRunScriptFile.type"></a>

#### type() → [ProjectActionType](#py_project.ProjectActionType)

Action type.

<a id="py_project.ProjectActionType"></a>

## *class* py_project.ProjectActionType

Bases: `enum`

**Enumeration**

Enumerates possible project action types.

<a id="py_project.ProjectActionType.PROJECT_ACTION_RUN_SCRIPT"></a>

#### PROJECT_ACTION_RUN_SCRIPT *= py_project.ProjectActionType.PROJECT_ACTION_RUN_SCRIPT*

<a id="py_project.ProjectActionType.PROJECT_ACTION_RUN_SCRIPT_FILE"></a>

#### PROJECT_ACTION_RUN_SCRIPT_FILE *= py_project.ProjectActionType.PROJECT_ACTION_RUN_SCRIPT_FILE*

<a id="py_project.ProjectActionType.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectActionType.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectActionType.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectActionType.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectActionType.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectActionType.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectActionType.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectActionType.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectActionType.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectActionType.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectActionType.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectActionType.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectActionType.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectActionType.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectActionType.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectActionType.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectActionType.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectActionType.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectActionType.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectActionType.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectActionType.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectActionType.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectActionType.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectActionType.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectActionType.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectActionType.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectActionType.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectActionType.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectActionType.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectActionType.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectActionType.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectActionType.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectActionType.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectActionType.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectActionType.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectActionType.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectActionType.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectActionType.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectActionType.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectActionType.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectActionType.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectActionType.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectActionType.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectActionType.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectActionType.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectActionType.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectActionType.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectActionType.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectActionType.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectActionType.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectActionType.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectActionType.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectActionType.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectActionType.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectActionType.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectActionType.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectActionType.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectActionType.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectActionType.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectActionType.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectActionType.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectActionType.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectActionType.as_integer_ratio"></a>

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

<a id="py_project.ProjectActionType.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectActionType.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectActionType.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectActionType.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectActionType.from_bytes"></a>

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

<a id="py_project.ProjectActionType.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectActionType.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectActionType.name"></a>

#### name

<a id="py_project.ProjectActionType.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectActionType.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectActionType.to_bytes"></a>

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

<a id="py_project.ProjectActions"></a>

## *class* py_project.ProjectActions

Bases: `instance`

<a id="py_project.ProjectActions.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.ProjectActions.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectActions.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 48, '_\_init_\_': <Boost.Python.function object at 0x27a19a0>, 'unique_name': <Boost.Python.function object at 0x27a1a20>, 'contains': <Boost.Python.function object at 0x27a1aa0>, 'register': <Boost.Python.function object at 0x27a1b20>, 'unregister': <Boost.Python.function object at 0x27a1ba0>, 'actions': <property object>, '_\_annotations_\_': {}})*

<a id="py_project.ProjectActions.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectActions.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectActions.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.ProjectActions.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectActions.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectActions.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectActions.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectActions.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectActions.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectActions.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectActions.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectActions.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectActions.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectActions.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectActions.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectActions.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectActions.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectActions.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.ProjectActions.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectActions.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectActions.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.ProjectActions.actions"></a>

#### *property* actions

Actions container.

<a id="py_project.ProjectActions.contains"></a>

#### contains(name: str) → bool

Test if action exists.

<a id="py_project.ProjectActions.register"></a>

#### register(action: [ProjectAction](#py_project.ProjectAction)) → bool

Register project action.

<a id="py_project.ProjectActions.unique_name"></a>

#### unique_name(base: str) → str

Get unique action name.

<a id="py_project.ProjectActions.unregister"></a>

#### unregister(name: str) → bool

Unregister project action by name.

<a id="py_project.ProjectFilenameEscape"></a>

## *class* py_project.ProjectFilenameEscape

Bases: `enum`

**Enumeration**

Enumerates possible filename escape modes.

<a id="py_project.ProjectFilenameEscape.PROJECT_FE_FULL"></a>

#### PROJECT_FE_FULL *= py_project.ProjectFilenameEscape.PROJECT_FE_FULL*

<a id="py_project.ProjectFilenameEscape.PROJECT_FE_RESERVED_ONLY"></a>

#### PROJECT_FE_RESERVED_ONLY *= py_project.ProjectFilenameEscape.PROJECT_FE_RESERVED_ONLY*

<a id="py_project.ProjectFilenameEscape.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectFilenameEscape.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectFilenameEscape.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectFilenameEscape.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectFilenameEscape.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectFilenameEscape.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectFilenameEscape.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectFilenameEscape.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectFilenameEscape.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectFilenameEscape.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectFilenameEscape.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectFilenameEscape.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectFilenameEscape.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectFilenameEscape.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectFilenameEscape.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectFilenameEscape.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectFilenameEscape.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectFilenameEscape.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectFilenameEscape.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectFilenameEscape.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectFilenameEscape.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectFilenameEscape.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectFilenameEscape.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectFilenameEscape.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectFilenameEscape.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectFilenameEscape.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectFilenameEscape.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectFilenameEscape.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectFilenameEscape.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectFilenameEscape.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectFilenameEscape.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectFilenameEscape.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectFilenameEscape.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectFilenameEscape.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectFilenameEscape.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectFilenameEscape.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectFilenameEscape.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectFilenameEscape.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectFilenameEscape.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectFilenameEscape.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectFilenameEscape.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectFilenameEscape.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectFilenameEscape.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectFilenameEscape.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectFilenameEscape.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectFilenameEscape.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectFilenameEscape.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectFilenameEscape.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectFilenameEscape.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectFilenameEscape.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectFilenameEscape.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectFilenameEscape.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectFilenameEscape.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectFilenameEscape.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectFilenameEscape.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectFilenameEscape.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectFilenameEscape.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectFilenameEscape.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectFilenameEscape.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectFilenameEscape.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectFilenameEscape.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectFilenameEscape.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectFilenameEscape.as_integer_ratio"></a>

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

<a id="py_project.ProjectFilenameEscape.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectFilenameEscape.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectFilenameEscape.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectFilenameEscape.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectFilenameEscape.from_bytes"></a>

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

<a id="py_project.ProjectFilenameEscape.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectFilenameEscape.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectFilenameEscape.name"></a>

#### name

<a id="py_project.ProjectFilenameEscape.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectFilenameEscape.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectFilenameEscape.to_bytes"></a>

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

<a id="py_project.ProjectRunScenario"></a>

## *class* py_project.ProjectRunScenario

Bases: `enum`

**Enumeration**

Enumerates possible project run scenarios.

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_ABORTED"></a>

#### PROJECT_RUN_SCENARIO_ABORTED *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_ABORTED*

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_FINISHED"></a>

#### PROJECT_RUN_SCENARIO_FINISHED *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_FINISHED*

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_MODIFIED_ALL"></a>

#### PROJECT_RUN_SCENARIO_MODIFIED_ALL *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_MODIFIED_ALL*

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_MODIFIED_SOME"></a>

#### PROJECT_RUN_SCENARIO_MODIFIED_SOME *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_MODIFIED_SOME*

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_PARTIAL"></a>

#### PROJECT_RUN_SCENARIO_PARTIAL *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_PARTIAL*

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_PAUSED"></a>

#### PROJECT_RUN_SCENARIO_PAUSED *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_PAUSED*

<a id="py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_PRISTINE"></a>

#### PROJECT_RUN_SCENARIO_PRISTINE *= py_project.ProjectRunScenario.PROJECT_RUN_SCENARIO_PRISTINE*

<a id="py_project.ProjectRunScenario.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectRunScenario.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectRunScenario.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectRunScenario.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectRunScenario.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectRunScenario.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectRunScenario.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectRunScenario.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectRunScenario.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectRunScenario.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectRunScenario.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectRunScenario.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectRunScenario.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectRunScenario.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectRunScenario.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectRunScenario.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectRunScenario.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectRunScenario.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectRunScenario.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectRunScenario.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectRunScenario.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectRunScenario.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectRunScenario.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectRunScenario.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectRunScenario.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectRunScenario.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectRunScenario.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectRunScenario.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectRunScenario.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectRunScenario.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectRunScenario.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectRunScenario.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectRunScenario.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectRunScenario.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectRunScenario.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectRunScenario.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectRunScenario.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectRunScenario.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectRunScenario.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectRunScenario.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectRunScenario.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectRunScenario.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectRunScenario.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectRunScenario.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectRunScenario.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectRunScenario.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectRunScenario.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectRunScenario.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectRunScenario.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectRunScenario.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectRunScenario.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectRunScenario.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectRunScenario.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectRunScenario.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectRunScenario.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectRunScenario.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectRunScenario.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectRunScenario.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectRunScenario.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectRunScenario.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectRunScenario.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectRunScenario.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectRunScenario.as_integer_ratio"></a>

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

<a id="py_project.ProjectRunScenario.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectRunScenario.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectRunScenario.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectRunScenario.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectRunScenario.from_bytes"></a>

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

<a id="py_project.ProjectRunScenario.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectRunScenario.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectRunScenario.name"></a>

#### name

<a id="py_project.ProjectRunScenario.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectRunScenario.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectRunScenario.to_bytes"></a>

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

<a id="py_project.ProjectSettings"></a>

## *class* py_project.ProjectSettings

Bases: `instance`

<a id="py_project.ProjectSettings.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_project.ProjectSettings.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectSettings.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_project', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 400, '_\_init_\_': <Boost.Python.function object at 0x27a42f0>, 'working_directory_location': <property object>, 'custom_location': <property object>, 'working_data_storage': <property object>, 'auto_save_enabled': <property object>, 'reference_files_directory_name': <property object>, 'show_conditional_exec_ui': <property object>, 'show_files_ui': <property object>, 'show_variables_ui': <property object>, 'show_placeholders_ui': <property object>, 'show_environment_ui': <property object>, 'show_run_options_ui': <property object>, 'actors_ignore_predecessor_failure': <property object>, 'remove_empty_directories_on_purge': <property object>, 'purge_on_save': <property object>, 'maximum_auto_relocation_depth': <property object>, 'number_of_message_queue_threads': <property object>, 'hide_number_of_message_queue_threads_warning': <property object>, 'filename_escape_mode': <property object>, 'project_actions': <property object>, 'project_id': <property object>, 'project_manager_id': <property object>, 'short_description': <property object>, '_\_annotations_\_': {}})*

<a id="py_project.ProjectSettings.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectSettings.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectSettings.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_project.ProjectSettings.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectSettings.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectSettings.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectSettings.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectSettings.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectSettings.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectSettings.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectSettings.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectSettings.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectSettings.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectSettings.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectSettings.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectSettings.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectSettings.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectSettings.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_project.ProjectSettings.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectSettings.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectSettings.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_project.ProjectSettings.actors_ignore_predecessor_failure"></a>

#### *property* actors_ignore_predecessor_failure

Actors ignore predecessor failure flag.

<a id="py_project.ProjectSettings.auto_save_enabled"></a>

#### *property* auto_save_enabled

Auto save enabled flag.

<a id="py_project.ProjectSettings.custom_location"></a>

#### *property* custom_location

Custom working directory location.

<a id="py_project.ProjectSettings.filename_escape_mode"></a>

#### *property* filename_escape_mode

Filename escape mode.

<a id="py_project.ProjectSettings.hide_number_of_message_queue_threads_warning"></a>

#### *property* hide_number_of_message_queue_threads_warning

Hide number of message queue threads warning flag.

<a id="py_project.ProjectSettings.maximum_auto_relocation_depth"></a>

#### *property* maximum_auto_relocation_depth

Maximum auto relocation depth.

<a id="py_project.ProjectSettings.number_of_message_queue_threads"></a>

#### *property* number_of_message_queue_threads

Number of message queue threads.

<a id="py_project.ProjectSettings.project_actions"></a>

#### *property* project_actions

Project actions.

<a id="py_project.ProjectSettings.project_id"></a>

#### *property* project_id

Project id.

<a id="py_project.ProjectSettings.project_manager_id"></a>

#### *property* project_manager_id

Project manager id.

<a id="py_project.ProjectSettings.purge_on_save"></a>

#### *property* purge_on_save

Purge on save flag.

<a id="py_project.ProjectSettings.reference_files_directory_name"></a>

#### *property* reference_files_directory_name

Reference files directory name.

<a id="py_project.ProjectSettings.remove_empty_directories_on_purge"></a>

#### *property* remove_empty_directories_on_purge

Remove empty directories on purge flag.

<a id="py_project.ProjectSettings.short_description"></a>

#### *property* short_description

Project short description.

<a id="py_project.ProjectSettings.show_conditional_exec_ui"></a>

#### *property* show_conditional_exec_ui

Conditional execution ui visibility flag.

<a id="py_project.ProjectSettings.show_environment_ui"></a>

#### *property* show_environment_ui

Environment ui visibility flag.

<a id="py_project.ProjectSettings.show_files_ui"></a>

#### *property* show_files_ui

Files ui visibility flag.

<a id="py_project.ProjectSettings.show_placeholders_ui"></a>

#### *property* show_placeholders_ui

Placeholders ui visibility flag.

<a id="py_project.ProjectSettings.show_run_options_ui"></a>

#### *property* show_run_options_ui

Run options ui visibility flag.

<a id="py_project.ProjectSettings.show_variables_ui"></a>

#### *property* show_variables_ui

Variables ui visibility flag.

<a id="py_project.ProjectSettings.working_data_storage"></a>

#### *property* working_data_storage

Working data storage mode.

<a id="py_project.ProjectSettings.working_directory_location"></a>

#### *property* working_directory_location

Working directory location.

<a id="py_project.ProjectStatus"></a>

## *class* py_project.ProjectStatus

Bases: `enum`

**Enumeration**

Enumerates possible project states.

<a id="py_project.ProjectStatus.PROJECT_STATUS_ABORTED"></a>

#### PROJECT_STATUS_ABORTED *= py_project.ProjectStatus.PROJECT_STATUS_ABORTED*

<a id="py_project.ProjectStatus.PROJECT_STATUS_ABORT_REQUESTED"></a>

#### PROJECT_STATUS_ABORT_REQUESTED *= py_project.ProjectStatus.PROJECT_STATUS_ABORT_REQUESTED*

<a id="py_project.ProjectStatus.PROJECT_STATUS_FINISHED"></a>

#### PROJECT_STATUS_FINISHED *= py_project.ProjectStatus.PROJECT_STATUS_FINISHED*

<a id="py_project.ProjectStatus.PROJECT_STATUS_IDLE"></a>

#### PROJECT_STATUS_IDLE *= py_project.ProjectStatus.PROJECT_STATUS_IDLE*

<a id="py_project.ProjectStatus.PROJECT_STATUS_PAUSED"></a>

#### PROJECT_STATUS_PAUSED *= py_project.ProjectStatus.PROJECT_STATUS_PAUSED*

<a id="py_project.ProjectStatus.PROJECT_STATUS_PAUSE_REQUESTED"></a>

#### PROJECT_STATUS_PAUSE_REQUESTED *= py_project.ProjectStatus.PROJECT_STATUS_PAUSE_REQUESTED*

<a id="py_project.ProjectStatus.PROJECT_STATUS_PROCESSING"></a>

#### PROJECT_STATUS_PROCESSING *= py_project.ProjectStatus.PROJECT_STATUS_PROCESSING*

<a id="py_project.ProjectStatus.PROJECT_STATUS_STOPPED"></a>

#### PROJECT_STATUS_STOPPED *= py_project.ProjectStatus.PROJECT_STATUS_STOPPED*

<a id="py_project.ProjectStatus.PROJECT_STATUS_STOP_REQUESTED"></a>

#### PROJECT_STATUS_STOP_REQUESTED *= py_project.ProjectStatus.PROJECT_STATUS_STOP_REQUESTED*

<a id="py_project.ProjectStatus.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectStatus.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectStatus.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectStatus.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectStatus.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectStatus.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectStatus.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectStatus.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectStatus.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectStatus.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectStatus.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectStatus.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectStatus.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectStatus.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectStatus.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectStatus.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectStatus.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectStatus.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectStatus.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectStatus.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectStatus.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectStatus.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectStatus.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectStatus.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectStatus.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectStatus.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectStatus.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectStatus.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectStatus.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectStatus.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectStatus.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectStatus.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectStatus.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectStatus.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectStatus.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectStatus.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectStatus.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectStatus.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectStatus.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectStatus.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectStatus.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectStatus.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectStatus.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectStatus.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectStatus.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectStatus.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectStatus.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectStatus.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectStatus.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectStatus.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectStatus.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectStatus.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectStatus.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectStatus.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectStatus.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectStatus.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectStatus.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectStatus.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectStatus.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectStatus.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectStatus.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectStatus.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectStatus.as_integer_ratio"></a>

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

<a id="py_project.ProjectStatus.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectStatus.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectStatus.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectStatus.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectStatus.from_bytes"></a>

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

<a id="py_project.ProjectStatus.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectStatus.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectStatus.name"></a>

#### name

<a id="py_project.ProjectStatus.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectStatus.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectStatus.to_bytes"></a>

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

<a id="py_project.ProjectWorkingDataStorage"></a>

## *class* py_project.ProjectWorkingDataStorage

Bases: `enum`

**Enumeration**

Enumerates possible project working data storage modes.

<a id="py_project.ProjectWorkingDataStorage.PROJECT_WDL_EXTERNAL"></a>

#### PROJECT_WDL_EXTERNAL *= py_project.ProjectWorkingDataStorage.PROJECT_WDL_EXTERNAL*

<a id="py_project.ProjectWorkingDataStorage.PROJECT_WDS_EMBEDDED"></a>

#### PROJECT_WDS_EMBEDDED *= py_project.ProjectWorkingDataStorage.PROJECT_WDS_EMBEDDED*

<a id="py_project.ProjectWorkingDataStorage.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectWorkingDataStorage.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectWorkingDataStorage.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectWorkingDataStorage.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectWorkingDataStorage.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectWorkingDataStorage.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectWorkingDataStorage.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectWorkingDataStorage.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectWorkingDataStorage.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectWorkingDataStorage.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectWorkingDataStorage.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectWorkingDataStorage.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectWorkingDataStorage.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectWorkingDataStorage.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectWorkingDataStorage.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectWorkingDataStorage.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectWorkingDataStorage.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectWorkingDataStorage.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectWorkingDataStorage.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectWorkingDataStorage.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectWorkingDataStorage.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectWorkingDataStorage.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectWorkingDataStorage.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectWorkingDataStorage.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectWorkingDataStorage.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectWorkingDataStorage.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectWorkingDataStorage.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectWorkingDataStorage.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectWorkingDataStorage.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectWorkingDataStorage.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectWorkingDataStorage.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectWorkingDataStorage.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectWorkingDataStorage.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectWorkingDataStorage.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectWorkingDataStorage.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectWorkingDataStorage.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectWorkingDataStorage.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectWorkingDataStorage.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectWorkingDataStorage.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectWorkingDataStorage.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectWorkingDataStorage.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectWorkingDataStorage.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectWorkingDataStorage.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectWorkingDataStorage.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectWorkingDataStorage.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectWorkingDataStorage.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectWorkingDataStorage.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectWorkingDataStorage.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectWorkingDataStorage.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectWorkingDataStorage.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectWorkingDataStorage.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectWorkingDataStorage.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectWorkingDataStorage.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectWorkingDataStorage.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectWorkingDataStorage.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectWorkingDataStorage.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectWorkingDataStorage.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectWorkingDataStorage.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectWorkingDataStorage.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectWorkingDataStorage.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectWorkingDataStorage.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectWorkingDataStorage.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectWorkingDataStorage.as_integer_ratio"></a>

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

<a id="py_project.ProjectWorkingDataStorage.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectWorkingDataStorage.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectWorkingDataStorage.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectWorkingDataStorage.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectWorkingDataStorage.from_bytes"></a>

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

<a id="py_project.ProjectWorkingDataStorage.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectWorkingDataStorage.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectWorkingDataStorage.name"></a>

#### name

<a id="py_project.ProjectWorkingDataStorage.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectWorkingDataStorage.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectWorkingDataStorage.to_bytes"></a>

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

<a id="py_project.ProjectWorkingDirectoryLocation"></a>

## *class* py_project.ProjectWorkingDirectoryLocation

Bases: `enum`

**Enumeration**

Enumerates possible project working diretory locations.

<a id="py_project.ProjectWorkingDirectoryLocation.PROJECT_WDL_ALONGSIDE_PROJECT"></a>

#### PROJECT_WDL_ALONGSIDE_PROJECT *= py_project.ProjectWorkingDirectoryLocation.PROJECT_WDL_ALONGSIDE_PROJECT*

<a id="py_project.ProjectWorkingDirectoryLocation.PROJECT_WDL_CUSTOM"></a>

#### PROJECT_WDL_CUSTOM *= py_project.ProjectWorkingDirectoryLocation.PROJECT_WDL_CUSTOM*

<a id="py_project.ProjectWorkingDirectoryLocation.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_project.ProjectWorkingDirectoryLocation.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_project.ProjectWorkingDirectoryLocation.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_project.ProjectWorkingDirectoryLocation.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_project.ProjectWorkingDirectoryLocation.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_project.ProjectWorkingDirectoryLocation.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_project.ProjectWorkingDirectoryLocation.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_project.ProjectWorkingDirectoryLocation.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_project.ProjectWorkingDirectoryLocation.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_project.ProjectWorkingDirectoryLocation.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_project.ProjectWorkingDirectoryLocation.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_project.ProjectWorkingDirectoryLocation.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_project.ProjectWorkingDirectoryLocation.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_project.ProjectWorkingDirectoryLocation.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_project.ProjectWorkingDirectoryLocation.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_project.ProjectWorkingDirectoryLocation.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_project.ProjectWorkingDirectoryLocation.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_project.ProjectWorkingDirectoryLocation.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_project.ProjectWorkingDirectoryLocation.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_project.ProjectWorkingDirectoryLocation.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_project.ProjectWorkingDirectoryLocation.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_project.ProjectWorkingDirectoryLocation.__init__"></a>

#### \_\_init_\_()

<a id="py_project.ProjectWorkingDirectoryLocation.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_project.ProjectWorkingDirectoryLocation.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_project.ProjectWorkingDirectoryLocation.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_project.ProjectWorkingDirectoryLocation.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_project.ProjectWorkingDirectoryLocation.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_project.ProjectWorkingDirectoryLocation.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_project.ProjectWorkingDirectoryLocation.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_project.ProjectWorkingDirectoryLocation.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_project.ProjectWorkingDirectoryLocation.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_project.ProjectWorkingDirectoryLocation.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_project.ProjectWorkingDirectoryLocation.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_project.ProjectWorkingDirectoryLocation.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_project.ProjectWorkingDirectoryLocation.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_project.ProjectWorkingDirectoryLocation.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_project.ProjectWorkingDirectoryLocation.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_project.ProjectWorkingDirectoryLocation.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_project.ProjectWorkingDirectoryLocation.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_project.ProjectWorkingDirectoryLocation.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_project.ProjectWorkingDirectoryLocation.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_project.ProjectWorkingDirectoryLocation.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_project.ProjectWorkingDirectoryLocation.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_project.ProjectWorkingDirectoryLocation.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_project.ProjectWorkingDirectoryLocation.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_project.ProjectWorkingDirectoryLocation.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_project.ProjectWorkingDirectoryLocation.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_project.ProjectWorkingDirectoryLocation.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_project.ProjectWorkingDirectoryLocation.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_project.ProjectWorkingDirectoryLocation.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_project.ProjectWorkingDirectoryLocation.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_project.ProjectWorkingDirectoryLocation.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_project.ProjectWorkingDirectoryLocation.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_project.ProjectWorkingDirectoryLocation.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_project.ProjectWorkingDirectoryLocation.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_project.ProjectWorkingDirectoryLocation.as_integer_ratio"></a>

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

<a id="py_project.ProjectWorkingDirectoryLocation.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_project.ProjectWorkingDirectoryLocation.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_project.ProjectWorkingDirectoryLocation.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_project.ProjectWorkingDirectoryLocation.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_project.ProjectWorkingDirectoryLocation.from_bytes"></a>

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

<a id="py_project.ProjectWorkingDirectoryLocation.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_project.ProjectWorkingDirectoryLocation.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_project.ProjectWorkingDirectoryLocation.name"></a>

#### name

<a id="py_project.ProjectWorkingDirectoryLocation.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_project.ProjectWorkingDirectoryLocation.real"></a>

#### real

the real part of a complex number

<a id="py_project.ProjectWorkingDirectoryLocation.to_bytes"></a>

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
