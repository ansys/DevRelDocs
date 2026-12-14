# py_os_criterion

This module provides classes to handle design criteria.

A collection of criteria can be constructed in the following way:

```default
from py_os_criterion import PyOSCriterion, PyOSCriterionContainer, DesignStatus

criteria = PyOSCriterionContainer()

# add objective
criteria.add("minimize_mass", PyOSCriterion(DesignStatus.MIN, "mass_1 + mass_2 + mass_3"))
# add constraint
criteria.add("max_cost", PyOSCriterion(DesignStatus.LESSEQUAL, "min(cost_1, cost_2)", "3.0"))
# add limit state
criteria.add("measured_stress", PyOSCriterion(DesignStatus.LESSLIMITSTATE, "yield_stress", "2.3e9"))

# print criteria names
crit_names = [crit[0] for crit in criteria]
print(crit_names)
```

<a id="module-py_os_criterion"></a>

<a id="py_os_criterion.DesignStatus"></a>

## *class* py_os_criterion.DesignStatus

Bases: `enum`

**Enumeration**

<a id="py_os_criterion.DesignStatus.EQUAL"></a>

#### EQUAL *= py_os_criterion.DesignStatus.EQUAL*

<a id="py_os_criterion.DesignStatus.GREATEREQUAL"></a>

#### GREATEREQUAL *= py_os_criterion.DesignStatus.GREATEREQUAL*

<a id="py_os_criterion.DesignStatus.GREATERLIMITSTATE"></a>

#### GREATERLIMITSTATE *= py_os_criterion.DesignStatus.GREATERLIMITSTATE*

<a id="py_os_criterion.DesignStatus.IGNORE"></a>

#### IGNORE *= py_os_criterion.DesignStatus.IGNORE*

<a id="py_os_criterion.DesignStatus.LESSEQUAL"></a>

#### LESSEQUAL *= py_os_criterion.DesignStatus.LESSEQUAL*

<a id="py_os_criterion.DesignStatus.LESSLIMITSTATE"></a>

#### LESSLIMITSTATE *= py_os_criterion.DesignStatus.LESSLIMITSTATE*

<a id="py_os_criterion.DesignStatus.MAX"></a>

#### MAX *= py_os_criterion.DesignStatus.MAX*

<a id="py_os_criterion.DesignStatus.MIN"></a>

#### MIN *= py_os_criterion.DesignStatus.MIN*

<a id="py_os_criterion.DesignStatus.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="py_os_criterion.DesignStatus.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="py_os_criterion.DesignStatus.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="py_os_criterion.DesignStatus.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="py_os_criterion.DesignStatus.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="py_os_criterion.DesignStatus.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="py_os_criterion.DesignStatus.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_criterion.DesignStatus.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_criterion.DesignStatus.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="py_os_criterion.DesignStatus.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_criterion.DesignStatus.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="py_os_criterion.DesignStatus.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="py_os_criterion.DesignStatus.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="py_os_criterion.DesignStatus.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="py_os_criterion.DesignStatus.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_criterion.DesignStatus.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_criterion.DesignStatus.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="py_os_criterion.DesignStatus.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_criterion.DesignStatus.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_criterion.DesignStatus.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_criterion.DesignStatus.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="py_os_criterion.DesignStatus.__init__"></a>

#### \_\_init_\_()

<a id="py_os_criterion.DesignStatus.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_criterion.DesignStatus.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="py_os_criterion.DesignStatus.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="py_os_criterion.DesignStatus.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_criterion.DesignStatus.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="py_os_criterion.DesignStatus.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_criterion.DesignStatus.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="py_os_criterion.DesignStatus.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="py_os_criterion.DesignStatus.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_criterion.DesignStatus.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="py_os_criterion.DesignStatus.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_criterion.DesignStatus.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="py_os_criterion.DesignStatus.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="py_os_criterion.DesignStatus.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="py_os_criterion.DesignStatus.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="py_os_criterion.DesignStatus.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="py_os_criterion.DesignStatus.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="py_os_criterion.DesignStatus.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="py_os_criterion.DesignStatus.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_criterion.DesignStatus.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_criterion.DesignStatus.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="py_os_criterion.DesignStatus.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="py_os_criterion.DesignStatus.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="py_os_criterion.DesignStatus.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="py_os_criterion.DesignStatus.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="py_os_criterion.DesignStatus.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="py_os_criterion.DesignStatus.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="py_os_criterion.DesignStatus.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="py_os_criterion.DesignStatus.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="py_os_criterion.DesignStatus.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="py_os_criterion.DesignStatus.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="py_os_criterion.DesignStatus.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="py_os_criterion.DesignStatus.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_criterion.DesignStatus.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="py_os_criterion.DesignStatus.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_criterion.DesignStatus.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="py_os_criterion.DesignStatus.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_criterion.DesignStatus.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="py_os_criterion.DesignStatus.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="py_os_criterion.DesignStatus.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="py_os_criterion.DesignStatus.as_integer_ratio"></a>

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

