# PyNOA2

<a id="PyNOA2.CMA"></a>

## *class* PyNOA2.CMA

Bases: [`NOABase`](#PyNOA2.NOABase)

<a id="PyNOA2.CMA.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.CMA.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.CMA.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 3184, '_\_init_\_': <Boost.Python.function object at 0x2511e30>, '_\_annotations_\_': {}})*

<a id="PyNOA2.CMA.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.CMA.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.CMA.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.CMA.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.CMA.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.CMA.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.CMA.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.CMA.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.CMA.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.CMA.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.CMA.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.CMA.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.CMA.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.CMA.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.CMA.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.CMA.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.CMA.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.CMA.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.CMA.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.CMA.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.CMA.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.CMA.adapt"></a>

#### adapt()

<a id="PyNOA2.CMA.appraise"></a>

#### appraise()

<a id="PyNOA2.CMA.finalize"></a>

#### finalize()

<a id="PyNOA2.CMA.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyNOA2.CMA.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyNOA2.CMA.initialize"></a>

#### initialize(arg2: SettingsBase)

<a id="PyNOA2.CMA.is_converged"></a>

#### is_converged() → bool

<a id="PyNOA2.CMA.is_terminated"></a>

#### is_terminated() → bool

<a id="PyNOA2.CMA.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyNOA2.CMA.set_equalities"></a>

#### set_equalities()

<a id="PyNOA2.CMA.set_inequalities"></a>

#### set_inequalities()

<a id="PyNOA2.CMA.set_inputs"></a>

#### set_inputs()

<a id="PyNOA2.CMA.set_objectives"></a>

#### set_objectives()

<a id="PyNOA2.CMA.set_terminated"></a>

#### set_terminated()

<a id="PyNOA2.ConstraintHandling"></a>

## *class* PyNOA2.ConstraintHandling

Bases: `enum`

**Enumeration**

<a id="PyNOA2.ConstraintHandling.PENALTY_DISTANCE"></a>

#### PENALTY_DISTANCE *= PyNOA2.ConstraintHandling.PENALTY_DISTANCE*

<a id="PyNOA2.ConstraintHandling.PENALTY_RANK"></a>

#### PENALTY_RANK *= PyNOA2.ConstraintHandling.PENALTY_RANK*

<a id="PyNOA2.ConstraintHandling.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.ConstraintHandling.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.ConstraintHandling.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.ConstraintHandling.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.ConstraintHandling.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.ConstraintHandling.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.ConstraintHandling.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.ConstraintHandling.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.ConstraintHandling.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.ConstraintHandling.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.ConstraintHandling.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.ConstraintHandling.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.ConstraintHandling.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.ConstraintHandling.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.ConstraintHandling.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.ConstraintHandling.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.ConstraintHandling.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.ConstraintHandling.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.ConstraintHandling.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.ConstraintHandling.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.ConstraintHandling.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.ConstraintHandling.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.ConstraintHandling.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.ConstraintHandling.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.ConstraintHandling.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.ConstraintHandling.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.ConstraintHandling.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.ConstraintHandling.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.ConstraintHandling.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.ConstraintHandling.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.ConstraintHandling.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.ConstraintHandling.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.ConstraintHandling.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.ConstraintHandling.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.ConstraintHandling.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.ConstraintHandling.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.ConstraintHandling.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.ConstraintHandling.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.ConstraintHandling.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.ConstraintHandling.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.ConstraintHandling.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.ConstraintHandling.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.ConstraintHandling.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.ConstraintHandling.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.ConstraintHandling.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.ConstraintHandling.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.ConstraintHandling.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.ConstraintHandling.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.ConstraintHandling.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.ConstraintHandling.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.ConstraintHandling.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.ConstraintHandling.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.ConstraintHandling.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.ConstraintHandling.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.ConstraintHandling.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.ConstraintHandling.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.ConstraintHandling.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.ConstraintHandling.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.ConstraintHandling.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.ConstraintHandling.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.ConstraintHandling.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.ConstraintHandling.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.ConstraintHandling.as_integer_ratio"></a>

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

<a id="PyNOA2.ConstraintHandling.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.ConstraintHandling.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.ConstraintHandling.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.ConstraintHandling.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.ConstraintHandling.from_bytes"></a>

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

<a id="PyNOA2.ConstraintHandling.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.ConstraintHandling.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.ConstraintHandling.name"></a>

#### name

<a id="PyNOA2.ConstraintHandling.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.ConstraintHandling.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.ConstraintHandling.to_bytes"></a>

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

<a id="PyNOA2.EA"></a>

## *class* PyNOA2.EA

Bases: [`NOABase`](#PyNOA2.NOABase)

<a id="PyNOA2.EA.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.EA.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.EA.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 3200, '_\_init_\_': <Boost.Python.function object at 0x2387dd0>, '_\_annotations_\_': {}})*

<a id="PyNOA2.EA.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.EA.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.EA.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.EA.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.EA.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.EA.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.EA.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.EA.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.EA.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.EA.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.EA.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.EA.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.EA.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.EA.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.EA.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.EA.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.EA.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.EA.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.EA.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.EA.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.EA.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.EA.adapt"></a>

#### adapt()

<a id="PyNOA2.EA.appraise"></a>

#### appraise()

<a id="PyNOA2.EA.finalize"></a>

#### finalize()

<a id="PyNOA2.EA.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyNOA2.EA.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyNOA2.EA.initialize"></a>

#### initialize(arg2: SettingsBase)

<a id="PyNOA2.EA.is_converged"></a>

#### is_converged() → bool

<a id="PyNOA2.EA.is_terminated"></a>

#### is_terminated() → bool

<a id="PyNOA2.EA.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyNOA2.EA.set_equalities"></a>

#### set_equalities()

<a id="PyNOA2.EA.set_inequalities"></a>

#### set_inequalities()

<a id="PyNOA2.EA.set_inputs"></a>

#### set_inputs()

<a id="PyNOA2.EA.set_objectives"></a>

#### set_objectives()

<a id="PyNOA2.EA.set_terminated"></a>

#### set_terminated()

<a id="PyNOA2.FitnessMethod"></a>

## *class* PyNOA2.FitnessMethod

Bases: `enum`

**Enumeration**

<a id="PyNOA2.FitnessMethod.PARETO_DOMINANCE"></a>

#### PARETO_DOMINANCE *= PyNOA2.FitnessMethod.PARETO_DOMINANCE*

<a id="PyNOA2.FitnessMethod.WEIGHTED_SUM"></a>

#### WEIGHTED_SUM *= PyNOA2.FitnessMethod.WEIGHTED_SUM*

<a id="PyNOA2.FitnessMethod.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.FitnessMethod.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.FitnessMethod.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.FitnessMethod.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.FitnessMethod.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.FitnessMethod.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.FitnessMethod.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.FitnessMethod.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.FitnessMethod.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.FitnessMethod.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.FitnessMethod.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.FitnessMethod.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.FitnessMethod.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.FitnessMethod.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.FitnessMethod.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.FitnessMethod.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.FitnessMethod.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.FitnessMethod.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.FitnessMethod.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.FitnessMethod.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.FitnessMethod.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.FitnessMethod.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.FitnessMethod.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.FitnessMethod.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.FitnessMethod.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.FitnessMethod.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.FitnessMethod.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.FitnessMethod.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.FitnessMethod.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.FitnessMethod.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.FitnessMethod.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.FitnessMethod.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.FitnessMethod.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.FitnessMethod.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.FitnessMethod.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.FitnessMethod.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.FitnessMethod.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.FitnessMethod.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.FitnessMethod.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.FitnessMethod.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.FitnessMethod.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.FitnessMethod.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.FitnessMethod.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.FitnessMethod.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.FitnessMethod.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.FitnessMethod.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.FitnessMethod.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.FitnessMethod.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.FitnessMethod.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.FitnessMethod.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.FitnessMethod.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.FitnessMethod.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.FitnessMethod.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.FitnessMethod.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.FitnessMethod.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.FitnessMethod.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.FitnessMethod.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.FitnessMethod.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.FitnessMethod.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.FitnessMethod.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.FitnessMethod.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.FitnessMethod.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.FitnessMethod.as_integer_ratio"></a>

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

<a id="PyNOA2.FitnessMethod.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.FitnessMethod.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.FitnessMethod.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.FitnessMethod.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.FitnessMethod.from_bytes"></a>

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

<a id="PyNOA2.FitnessMethod.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.FitnessMethod.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.FitnessMethod.name"></a>

#### name

<a id="PyNOA2.FitnessMethod.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.FitnessMethod.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.FitnessMethod.to_bytes"></a>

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

<a id="PyNOA2.MutationMethod"></a>

## *class* PyNOA2.MutationMethod

Bases: `enum`

**Enumeration**

<a id="PyNOA2.MutationMethod.NONE"></a>

#### NONE *= PyNOA2.MutationMethod.NONE*

<a id="PyNOA2.MutationMethod.NORMAL_DISTRIBUTED"></a>

#### NORMAL_DISTRIBUTED *= PyNOA2.MutationMethod.NORMAL_DISTRIBUTED*

<a id="PyNOA2.MutationMethod.SELF_ADAPTIVE"></a>

#### SELF_ADAPTIVE *= PyNOA2.MutationMethod.SELF_ADAPTIVE*

<a id="PyNOA2.MutationMethod.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.MutationMethod.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.MutationMethod.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.MutationMethod.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.MutationMethod.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.MutationMethod.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.MutationMethod.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.MutationMethod.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.MutationMethod.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.MutationMethod.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.MutationMethod.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.MutationMethod.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.MutationMethod.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.MutationMethod.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.MutationMethod.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.MutationMethod.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.MutationMethod.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.MutationMethod.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.MutationMethod.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.MutationMethod.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.MutationMethod.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.MutationMethod.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.MutationMethod.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.MutationMethod.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.MutationMethod.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.MutationMethod.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.MutationMethod.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.MutationMethod.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.MutationMethod.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.MutationMethod.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.MutationMethod.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.MutationMethod.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.MutationMethod.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.MutationMethod.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.MutationMethod.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.MutationMethod.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.MutationMethod.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.MutationMethod.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.MutationMethod.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.MutationMethod.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.MutationMethod.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.MutationMethod.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.MutationMethod.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.MutationMethod.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.MutationMethod.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.MutationMethod.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.MutationMethod.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.MutationMethod.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.MutationMethod.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.MutationMethod.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.MutationMethod.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.MutationMethod.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.MutationMethod.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.MutationMethod.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.MutationMethod.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.MutationMethod.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.MutationMethod.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.MutationMethod.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.MutationMethod.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.MutationMethod.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.MutationMethod.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.MutationMethod.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.MutationMethod.as_integer_ratio"></a>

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

<a id="PyNOA2.MutationMethod.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.MutationMethod.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.MutationMethod.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.MutationMethod.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.MutationMethod.from_bytes"></a>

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

<a id="PyNOA2.MutationMethod.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.MutationMethod.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.MutationMethod.name"></a>

#### name

<a id="PyNOA2.MutationMethod.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.MutationMethod.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.MutationMethod.to_bytes"></a>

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

<a id="PyNOA2.NOABase"></a>

## *class* PyNOA2.NOABase

Bases: [`OptimizerBase`](PyOptimizerBase.md#PyOptimizerBase.OptimizerBase)

<a id="PyNOA2.NOABase.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.NOABase.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.NOABase.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, '_\_annotations_\_': {}})*

<a id="PyNOA2.NOABase.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.NOABase.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.NOABase.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.NOABase.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.NOABase.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.NOABase.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.NOABase.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.NOABase.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.NOABase.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="PyNOA2.NOABase.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.NOABase.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.NOABase.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.NOABase.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.NOABase.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.NOABase.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.NOABase.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.NOABase.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.NOABase.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.NOABase.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.NOABase.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.NOABase.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.NOABase.adapt"></a>

#### adapt()

<a id="PyNOA2.NOABase.appraise"></a>

#### appraise()

<a id="PyNOA2.NOABase.finalize"></a>

#### finalize()

<a id="PyNOA2.NOABase.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyNOA2.NOABase.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyNOA2.NOABase.initialize"></a>

#### initialize(arg2: SettingsBase)

<a id="PyNOA2.NOABase.is_converged"></a>

#### is_converged() → bool

<a id="PyNOA2.NOABase.is_terminated"></a>

#### is_terminated() → bool

<a id="PyNOA2.NOABase.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyNOA2.NOABase.set_equalities"></a>

#### set_equalities()

<a id="PyNOA2.NOABase.set_inequalities"></a>

#### set_inequalities()

<a id="PyNOA2.NOABase.set_inputs"></a>

#### set_inputs()

<a id="PyNOA2.NOABase.set_objectives"></a>

#### set_objectives()

<a id="PyNOA2.NOABase.set_terminated"></a>

#### set_terminated()

<a id="PyNOA2.OptimizerSettingsCMA"></a>

## *class* PyNOA2.OptimizerSettingsCMA

Bases: [`OptimizerSettingsNOABase`](#PyNOA2.OptimizerSettingsNOABase)

<a id="PyNOA2.OptimizerSettingsCMA.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.OptimizerSettingsCMA.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.OptimizerSettingsCMA.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x20e0b90>, 'set_defaults': <Boost.Python.function object at 0x20e0c10>, 'set_parent_size': <Boost.Python.function object at 0x213b3b0>, 'set_initial_sigma': <Boost.Python.function object at 0x213b430>, 'get_parent_size': <Boost.Python.function object at 0x2249ae0>, 'get_initial_sigma': <Boost.Python.function object at 0x2249b60>, '_\_annotations_\_': {}})*

<a id="PyNOA2.OptimizerSettingsCMA.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.OptimizerSettingsCMA.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.OptimizerSettingsCMA.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.OptimizerSettingsCMA.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.OptimizerSettingsCMA.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.OptimizerSettingsCMA.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsCMA.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.OptimizerSettingsCMA.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.OptimizerSettingsCMA.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.OptimizerSettingsCMA.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.OptimizerSettingsCMA.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.OptimizerSettingsCMA.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.OptimizerSettingsCMA.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.OptimizerSettingsCMA.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.OptimizerSettingsCMA.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsCMA.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.OptimizerSettingsCMA.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.OptimizerSettingsCMA.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.OptimizerSettingsCMA.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.OptimizerSettingsCMA.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.OptimizerSettingsCMA.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.OptimizerSettingsCMA.get_constraint_handling"></a>

#### get_constraint_handling() → [ConstraintHandling](#PyNOA2.ConstraintHandling)

<a id="PyNOA2.OptimizerSettingsCMA.get_fitness_method"></a>

#### get_fitness_method() → [FitnessMethod](#PyNOA2.FitnessMethod)

<a id="PyNOA2.OptimizerSettingsCMA.get_initial_sigma"></a>

#### get_initial_sigma() → float

<a id="PyNOA2.OptimizerSettingsCMA.get_max_evaluations"></a>

#### get_max_evaluations() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_max_generations"></a>

#### get_max_generations() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_parent_size"></a>

#### get_parent_size() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_population_size"></a>

#### get_population_size() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_search_strategy"></a>

#### get_search_strategy() → [SearchStrategy](#PyNOA2.SearchStrategy)

<a id="PyNOA2.OptimizerSettingsCMA.get_seed"></a>

#### get_seed() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_stagnation_generations"></a>

#### get_stagnation_generations() → int

<a id="PyNOA2.OptimizerSettingsCMA.get_start_population_size"></a>

#### get_start_population_size() → int

<a id="PyNOA2.OptimizerSettingsCMA.set_constraint_handling"></a>

#### set_constraint_handling(arg2: [ConstraintHandling](#PyNOA2.ConstraintHandling))

<a id="PyNOA2.OptimizerSettingsCMA.set_defaults"></a>

#### set_defaults(arg2: int, arg3: [SearchStrategy](#PyNOA2.SearchStrategy))

<a id="PyNOA2.OptimizerSettingsCMA.set_fitness_method"></a>

#### set_fitness_method(arg2: [FitnessMethod](#PyNOA2.FitnessMethod))

<a id="PyNOA2.OptimizerSettingsCMA.set_initial_sigma"></a>

#### set_initial_sigma(arg2: float)

<a id="PyNOA2.OptimizerSettingsCMA.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyNOA2.OptimizerSettingsCMA.set_max_generations"></a>

#### set_max_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_num_inequalities"></a>

#### set_num_inequalities(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_num_inputs"></a>

#### set_num_inputs(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_num_objectives"></a>

#### set_num_objectives(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_parent_size"></a>

#### set_parent_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_population_size"></a>

#### set_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_seed"></a>

#### set_seed(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_stagnation_generations"></a>

#### set_stagnation_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_start_designs"></a>

#### set_start_designs()

<a id="PyNOA2.OptimizerSettingsCMA.set_start_population_size"></a>

#### set_start_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsCMA.set_upper_bounds"></a>

#### set_upper_bounds()

<a id="PyNOA2.OptimizerSettingsEA"></a>

## *class* PyNOA2.OptimizerSettingsEA

Bases: [`OptimizerSettingsNOABase`](#PyNOA2.OptimizerSettingsNOABase)

<a id="PyNOA2.OptimizerSettingsEA.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.OptimizerSettingsEA.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.OptimizerSettingsEA.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2133610>, 'set_defaults': <Boost.Python.function object at 0x2133670>, 'set_selection_method': <Boost.Python.function object at 0x211add0>, 'set_ranking_method': <Boost.Python.function object at 0x211ae30>, 'set_mutation_method': <Boost.Python.function object at 0x22778d0>, 'set_num_recombination_methods': <Boost.Python.function object at 0x2277930>, 'set_recombination_method': <Boost.Python.function object at 0x21ec800>, 'set_parent_size': <Boost.Python.function object at 0x21ec860>, 'set_archive_size': <Boost.Python.function object at 0x21fe040>, 'set_tournament_size': <Boost.Python.function object at 0x21fe0a0>, 'set_crossover_probability': <Boost.Python.function object at 0x21d7bd0>, 'set_num_crossover_points': <Boost.Python.function object at 0x21d7c30>, 'set_distribution_parameter': <Boost.Python.function object at 0x2209860>, 'set_mutation_rate': <Boost.Python.function object at 0x22098c0>, 'set_mutation_stddev': <Boost.Python.function object at 0x22559a0>, 'get_selection_method': <Boost.Python.function object at 0x2255a00>, 'get_ranking_method': <Boost.Python.function object at 0x2343580>, 'get_mutation_method': <Boost.Python.function object at 0x23435e0>, 'get_num_recombination_methods': <Boost.Python.function object at 0x2498f60>, 'get_recombination_method': <Boost.Python.function object at 0x2498fc0>, 'get_parent_size': <Boost.Python.function object at 0x233a9b0>, 'get_archive_size': <Boost.Python.function object at 0x233aa10>, 'get_tournament_size': <Boost.Python.function object at 0x2396d70>, 'get_crossover_probability': <Boost.Python.function object at 0x2396dd0>, 'get_num_crossover_points': <Boost.Python.function object at 0x22eaed0>, 'get_distribution_parameter': <Boost.Python.function object at 0x22eaf30>, 'get_mutation_rate': <Boost.Python.function object at 0x238a060>, 'get_mutation_stddev_begin': <Boost.Python.function object at 0x238a0c0>, 'get_mutation_stddev_end': <Boost.Python.function object at 0x2256fc0>, '_\_annotations_\_': {}})*

<a id="PyNOA2.OptimizerSettingsEA.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.OptimizerSettingsEA.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.OptimizerSettingsEA.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.OptimizerSettingsEA.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.OptimizerSettingsEA.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.OptimizerSettingsEA.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsEA.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.OptimizerSettingsEA.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.OptimizerSettingsEA.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.OptimizerSettingsEA.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.OptimizerSettingsEA.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.OptimizerSettingsEA.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.OptimizerSettingsEA.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.OptimizerSettingsEA.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.OptimizerSettingsEA.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsEA.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.OptimizerSettingsEA.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.OptimizerSettingsEA.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.OptimizerSettingsEA.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.OptimizerSettingsEA.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.OptimizerSettingsEA.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.OptimizerSettingsEA.get_archive_size"></a>

#### get_archive_size() → int

<a id="PyNOA2.OptimizerSettingsEA.get_constraint_handling"></a>

#### get_constraint_handling() → [ConstraintHandling](#PyNOA2.ConstraintHandling)

<a id="PyNOA2.OptimizerSettingsEA.get_crossover_probability"></a>

#### get_crossover_probability(arg2: int) → float

<a id="PyNOA2.OptimizerSettingsEA.get_distribution_parameter"></a>

#### get_distribution_parameter(arg2: int) → float

<a id="PyNOA2.OptimizerSettingsEA.get_fitness_method"></a>

#### get_fitness_method() → [FitnessMethod](#PyNOA2.FitnessMethod)

<a id="PyNOA2.OptimizerSettingsEA.get_max_evaluations"></a>

#### get_max_evaluations() → int

<a id="PyNOA2.OptimizerSettingsEA.get_max_generations"></a>

#### get_max_generations() → int

<a id="PyNOA2.OptimizerSettingsEA.get_mutation_method"></a>

#### get_mutation_method() → [MutationMethod](#PyNOA2.MutationMethod)

<a id="PyNOA2.OptimizerSettingsEA.get_mutation_rate"></a>

#### get_mutation_rate() → float

<a id="PyNOA2.OptimizerSettingsEA.get_mutation_stddev_begin"></a>

#### get_mutation_stddev_begin() → float

<a id="PyNOA2.OptimizerSettingsEA.get_mutation_stddev_end"></a>

#### get_mutation_stddev_end() → float

<a id="PyNOA2.OptimizerSettingsEA.get_num_crossover_points"></a>

#### get_num_crossover_points(arg2: int) → int

<a id="PyNOA2.OptimizerSettingsEA.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyNOA2.OptimizerSettingsEA.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyNOA2.OptimizerSettingsEA.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyNOA2.OptimizerSettingsEA.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyNOA2.OptimizerSettingsEA.get_num_recombination_methods"></a>

#### get_num_recombination_methods() → int

<a id="PyNOA2.OptimizerSettingsEA.get_parent_size"></a>

#### get_parent_size() → int

<a id="PyNOA2.OptimizerSettingsEA.get_population_size"></a>

#### get_population_size() → int

<a id="PyNOA2.OptimizerSettingsEA.get_ranking_method"></a>

#### get_ranking_method() → [RankingMethod](#PyNOA2.RankingMethod)

<a id="PyNOA2.OptimizerSettingsEA.get_recombination_method"></a>

#### get_recombination_method(arg2: int) → [RecombinationMethod](#PyNOA2.RecombinationMethod)

<a id="PyNOA2.OptimizerSettingsEA.get_search_strategy"></a>

#### get_search_strategy() → [SearchStrategy](#PyNOA2.SearchStrategy)

<a id="PyNOA2.OptimizerSettingsEA.get_seed"></a>

#### get_seed() → int

<a id="PyNOA2.OptimizerSettingsEA.get_selection_method"></a>

#### get_selection_method() → [SelectionMethod](#PyNOA2.SelectionMethod)

<a id="PyNOA2.OptimizerSettingsEA.get_stagnation_generations"></a>

#### get_stagnation_generations() → int

<a id="PyNOA2.OptimizerSettingsEA.get_start_population_size"></a>

#### get_start_population_size() → int

<a id="PyNOA2.OptimizerSettingsEA.get_tournament_size"></a>

#### get_tournament_size() → int

<a id="PyNOA2.OptimizerSettingsEA.set_archive_size"></a>

#### set_archive_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_constraint_handling"></a>

#### set_constraint_handling(arg2: [ConstraintHandling](#PyNOA2.ConstraintHandling))

<a id="PyNOA2.OptimizerSettingsEA.set_crossover_probability"></a>

#### set_crossover_probability(arg2: int, arg3: float)

<a id="PyNOA2.OptimizerSettingsEA.set_defaults"></a>

#### set_defaults(arg2: int, arg3: [SearchStrategy](#PyNOA2.SearchStrategy))

<a id="PyNOA2.OptimizerSettingsEA.set_distribution_parameter"></a>

#### set_distribution_parameter(arg2: int, arg3: float)

<a id="PyNOA2.OptimizerSettingsEA.set_fitness_method"></a>

#### set_fitness_method(arg2: [FitnessMethod](#PyNOA2.FitnessMethod))

<a id="PyNOA2.OptimizerSettingsEA.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyNOA2.OptimizerSettingsEA.set_max_generations"></a>

#### set_max_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_mutation_method"></a>

#### set_mutation_method(arg2: [MutationMethod](#PyNOA2.MutationMethod))

<a id="PyNOA2.OptimizerSettingsEA.set_mutation_rate"></a>

#### set_mutation_rate(arg2: float)

<a id="PyNOA2.OptimizerSettingsEA.set_mutation_stddev"></a>

#### set_mutation_stddev(arg2: float, arg3: float)

<a id="PyNOA2.OptimizerSettingsEA.set_num_crossover_points"></a>

#### set_num_crossover_points(arg2: int, arg3: int)

<a id="PyNOA2.OptimizerSettingsEA.set_num_inequalities"></a>

#### set_num_inequalities(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_num_inputs"></a>

#### set_num_inputs(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_num_objectives"></a>

#### set_num_objectives(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_num_recombination_methods"></a>

#### set_num_recombination_methods(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_parent_size"></a>

#### set_parent_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_population_size"></a>

#### set_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_ranking_method"></a>

#### set_ranking_method(arg2: [RankingMethod](#PyNOA2.RankingMethod))

<a id="PyNOA2.OptimizerSettingsEA.set_recombination_method"></a>

#### set_recombination_method(arg2: int, arg3: [RecombinationMethod](#PyNOA2.RecombinationMethod))

<a id="PyNOA2.OptimizerSettingsEA.set_seed"></a>

#### set_seed(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_selection_method"></a>

#### set_selection_method(arg2: [SelectionMethod](#PyNOA2.SelectionMethod))

<a id="PyNOA2.OptimizerSettingsEA.set_stagnation_generations"></a>

#### set_stagnation_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_start_designs"></a>

#### set_start_designs()

<a id="PyNOA2.OptimizerSettingsEA.set_start_population_size"></a>

#### set_start_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_tournament_size"></a>

#### set_tournament_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsEA.set_upper_bounds"></a>

#### set_upper_bounds()

<a id="PyNOA2.OptimizerSettingsNOABase"></a>

## *class* PyNOA2.OptimizerSettingsNOABase

Bases: [`SettingsBase`](PyOptimizerBase.md#PyOptimizerBase.SettingsBase)

<a id="PyNOA2.OptimizerSettingsNOABase.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.OptimizerSettingsNOABase.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.OptimizerSettingsNOABase.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_init_\_': <built-in function \_\_init_\_>, 'get_max_evaluations': <Boost.Python.function object at 0x212aaa0>, 'get_search_strategy': <Boost.Python.function object at 0x212ab00>, 'set_max_generations': <Boost.Python.function object at 0x21d6a10>, 'set_stagnation_generations': <Boost.Python.function object at 0x21d6a70>, 'set_start_population_size': <Boost.Python.function object at 0x22333b0>, 'set_population_size': <Boost.Python.function object at 0x2233410>, 'set_fitness_method': <Boost.Python.function object at 0x2244b80>, 'set_constraint_handling': <Boost.Python.function object at 0x2244be0>, 'set_seed': <Boost.Python.function object at 0x23399e0>, 'get_max_generations': <Boost.Python.function object at 0x239c2e0>, 'get_stagnation_generations': <Boost.Python.function object at 0x23edba0>, 'get_start_population_size': <Boost.Python.function object at 0x23b6060>, 'get_population_size': <Boost.Python.function object at 0x240dbf0>, 'get_fitness_method': <Boost.Python.function object at 0x22db3a0>, 'get_constraint_handling': <Boost.Python.function object at 0x2407690>, 'get_seed': <Boost.Python.function object at 0x211c600>, '_\_annotations_\_': {}})*

<a id="PyNOA2.OptimizerSettingsNOABase.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.OptimizerSettingsNOABase.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.OptimizerSettingsNOABase.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.OptimizerSettingsNOABase.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.OptimizerSettingsNOABase.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.OptimizerSettingsNOABase.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsNOABase.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.OptimizerSettingsNOABase.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.OptimizerSettingsNOABase.__init__"></a>

#### \_\_init_\_()

Raises an exception
This class cannot be instantiated from Python

<a id="PyNOA2.OptimizerSettingsNOABase.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.OptimizerSettingsNOABase.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.OptimizerSettingsNOABase.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.OptimizerSettingsNOABase.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.OptimizerSettingsNOABase.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.OptimizerSettingsNOABase.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsNOABase.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.OptimizerSettingsNOABase.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.OptimizerSettingsNOABase.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.OptimizerSettingsNOABase.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.OptimizerSettingsNOABase.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.OptimizerSettingsNOABase.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.OptimizerSettingsNOABase.get_constraint_handling"></a>

#### get_constraint_handling() → [ConstraintHandling](#PyNOA2.ConstraintHandling)

<a id="PyNOA2.OptimizerSettingsNOABase.get_fitness_method"></a>

#### get_fitness_method() → [FitnessMethod](#PyNOA2.FitnessMethod)

<a id="PyNOA2.OptimizerSettingsNOABase.get_max_evaluations"></a>

#### get_max_evaluations() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_max_generations"></a>

#### get_max_generations() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_population_size"></a>

#### get_population_size() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_search_strategy"></a>

#### get_search_strategy() → [SearchStrategy](#PyNOA2.SearchStrategy)

<a id="PyNOA2.OptimizerSettingsNOABase.get_seed"></a>

#### get_seed() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_stagnation_generations"></a>

#### get_stagnation_generations() → int

<a id="PyNOA2.OptimizerSettingsNOABase.get_start_population_size"></a>

#### get_start_population_size() → int

<a id="PyNOA2.OptimizerSettingsNOABase.set_constraint_handling"></a>

#### set_constraint_handling(arg2: [ConstraintHandling](#PyNOA2.ConstraintHandling))

<a id="PyNOA2.OptimizerSettingsNOABase.set_defaults"></a>

#### set_defaults()

<a id="PyNOA2.OptimizerSettingsNOABase.set_fitness_method"></a>

#### set_fitness_method(arg2: [FitnessMethod](#PyNOA2.FitnessMethod))

<a id="PyNOA2.OptimizerSettingsNOABase.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyNOA2.OptimizerSettingsNOABase.set_max_generations"></a>

#### set_max_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_num_inequalities"></a>

#### set_num_inequalities(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_num_inputs"></a>

#### set_num_inputs(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_num_objectives"></a>

#### set_num_objectives(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_population_size"></a>

#### set_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_seed"></a>

#### set_seed(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_stagnation_generations"></a>

#### set_stagnation_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_start_designs"></a>

#### set_start_designs()

<a id="PyNOA2.OptimizerSettingsNOABase.set_start_population_size"></a>

#### set_start_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsNOABase.set_upper_bounds"></a>

#### set_upper_bounds()

<a id="PyNOA2.OptimizerSettingsPSO"></a>

## *class* PyNOA2.OptimizerSettingsPSO

Bases: [`OptimizerSettingsNOABase`](#PyNOA2.OptimizerSettingsNOABase)

<a id="PyNOA2.OptimizerSettingsPSO.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.OptimizerSettingsPSO.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.OptimizerSettingsPSO.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x2355e10>, 'set_defaults': <Boost.Python.function object at 0x25df9b0>, 'set_inertia_weight_begin': <Boost.Python.function object at 0x23da250>, 'set_inertia_weight_end': <Boost.Python.function object at 0x2415c80>, 'set_personal_acccoeff_begin': <Boost.Python.function object at 0x22c15b0>, 'set_personal_acccoeff_end': <Boost.Python.function object at 0x22c1630>, 'set_global_acccoeff_begin': <Boost.Python.function object at 0x2301620>, 'set_global_acccoeff_end': <Boost.Python.function object at 0x23016a0>, 'set_passive_congrcoeff_begin': <Boost.Python.function object at 0x234c300>, 'set_passive_congrcoeff_end': <Boost.Python.function object at 0x234c380>, 'get_inertia_weight_begin': <Boost.Python.function object at 0x23c84e0>, 'get_inertia_weight_end': <Boost.Python.function object at 0x23c8560>, 'get_personal_acccoeff_begin': <Boost.Python.function object at 0x22efae0>, 'get_personal_acccoeff_end': <Boost.Python.function object at 0x22efb60>, 'get_global_acccoeff_begin': <Boost.Python.function object at 0x223baa0>, 'get_global_acccoeff_end': <Boost.Python.function object at 0x223bb20>, 'get_passive_congrcoeff_begin': <Boost.Python.function object at 0x2397220>, 'get_passive_congrcoeff_end': <Boost.Python.function object at 0x23972a0>, '_\_annotations_\_': {}})*

<a id="PyNOA2.OptimizerSettingsPSO.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.OptimizerSettingsPSO.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.OptimizerSettingsPSO.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.OptimizerSettingsPSO.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.OptimizerSettingsPSO.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.OptimizerSettingsPSO.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsPSO.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.OptimizerSettingsPSO.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.OptimizerSettingsPSO.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.OptimizerSettingsPSO.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.OptimizerSettingsPSO.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.OptimizerSettingsPSO.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.OptimizerSettingsPSO.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.OptimizerSettingsPSO.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.OptimizerSettingsPSO.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsPSO.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.OptimizerSettingsPSO.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.OptimizerSettingsPSO.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.OptimizerSettingsPSO.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.OptimizerSettingsPSO.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.OptimizerSettingsPSO.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.OptimizerSettingsPSO.get_constraint_handling"></a>

#### get_constraint_handling() → [ConstraintHandling](#PyNOA2.ConstraintHandling)

<a id="PyNOA2.OptimizerSettingsPSO.get_fitness_method"></a>

#### get_fitness_method() → [FitnessMethod](#PyNOA2.FitnessMethod)

<a id="PyNOA2.OptimizerSettingsPSO.get_global_acccoeff_begin"></a>

#### get_global_acccoeff_begin() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_global_acccoeff_end"></a>

#### get_global_acccoeff_end() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_inertia_weight_begin"></a>

#### get_inertia_weight_begin() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_inertia_weight_end"></a>

#### get_inertia_weight_end() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_max_evaluations"></a>

#### get_max_evaluations() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_max_generations"></a>

#### get_max_generations() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_passive_congrcoeff_begin"></a>

#### get_passive_congrcoeff_begin() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_passive_congrcoeff_end"></a>

#### get_passive_congrcoeff_end() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_personal_acccoeff_begin"></a>

#### get_personal_acccoeff_begin() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_personal_acccoeff_end"></a>

#### get_personal_acccoeff_end() → float

<a id="PyNOA2.OptimizerSettingsPSO.get_population_size"></a>

#### get_population_size() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_search_strategy"></a>

#### get_search_strategy() → [SearchStrategy](#PyNOA2.SearchStrategy)

<a id="PyNOA2.OptimizerSettingsPSO.get_seed"></a>

#### get_seed() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_stagnation_generations"></a>

#### get_stagnation_generations() → int

<a id="PyNOA2.OptimizerSettingsPSO.get_start_population_size"></a>

#### get_start_population_size() → int

<a id="PyNOA2.OptimizerSettingsPSO.set_constraint_handling"></a>

#### set_constraint_handling(arg2: [ConstraintHandling](#PyNOA2.ConstraintHandling))

<a id="PyNOA2.OptimizerSettingsPSO.set_defaults"></a>

#### set_defaults(arg2: int, arg3: [SearchStrategy](#PyNOA2.SearchStrategy))

<a id="PyNOA2.OptimizerSettingsPSO.set_fitness_method"></a>

#### set_fitness_method(arg2: [FitnessMethod](#PyNOA2.FitnessMethod))

<a id="PyNOA2.OptimizerSettingsPSO.set_global_acccoeff_begin"></a>

#### set_global_acccoeff_begin(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_global_acccoeff_end"></a>

#### set_global_acccoeff_end(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_inertia_weight_begin"></a>

#### set_inertia_weight_begin(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_inertia_weight_end"></a>

#### set_inertia_weight_end(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyNOA2.OptimizerSettingsPSO.set_max_generations"></a>

#### set_max_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_num_inequalities"></a>

#### set_num_inequalities(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_num_inputs"></a>

#### set_num_inputs(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_num_objectives"></a>

#### set_num_objectives(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_passive_congrcoeff_begin"></a>

#### set_passive_congrcoeff_begin(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_passive_congrcoeff_end"></a>

#### set_passive_congrcoeff_end(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_personal_acccoeff_begin"></a>

#### set_personal_acccoeff_begin(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_personal_acccoeff_end"></a>

#### set_personal_acccoeff_end(arg2: float)

<a id="PyNOA2.OptimizerSettingsPSO.set_population_size"></a>

#### set_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_seed"></a>

#### set_seed(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_stagnation_generations"></a>

#### set_stagnation_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_start_designs"></a>

#### set_start_designs()

<a id="PyNOA2.OptimizerSettingsPSO.set_start_population_size"></a>

#### set_start_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsPSO.set_upper_bounds"></a>

#### set_upper_bounds()

<a id="PyNOA2.OptimizerSettingsSDI"></a>

## *class* PyNOA2.OptimizerSettingsSDI

Bases: [`OptimizerSettingsNOABase`](#PyNOA2.OptimizerSettingsNOABase)

<a id="PyNOA2.OptimizerSettingsSDI.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.OptimizerSettingsSDI.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.OptimizerSettingsSDI.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 40, '_\_init_\_': <Boost.Python.function object at 0x233a570>, 'set_defaults': <Boost.Python.function object at 0x23c7670>, 'set_sampling_bounds_width': <Boost.Python.function object at 0x23c76f0>, 'get_sampling_bounds_width': <Boost.Python.function object at 0x233ee80>, '_\_annotations_\_': {}})*

<a id="PyNOA2.OptimizerSettingsSDI.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.OptimizerSettingsSDI.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.OptimizerSettingsSDI.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.OptimizerSettingsSDI.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.OptimizerSettingsSDI.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.OptimizerSettingsSDI.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsSDI.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.OptimizerSettingsSDI.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.OptimizerSettingsSDI.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.OptimizerSettingsSDI.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.OptimizerSettingsSDI.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.OptimizerSettingsSDI.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.OptimizerSettingsSDI.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.OptimizerSettingsSDI.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.OptimizerSettingsSDI.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.OptimizerSettingsSDI.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.OptimizerSettingsSDI.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.OptimizerSettingsSDI.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.OptimizerSettingsSDI.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.OptimizerSettingsSDI.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.OptimizerSettingsSDI.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.OptimizerSettingsSDI.get_constraint_handling"></a>

#### get_constraint_handling() → [ConstraintHandling](#PyNOA2.ConstraintHandling)

<a id="PyNOA2.OptimizerSettingsSDI.get_fitness_method"></a>

#### get_fitness_method() → [FitnessMethod](#PyNOA2.FitnessMethod)

<a id="PyNOA2.OptimizerSettingsSDI.get_max_evaluations"></a>

#### get_max_evaluations() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_max_generations"></a>

#### get_max_generations() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_num_equalities"></a>

#### get_num_equalities() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_num_inequalities"></a>

#### get_num_inequalities() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_num_inputs"></a>

#### get_num_inputs() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_num_objectives"></a>

#### get_num_objectives() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_population_size"></a>

#### get_population_size() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_sampling_bounds_width"></a>

#### get_sampling_bounds_width() → float

<a id="PyNOA2.OptimizerSettingsSDI.get_search_strategy"></a>

#### get_search_strategy() → [SearchStrategy](#PyNOA2.SearchStrategy)

<a id="PyNOA2.OptimizerSettingsSDI.get_seed"></a>

#### get_seed() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_stagnation_generations"></a>

#### get_stagnation_generations() → int

<a id="PyNOA2.OptimizerSettingsSDI.get_start_population_size"></a>

#### get_start_population_size() → int

<a id="PyNOA2.OptimizerSettingsSDI.set_constraint_handling"></a>

#### set_constraint_handling(arg2: [ConstraintHandling](#PyNOA2.ConstraintHandling))

<a id="PyNOA2.OptimizerSettingsSDI.set_defaults"></a>

#### set_defaults(arg2: int, arg3: [SearchStrategy](#PyNOA2.SearchStrategy))

<a id="PyNOA2.OptimizerSettingsSDI.set_fitness_method"></a>

#### set_fitness_method(arg2: [FitnessMethod](#PyNOA2.FitnessMethod))

<a id="PyNOA2.OptimizerSettingsSDI.set_lower_bounds"></a>

#### set_lower_bounds()

<a id="PyNOA2.OptimizerSettingsSDI.set_max_generations"></a>

#### set_max_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_num_inequalities"></a>

#### set_num_inequalities(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_num_inputs"></a>

#### set_num_inputs(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_num_objectives"></a>

#### set_num_objectives(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_population_size"></a>

#### set_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_sampling_bounds_width"></a>

#### set_sampling_bounds_width(arg2: float)

<a id="PyNOA2.OptimizerSettingsSDI.set_seed"></a>

#### set_seed(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_stagnation_generations"></a>

#### set_stagnation_generations(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_start_designs"></a>

#### set_start_designs()

<a id="PyNOA2.OptimizerSettingsSDI.set_start_population_size"></a>

#### set_start_population_size(arg2: int)

<a id="PyNOA2.OptimizerSettingsSDI.set_upper_bounds"></a>

#### set_upper_bounds()

<a id="PyNOA2.PSO"></a>

## *class* PyNOA2.PSO

Bases: [`NOABase`](#PyNOA2.NOABase)

<a id="PyNOA2.PSO.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.PSO.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.PSO.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 3208, '_\_init_\_': <Boost.Python.function object at 0x23360e0>, '_\_annotations_\_': {}})*

<a id="PyNOA2.PSO.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.PSO.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.PSO.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.PSO.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.PSO.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.PSO.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.PSO.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.PSO.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.PSO.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.PSO.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.PSO.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.PSO.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.PSO.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.PSO.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.PSO.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.PSO.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.PSO.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.PSO.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.PSO.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.PSO.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.PSO.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.PSO.adapt"></a>

#### adapt()

<a id="PyNOA2.PSO.appraise"></a>

#### appraise()

<a id="PyNOA2.PSO.finalize"></a>

#### finalize()

<a id="PyNOA2.PSO.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyNOA2.PSO.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyNOA2.PSO.initialize"></a>

#### initialize(arg2: SettingsBase)

<a id="PyNOA2.PSO.is_converged"></a>

#### is_converged() → bool

<a id="PyNOA2.PSO.is_terminated"></a>

#### is_terminated() → bool

<a id="PyNOA2.PSO.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyNOA2.PSO.set_equalities"></a>

#### set_equalities()

<a id="PyNOA2.PSO.set_inequalities"></a>

#### set_inequalities()

<a id="PyNOA2.PSO.set_inputs"></a>

#### set_inputs()

<a id="PyNOA2.PSO.set_objectives"></a>

#### set_objectives()

<a id="PyNOA2.PSO.set_terminated"></a>

#### set_terminated()

<a id="PyNOA2.RankingMethod"></a>

## *class* PyNOA2.RankingMethod

Bases: `enum`

**Enumeration**

<a id="PyNOA2.RankingMethod.EXPONENTIAL"></a>

#### EXPONENTIAL *= PyNOA2.RankingMethod.EXPONENTIAL*

<a id="PyNOA2.RankingMethod.LINEAR"></a>

#### LINEAR *= PyNOA2.RankingMethod.LINEAR*

<a id="PyNOA2.RankingMethod.PARETO"></a>

#### PARETO *= PyNOA2.RankingMethod.PARETO*

<a id="PyNOA2.RankingMethod.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.RankingMethod.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.RankingMethod.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.RankingMethod.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.RankingMethod.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.RankingMethod.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.RankingMethod.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.RankingMethod.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.RankingMethod.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.RankingMethod.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.RankingMethod.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.RankingMethod.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.RankingMethod.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.RankingMethod.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.RankingMethod.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.RankingMethod.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.RankingMethod.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.RankingMethod.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.RankingMethod.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.RankingMethod.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.RankingMethod.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.RankingMethod.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.RankingMethod.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.RankingMethod.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.RankingMethod.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.RankingMethod.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.RankingMethod.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.RankingMethod.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.RankingMethod.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.RankingMethod.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.RankingMethod.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.RankingMethod.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.RankingMethod.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.RankingMethod.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.RankingMethod.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.RankingMethod.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.RankingMethod.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.RankingMethod.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.RankingMethod.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.RankingMethod.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.RankingMethod.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.RankingMethod.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.RankingMethod.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.RankingMethod.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.RankingMethod.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.RankingMethod.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.RankingMethod.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.RankingMethod.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.RankingMethod.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.RankingMethod.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.RankingMethod.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.RankingMethod.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.RankingMethod.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.RankingMethod.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.RankingMethod.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.RankingMethod.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.RankingMethod.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.RankingMethod.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.RankingMethod.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.RankingMethod.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.RankingMethod.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.RankingMethod.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.RankingMethod.as_integer_ratio"></a>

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

<a id="PyNOA2.RankingMethod.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.RankingMethod.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.RankingMethod.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.RankingMethod.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.RankingMethod.from_bytes"></a>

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

<a id="PyNOA2.RankingMethod.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.RankingMethod.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.RankingMethod.name"></a>

#### name

<a id="PyNOA2.RankingMethod.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.RankingMethod.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.RankingMethod.to_bytes"></a>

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

<a id="PyNOA2.RecombinationMethod"></a>

## *class* PyNOA2.RecombinationMethod

Bases: `enum`

**Enumeration**

<a id="PyNOA2.RecombinationMethod.ARITHMETIC"></a>

#### ARITHMETIC *= PyNOA2.RecombinationMethod.ARITHMETIC*

<a id="PyNOA2.RecombinationMethod.COPY"></a>

#### COPY *= PyNOA2.RecombinationMethod.COPY*

<a id="PyNOA2.RecombinationMethod.MULTIPOINT"></a>

#### MULTIPOINT *= PyNOA2.RecombinationMethod.MULTIPOINT*

<a id="PyNOA2.RecombinationMethod.SIMULATED_BINARY"></a>

#### SIMULATED_BINARY *= PyNOA2.RecombinationMethod.SIMULATED_BINARY*

<a id="PyNOA2.RecombinationMethod.SINGLEPOINT"></a>

#### SINGLEPOINT *= PyNOA2.RecombinationMethod.SINGLEPOINT*

<a id="PyNOA2.RecombinationMethod.UNIFORM"></a>

#### UNIFORM *= PyNOA2.RecombinationMethod.UNIFORM*

<a id="PyNOA2.RecombinationMethod.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.RecombinationMethod.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.RecombinationMethod.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.RecombinationMethod.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.RecombinationMethod.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.RecombinationMethod.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.RecombinationMethod.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.RecombinationMethod.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.RecombinationMethod.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.RecombinationMethod.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.RecombinationMethod.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.RecombinationMethod.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.RecombinationMethod.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.RecombinationMethod.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.RecombinationMethod.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.RecombinationMethod.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.RecombinationMethod.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.RecombinationMethod.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.RecombinationMethod.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.RecombinationMethod.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.RecombinationMethod.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.RecombinationMethod.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.RecombinationMethod.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.RecombinationMethod.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.RecombinationMethod.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.RecombinationMethod.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.RecombinationMethod.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.RecombinationMethod.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.RecombinationMethod.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.RecombinationMethod.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.RecombinationMethod.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.RecombinationMethod.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.RecombinationMethod.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.RecombinationMethod.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.RecombinationMethod.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.RecombinationMethod.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.RecombinationMethod.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.RecombinationMethod.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.RecombinationMethod.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.RecombinationMethod.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.RecombinationMethod.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.RecombinationMethod.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.RecombinationMethod.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.RecombinationMethod.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.RecombinationMethod.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.RecombinationMethod.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.RecombinationMethod.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.RecombinationMethod.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.RecombinationMethod.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.RecombinationMethod.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.RecombinationMethod.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.RecombinationMethod.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.RecombinationMethod.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.RecombinationMethod.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.RecombinationMethod.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.RecombinationMethod.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.RecombinationMethod.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.RecombinationMethod.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.RecombinationMethod.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.RecombinationMethod.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.RecombinationMethod.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.RecombinationMethod.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.RecombinationMethod.as_integer_ratio"></a>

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

<a id="PyNOA2.RecombinationMethod.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.RecombinationMethod.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.RecombinationMethod.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.RecombinationMethod.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.RecombinationMethod.from_bytes"></a>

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

<a id="PyNOA2.RecombinationMethod.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.RecombinationMethod.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.RecombinationMethod.name"></a>

#### name

<a id="PyNOA2.RecombinationMethod.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.RecombinationMethod.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.RecombinationMethod.to_bytes"></a>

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

<a id="PyNOA2.SDI"></a>

## *class* PyNOA2.SDI

Bases: [`NOABase`](#PyNOA2.NOABase)

<a id="PyNOA2.SDI.__class__"></a>

#### \_\_class_\_

alias of `class`

<a id="PyNOA2.SDI.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.SDI.__dict__"></a>

#### \_\_dict_\_ *= mappingproxy({'_\_module_\_': 'PyNOA2', '_\_doc_\_': None, '_\_reduce_\_': <Boost.Python.function object at 0x1b27b80>, '_\_instance_size_\_': 3168, '_\_init_\_': <Boost.Python.function object at 0x2511760>, '_\_annotations_\_': {}})*

<a id="PyNOA2.SDI.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.SDI.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.SDI.__format__"></a>

#### \_\_format_\_(format_spec, /)

Default object formatter.

Return str(self) if format_spec is empty. Raise TypeError otherwise.

<a id="PyNOA2.SDI.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.SDI.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.SDI.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.SDI.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.SDI.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.SDI.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.SDI.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.SDI.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.SDI.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.SDI.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.SDI.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.SDI.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.SDI.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.SDI.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.SDI.__sizeof__"></a>

#### \_\_sizeof_\_()

Size of object in memory, in bytes.

<a id="PyNOA2.SDI.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.SDI.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.SDI.__weakref__"></a>

#### \_\_weakref_\_

<a id="PyNOA2.SDI.adapt"></a>

#### adapt()

<a id="PyNOA2.SDI.appraise"></a>

#### appraise()

<a id="PyNOA2.SDI.finalize"></a>

#### finalize()

<a id="PyNOA2.SDI.get_best_design_numbers"></a>

#### get_best_design_numbers() → object

<a id="PyNOA2.SDI.get_num_awaiting_designs"></a>

#### get_num_awaiting_designs() → int

<a id="PyNOA2.SDI.initialize"></a>

#### initialize(arg2: SettingsBase)

<a id="PyNOA2.SDI.is_converged"></a>

#### is_converged() → bool

<a id="PyNOA2.SDI.is_terminated"></a>

#### is_terminated() → bool

<a id="PyNOA2.SDI.set_criteria_success_info"></a>

#### set_criteria_success_info()

<a id="PyNOA2.SDI.set_equalities"></a>

#### set_equalities()

<a id="PyNOA2.SDI.set_inequalities"></a>

#### set_inequalities()

<a id="PyNOA2.SDI.set_inputs"></a>

#### set_inputs()

<a id="PyNOA2.SDI.set_objectives"></a>

#### set_objectives()

<a id="PyNOA2.SDI.set_terminated"></a>

#### set_terminated()

<a id="PyNOA2.SearchStrategy"></a>

## *class* PyNOA2.SearchStrategy

Bases: `enum`

**Enumeration**

<a id="PyNOA2.SearchStrategy.BALANCED"></a>

#### BALANCED *= PyNOA2.SearchStrategy.BALANCED*

<a id="PyNOA2.SearchStrategy.GLOBAL"></a>

#### GLOBAL *= PyNOA2.SearchStrategy.GLOBAL*

<a id="PyNOA2.SearchStrategy.LOCAL"></a>

#### LOCAL *= PyNOA2.SearchStrategy.LOCAL*

<a id="PyNOA2.SearchStrategy.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.SearchStrategy.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.SearchStrategy.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.SearchStrategy.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.SearchStrategy.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.SearchStrategy.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.SearchStrategy.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.SearchStrategy.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.SearchStrategy.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.SearchStrategy.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.SearchStrategy.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.SearchStrategy.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.SearchStrategy.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.SearchStrategy.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.SearchStrategy.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.SearchStrategy.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.SearchStrategy.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.SearchStrategy.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.SearchStrategy.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.SearchStrategy.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.SearchStrategy.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.SearchStrategy.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.SearchStrategy.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.SearchStrategy.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.SearchStrategy.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.SearchStrategy.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.SearchStrategy.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.SearchStrategy.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.SearchStrategy.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.SearchStrategy.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.SearchStrategy.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.SearchStrategy.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.SearchStrategy.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.SearchStrategy.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.SearchStrategy.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.SearchStrategy.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.SearchStrategy.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.SearchStrategy.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.SearchStrategy.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.SearchStrategy.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.SearchStrategy.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.SearchStrategy.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.SearchStrategy.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.SearchStrategy.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.SearchStrategy.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.SearchStrategy.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.SearchStrategy.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.SearchStrategy.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.SearchStrategy.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.SearchStrategy.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.SearchStrategy.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.SearchStrategy.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.SearchStrategy.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.SearchStrategy.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.SearchStrategy.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.SearchStrategy.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.SearchStrategy.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.SearchStrategy.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.SearchStrategy.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.SearchStrategy.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.SearchStrategy.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.SearchStrategy.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.SearchStrategy.as_integer_ratio"></a>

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

<a id="PyNOA2.SearchStrategy.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.SearchStrategy.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.SearchStrategy.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.SearchStrategy.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.SearchStrategy.from_bytes"></a>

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

<a id="PyNOA2.SearchStrategy.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.SearchStrategy.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.SearchStrategy.name"></a>

#### name

<a id="PyNOA2.SearchStrategy.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.SearchStrategy.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.SearchStrategy.to_bytes"></a>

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

<a id="PyNOA2.SelectionMethod"></a>

## *class* PyNOA2.SelectionMethod

Bases: `enum`

**Enumeration**

<a id="PyNOA2.SelectionMethod.ROULETTE"></a>

#### ROULETTE *= PyNOA2.SelectionMethod.ROULETTE*

<a id="PyNOA2.SelectionMethod.STOCHASTIC"></a>

#### STOCHASTIC *= PyNOA2.SelectionMethod.STOCHASTIC*

<a id="PyNOA2.SelectionMethod.TOURNAMENT"></a>

#### TOURNAMENT *= PyNOA2.SelectionMethod.TOURNAMENT*

<a id="PyNOA2.SelectionMethod.__abs__"></a>

#### \_\_abs_\_()

abs(self)

<a id="PyNOA2.SelectionMethod.__add__"></a>

#### \_\_add_\_(value, /)

Return self+value.

<a id="PyNOA2.SelectionMethod.__and__"></a>

#### \_\_and_\_(value, /)

Return self&value.

<a id="PyNOA2.SelectionMethod.__bool__"></a>

#### \_\_bool_\_()

True if self else False

<a id="PyNOA2.SelectionMethod.__ceil__"></a>

#### \_\_ceil_\_()

Ceiling of an Integral returns itself.

<a id="PyNOA2.SelectionMethod.__class__"></a>

#### \_\_class_\_

alias of `type`

<a id="PyNOA2.SelectionMethod.__delattr__"></a>

#### \_\_delattr_\_(name, /)

Implement delattr(self, name).

<a id="PyNOA2.SelectionMethod.__dir__"></a>

#### \_\_dir_\_()

Default dir() implementation.

<a id="PyNOA2.SelectionMethod.__divmod__"></a>

#### \_\_divmod_\_(value, /)

Return divmod(self, value).

<a id="PyNOA2.SelectionMethod.__eq__"></a>

#### \_\_eq_\_(value, /)

Return self==value.

<a id="PyNOA2.SelectionMethod.__float__"></a>

#### \_\_float_\_()

float(self)

<a id="PyNOA2.SelectionMethod.__floor__"></a>

#### \_\_floor_\_()

Flooring an Integral returns itself.

<a id="PyNOA2.SelectionMethod.__floordiv__"></a>

#### \_\_floordiv_\_(value, /)

Return self//value.

<a id="PyNOA2.SelectionMethod.__format__"></a>

#### \_\_format_\_(format_spec, /)

Convert to a string according to format_spec.

<a id="PyNOA2.SelectionMethod.__ge__"></a>

#### \_\_ge_\_(value, /)

Return self>=value.

<a id="PyNOA2.SelectionMethod.__getattribute__"></a>

#### \_\_getattribute_\_(name, /)

Return getattr(self, name).

<a id="PyNOA2.SelectionMethod.__getnewargs__"></a>

#### \_\_getnewargs_\_()

<a id="PyNOA2.SelectionMethod.__getstate__"></a>

#### \_\_getstate_\_()

Helper for pickle.

<a id="PyNOA2.SelectionMethod.__gt__"></a>

#### \_\_gt_\_(value, /)

Return self>value.

<a id="PyNOA2.SelectionMethod.__hash__"></a>

#### \_\_hash_\_()

Return hash(self).

<a id="PyNOA2.SelectionMethod.__index__"></a>

#### \_\_index_\_()

Return self converted to an integer, if self is suitable for use as an index into a list.

<a id="PyNOA2.SelectionMethod.__init__"></a>

#### \_\_init_\_()

<a id="PyNOA2.SelectionMethod.__init_subclass__"></a>

#### \_\_init_subclass_\_()

This method is called when a class is subclassed.

The default implementation does nothing. It may be
overridden to extend subclasses.

<a id="PyNOA2.SelectionMethod.__int__"></a>

#### \_\_int_\_()

int(self)

<a id="PyNOA2.SelectionMethod.__invert__"></a>

#### \_\_invert_\_()

~self

<a id="PyNOA2.SelectionMethod.__le__"></a>

#### \_\_le_\_(value, /)

Return self<=value.

<a id="PyNOA2.SelectionMethod.__lshift__"></a>

#### \_\_lshift_\_(value, /)

Return self<<value.

<a id="PyNOA2.SelectionMethod.__lt__"></a>

#### \_\_lt_\_(value, /)

Return self<value.

<a id="PyNOA2.SelectionMethod.__mod__"></a>

#### \_\_mod_\_(value, /)

Return self%value.

<a id="PyNOA2.SelectionMethod.__mul__"></a>

#### \_\_mul_\_(value, /)

Return self\*value.

<a id="PyNOA2.SelectionMethod.__ne__"></a>

#### \_\_ne_\_(value, /)

Return self!=value.

<a id="PyNOA2.SelectionMethod.__neg__"></a>

#### \_\_neg_\_()

-self

<a id="PyNOA2.SelectionMethod.__new__"></a>

#### \_\_new_\_(\*\*kwargs)

<a id="PyNOA2.SelectionMethod.__or__"></a>

#### \_\_or_\_(value, /)

Return self|value.

<a id="PyNOA2.SelectionMethod.__pos__"></a>

#### \_\_pos_\_()

+self

<a id="PyNOA2.SelectionMethod.__pow__"></a>

#### \_\_pow_\_(value, mod=None, /)

Return pow(self, value, mod).

<a id="PyNOA2.SelectionMethod.__radd__"></a>

#### \_\_radd_\_(value, /)

Return value+self.

<a id="PyNOA2.SelectionMethod.__rand__"></a>

#### \_\_rand_\_(value, /)

Return value&self.

<a id="PyNOA2.SelectionMethod.__rdivmod__"></a>

#### \_\_rdivmod_\_(value, /)

Return divmod(value, self).

<a id="PyNOA2.SelectionMethod.__reduce__"></a>

#### \_\_reduce_\_()

Helper for pickle.

<a id="PyNOA2.SelectionMethod.__reduce_ex__"></a>

#### \_\_reduce_ex_\_(protocol, /)

Helper for pickle.

<a id="PyNOA2.SelectionMethod.__repr__"></a>

#### \_\_repr_\_()

Return repr(self).

<a id="PyNOA2.SelectionMethod.__rfloordiv__"></a>

#### \_\_rfloordiv_\_(value, /)

Return value//self.

<a id="PyNOA2.SelectionMethod.__rlshift__"></a>

#### \_\_rlshift_\_(value, /)

Return value<<self.

<a id="PyNOA2.SelectionMethod.__rmod__"></a>

#### \_\_rmod_\_(value, /)

Return value%self.

<a id="PyNOA2.SelectionMethod.__rmul__"></a>

#### \_\_rmul_\_(value, /)

Return value\*self.

<a id="PyNOA2.SelectionMethod.__ror__"></a>

#### \_\_ror_\_(value, /)

Return value|self.

<a id="PyNOA2.SelectionMethod.__round__"></a>

#### \_\_round_\_()

Rounding an Integral returns itself.

Rounding with an ndigits argument also returns an integer.

<a id="PyNOA2.SelectionMethod.__rpow__"></a>

#### \_\_rpow_\_(value, mod=None, /)

Return pow(value, self, mod).

<a id="PyNOA2.SelectionMethod.__rrshift__"></a>

#### \_\_rrshift_\_(value, /)

Return value>>self.

<a id="PyNOA2.SelectionMethod.__rshift__"></a>

#### \_\_rshift_\_(value, /)

Return self>>value.

<a id="PyNOA2.SelectionMethod.__rsub__"></a>

#### \_\_rsub_\_(value, /)

Return value-self.

<a id="PyNOA2.SelectionMethod.__rtruediv__"></a>

#### \_\_rtruediv_\_(value, /)

Return value/self.

<a id="PyNOA2.SelectionMethod.__rxor__"></a>

#### \_\_rxor_\_(value, /)

Return value^self.

<a id="PyNOA2.SelectionMethod.__setattr__"></a>

#### \_\_setattr_\_(name, value, /)

Implement setattr(self, name, value).

<a id="PyNOA2.SelectionMethod.__sizeof__"></a>

#### \_\_sizeof_\_()

Returns size in memory, in bytes.

<a id="PyNOA2.SelectionMethod.__str__"></a>

#### \_\_str_\_()

Return str(self).

<a id="PyNOA2.SelectionMethod.__sub__"></a>

#### \_\_sub_\_(value, /)

Return self-value.

<a id="PyNOA2.SelectionMethod.__subclasshook__"></a>

#### \_\_subclasshook_\_()

Abstract classes can override this to customize issubclass().

This is invoked early on by abc.ABCMeta._\_subclasscheck_\_().
It should return True, False or NotImplemented.  If it returns
NotImplemented, the normal algorithm is used.  Otherwise, it
overrides the normal algorithm (and the outcome is cached).

<a id="PyNOA2.SelectionMethod.__truediv__"></a>

#### \_\_truediv_\_(value, /)

Return self/value.

<a id="PyNOA2.SelectionMethod.__trunc__"></a>

#### \_\_trunc_\_()

Truncating an Integral returns itself.

<a id="PyNOA2.SelectionMethod.__xor__"></a>

#### \_\_xor_\_(value, /)

Return self^value.

<a id="PyNOA2.SelectionMethod.as_integer_ratio"></a>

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

<a id="PyNOA2.SelectionMethod.bit_count"></a>

#### bit_count()

Number of ones in the binary representation of the absolute value of self.

Also known as the population count.

```pycon
>>> bin(13)
'0b1101'
>>> (13).bit_count()
3
```

<a id="PyNOA2.SelectionMethod.bit_length"></a>

#### bit_length()

Number of bits necessary to represent self in binary.

```pycon
>>> bin(37)
'0b100101'
>>> (37).bit_length()
6
```

<a id="PyNOA2.SelectionMethod.conjugate"></a>

#### conjugate()

Returns self, the complex conjugate of any int.

<a id="PyNOA2.SelectionMethod.denominator"></a>

#### denominator

the denominator of a rational number in lowest terms

<a id="PyNOA2.SelectionMethod.from_bytes"></a>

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

<a id="PyNOA2.SelectionMethod.imag"></a>

#### imag

the imaginary part of a complex number

<a id="PyNOA2.SelectionMethod.is_integer"></a>

#### is_integer()

Returns True. Exists for duck type compatibility with float.is_integer.

<a id="PyNOA2.SelectionMethod.name"></a>

#### name

<a id="PyNOA2.SelectionMethod.numerator"></a>

#### numerator

the numerator of a rational number in lowest terms

<a id="PyNOA2.SelectionMethod.real"></a>

#### real

the real part of a complex number

<a id="PyNOA2.SelectionMethod.to_bytes"></a>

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
