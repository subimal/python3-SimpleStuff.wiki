This module has a few simple functions.

``IsPrime`` tests whether a number is prime or not
*Examples*

```python
>>> from SimpleStuff import math as m
>>> m.IsPrime(5)
True
>>> m.IsPrime(21)
False
>>>
```


``gcd`` returns the greatest common divisor of a list of numbers

*Examples*

```python
>>> from SimpleStuff import math as m
>>> m.gcd(4,5)                            # ERROR: The numbers to be tested should be passed as a list
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: gcd() takes 1 positional argument but 2 were given
>>> m.gcd([4,5])                          # This is how it is to be done
1
>>> m.gcd([4,16])
4
>>> m.gcd([40,16])
8
>>>
```

``lcm`` returns the least common multiple of a list of numbers


*Examples*

```python
>>> from SimpleStuff import math as m
>>> m.lcm([2,3,6])
6
>>> m.lcm([2,3,6,11])
66
>>> m.lcm(2,3,6)                            # ERROR: The numbers to be tested should be passed as a list
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: lcm() takes 1 positional argument but 3 were given
>>>
```