<a id="py_os_criterion.DesignStatus.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="py_os_criterion.DesignStatus.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="py_os_criterion.DesignStatus.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="py_os_criterion.DesignStatus.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="py_os_criterion.DesignStatus.from_bytes"></a>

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

<a id="py_os_criterion.DesignStatus.imag"></a>

#### imag

the imaginary part of a complex number

<a id="py_os_criterion.DesignStatus.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="py_os_criterion.DesignStatus.name"></a>

#### name

<a id="py_os_criterion.DesignStatus.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="py_os_criterion.DesignStatus.real"></a>

#### real

the real part of a complex number

<a id="py_os_criterion.DesignStatus.to_bytes"></a>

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

<a id="py_os_criterion.PyOSCriterion"></a>

## *class* py_os_criterion.PyOSCriterion

Bases: `instance`

<a id="py_os_criterion.PyOSCriterion.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_criterion.PyOSCriterion.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_criterion.PyOSCriterion.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_criterion', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 272, '_\_init_\_': <Boost.Python.function object at 0x2796f10>, 'set_left': <Boost.Python.function object at 0x2796f70>, 'set_right': <Boost.Python.function object at 0x2796fd0>, 'set_constraint': <Boost.Python.function object at 0x2797030>, 'set_objective': <Boost.Python.function object at 0x27970b0>, 'set_value': <Boost.Python.function object at 0x27947a0>, 'set_type': <Boost.Python.function object at 0x2794820>, 'is_objective': <Boost.Python.function object at 0x27948a0>, 'is_constraint': <Boost.Python.function object at 0x2794920>, 'is_equality_constraint': <Boost.Python.function object at 0x27949a0>, 'is_equality_constraint_violated': <Boost.Python.function object at 0x2794a20>, 'is_inequality_constraint': <Boost.Python.function object at 0x2794aa0>, 'is_inequality_constraint_violated': <Boost.Python.function object at 0x2794b20>, 'is_equal_zero': <Boost.Python.function object at 0x2794ba0>, 'needs_eval': <Boost.Python.function object at 0x2794c20>, 'get_float_value': <Boost.Python.function object at 0x2794ca0>, 'get_expression': <Boost.Python.function object at 0x2794d20>, 'get_type': <Boost.Python.function object at 0x2794da0>, 'get_left_expression': <Boost.Python.function object at 0x2794e20>, 'get_right_expression': <Boost.Python.function object at 0x2794ea0>, 'get_value': <Boost.Python.function object at 0x2794f20>, 'SetLeft': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetRight': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetConstraint': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetObjective': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetValue': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'SetType': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsObjective': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsConstraint': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsEqualityConstraint': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsEqualityConstraintViolated': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsInequalityConstraint': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsInequalityConstraintViolated': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'IsEqualZero': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'NeedEval': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetFloatValue': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetExpression': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetType': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetLeftExpression': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetRightExpression': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'GetValue': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_os_criterion.PyOSCriterion.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_criterion.PyOSCriterion.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_criterion.PyOSCriterion.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_criterion.PyOSCriterion.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_criterion.PyOSCriterion.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_criterion.PyOSCriterion.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_criterion.PyOSCriterion.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_criterion.PyOSCriterion.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_criterion.PyOSCriterion.__init__"></a>

#### \_\_init_\_()

#### \_\_init_\_(arg2: [DesignStatus](#py_os_criterion.DesignStatus), arg3: str)

#### \_\_init_\_(arg2: [DesignStatus](#py_os_criterion.DesignStatus), arg3: str, arg4: str)

<a id="py_os_criterion.PyOSCriterion.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_criterion.PyOSCriterion.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_criterion.PyOSCriterion.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_criterion.PyOSCriterion.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_criterion.PyOSCriterion.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_criterion.PyOSCriterion.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_criterion.PyOSCriterion.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_criterion.PyOSCriterion.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_criterion.PyOSCriterion.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_criterion.PyOSCriterion.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_criterion.PyOSCriterion.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_criterion.PyOSCriterion.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_criterion.PyOSCriterion.get_expression"></a>

#### get_expression() → str

<a id="py_os_criterion.PyOSCriterion.get_float_value"></a>

#### get_float_value() → float

<a id="py_os_criterion.PyOSCriterion.get_left_expression"></a>

#### get_left_expression() → str

<a id="py_os_criterion.PyOSCriterion.get_right_expression"></a>

#### get_right_expression() → str

<a id="py_os_criterion.PyOSCriterion.get_type"></a>

#### get_type() → [DesignStatus](#py_os_criterion.DesignStatus)

<a id="py_os_criterion.PyOSCriterion.is_constraint"></a>

#### is_constraint() → bool

<a id="py_os_criterion.PyOSCriterion.is_equal_zero"></a>

#### is_equal_zero() → bool

<a id="py_os_criterion.PyOSCriterion.is_equality_constraint"></a>

#### is_equality_constraint() → bool

<a id="py_os_criterion.PyOSCriterion.is_equality_constraint_violated"></a>

#### is_equality_constraint_violated() → bool

<a id="py_os_criterion.PyOSCriterion.is_inequality_constraint"></a>

#### is_inequality_constraint() → bool

<a id="py_os_criterion.PyOSCriterion.is_inequality_constraint_violated"></a>

#### is_inequality_constraint_violated() → bool

<a id="py_os_criterion.PyOSCriterion.is_objective"></a>

#### is_objective() → bool

<a id="py_os_criterion.PyOSCriterion.needs_eval"></a>

#### needs_eval() → bool

<a id="py_os_criterion.PyOSCriterion.set_constraint"></a>

#### set_constraint(type: [DesignStatus](#py_os_criterion.DesignStatus), expression_left: str, expression_right: str)

<a id="py_os_criterion.PyOSCriterion.set_left"></a>

#### set_left(expression: str)

<a id="py_os_criterion.PyOSCriterion.set_objective"></a>

#### set_objective(type: [DesignStatus](#py_os_criterion.DesignStatus), expression: str)

<a id="py_os_criterion.PyOSCriterion.set_right"></a>

#### set_right(expression: str)

<a id="py_os_criterion.PyOSCriterion.set_type"></a>

#### set_type(type: [DesignStatus](#py_os_criterion.DesignStatus))

<a id="py_os_criterion.PyOSCriterion.set_value"></a>

#### set_value(value: float)

#### set_value()

<a id="py_os_criterion.PyOSCriterionContainer"></a>

## *class* py_os_criterion.PyOSCriterionContainer

Bases: `instance`

<a id="py_os_criterion.PyOSCriterionContainer.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="py_os_criterion.PyOSCriterionContainer.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="py_os_criterion.PyOSCriterionContainer.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'py_os_criterion', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 112, '_\_init_\_': <Boost.Python.function object at 0x2795090>, '_\_iter_\_': <Boost.Python.function object at 0x2795120>, '_\_getitem_\_': <Boost.Python.function object at 0x27951a0>, '_\_setitem_\_': <Boost.Python.function object at 0x2795220>, '_\_len_\_': <Boost.Python.function object at 0x27952a0>, 'add': <Boost.Python.function object at 0x2795320>, 'add_expression': <Boost.Python.function object at 0x27953a0>, 'remove': <Boost.Python.function object at 0x2795420>, 'remove_expression': <Boost.Python.function object at 0x27954a0>, 'Add': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, 'Remove': <function \_\_dynardo_wrap_\_.<locals>.wrapper>, '_\_annotations_\_': {}})*

<a id="py_os_criterion.PyOSCriterionContainer.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="py_os_criterion.PyOSCriterionContainer.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="py_os_criterion.PyOSCriterionContainer.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="py_os_criterion.PyOSCriterionContainer.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="py_os_criterion.PyOSCriterionContainer.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="py_os_criterion.PyOSCriterionContainer.__getitem__"></a>

#### \_\_getitem_\_(arg2: str) → [PyOSCriterion](#py_os_criterion.PyOSCriterion)

<a id="py_os_criterion.PyOSCriterionContainer.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="py_os_criterion.PyOSCriterionContainer.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="py_os_criterion.PyOSCriterionContainer.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="py_os_criterion.PyOSCriterionContainer.__init__"></a>

#### \_\_init_\_()

<a id="py_os_criterion.PyOSCriterionContainer.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="py_os_criterion.PyOSCriterionContainer.__iter__"></a>

#### \_\_iter_\_() → object

<a id="py_os_criterion.PyOSCriterionContainer.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="py_os_criterion.PyOSCriterionContainer.__len__"></a>

#### \_\_len_\_() → int

<a id="py_os_criterion.PyOSCriterionContainer.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="py_os_criterion.PyOSCriterionContainer.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="py_os_criterion.PyOSCriterionContainer.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="py_os_criterion.PyOSCriterionContainer.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="py_os_criterion.PyOSCriterionContainer.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="py_os_criterion.PyOSCriterionContainer.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="py_os_criterion.PyOSCriterionContainer.__setitem__"></a>

#### \_\_setitem_\_(arg2: str) → [PyOSCriterion](#py_os_criterion.PyOSCriterion)

<a id="py_os_criterion.PyOSCriterionContainer.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="py_os_criterion.PyOSCriterionContainer.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="py_os_criterion.PyOSCriterionContainer.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="py_os_criterion.PyOSCriterionContainer.__weakref__"></a>

#### \_\_weakref_\_

<a id="py_os_criterion.PyOSCriterionContainer.add"></a>

#### add(name: str, value: [PyOSCriterion](#py_os_criterion.PyOSCriterion))

<a id="py_os_criterion.PyOSCriterionContainer.add_expression"></a>

#### add_expression(name: str, value: [PyOSCriterion](#py_os_criterion.PyOSCriterion))

<a id="py_os_criterion.PyOSCriterionContainer.remove"></a>

#### remove(name: str)

<a id="py_os_criterion.PyOSCriterionContainer.remove_expression"></a>

#### remove_expression(name: str)
