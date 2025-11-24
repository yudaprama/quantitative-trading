
> Name

FMZ教程-Python速成手册

> Author

作手君TradeMan





> Source (python)

``` python
""" 多行字符串可以用
    三个引号包裹，不过这也可以被当做
    多行注释
"""


3  # => 3

1 + 1  # => 2
8 - 1  # => 7
10 * 2  # => 20
35 / 5  # => 7

5 / 2  # => 2

2.0     # 浮点数
11.0 / 4.0  # => 2.75 精确多了

(1 + 3) * 2  # => 8

True
False

not True  # => False
not False  # => True

1 == 1  # => True
2 == 1  # => False

1 != 1  # => False
2 != 1  # => True

1 < 10  # => True
1 > 10  # => False
2 <= 2  # => True
2 >= 2  # => True

1 < 2 < 3  # => True
2 < 3 < 2  # => False

"This is a string."
'This is also a string.'

"Hello " + "world!"  # => "Hello world!"

"This is a string"[0]  # => 'T'

"%s can be %s" % ("strings", "interpolated")

"{0} can be {1}".format("strings", "formatted")
"{name} wants to eat {food}".format(name="Bob", food="lasagna")

None  # => None

"etc" is None  # => False
None is None  # => True


0 == False  # => True
"" == False  # => True



print "I'm Python. Nice to meet you!"


some_var = 5    # 一般建议使用小写字母和下划线组合来做为变量名
some_var  # => 5

some_other_var  # 抛出 NameError

"yahoo!" if 3 > 2 else 2  # => "yahoo!"

li = []
other_li = [4, 5, 6]

li.append(1)    # li 现在是 [1]
li.append(2)    # li 现在是 [1, 2]
li.append(4)    # li 现在是 [1, 2, 4]
li.append(3)    # li 现在是 [1, 2, 4, 3]
li.pop()        # => 3 li 现在是 [1, 2, 4]
li.append(3)    # li is now [1, 2, 4, 3] again.

li[0]  # => 1
li[-1]  # => 3

li[4]  # 抛出越界异常

li[1:3]  # => [2, 4]
li[2:]  # => [4, 3]
li[:3]  # => [1, 2, 4]

del li[2]  # li 现在是 [1, 2, 3]

li + other_li  # => [1, 2, 3, 4, 5, 6] - 并不会不改变这两个列表

li.extend(other_li)  # li 是 [1, 2, 3, 4, 5, 6]

1 in li  # => True

len(li)  # => 6


tup = (1, 2, 3)
tup[0]  # => 1
tup[0] = 3  # 类型错误

len(tup)  # => 3
tup + (4, 5, 6)  # => (1, 2, 3, 4, 5, 6)
tup[:2]  # => (1, 2)
2 in tup  # => True

a, b, c = (1, 2, 3)     # a 是 1，b 是 2，c 是 3
d, e, f = 4, 5, 6
e, d = d, e     # d 是 5，e 是 4


empty_dict = {}
filled_dict = {"one": 1, "two": 2, "three": 3}

filled_dict["one"]  # => 1

filled_dict.keys()  # => ["three", "two", "one"]

filled_dict.values()  # => [3, 2, 1]

"one" in filled_dict  # => True
1 in filled_dict  # => False

filled_dict["four"]  # KeyError

filled_dict.get("one")  # => 1
filled_dict.get("four")  # => None
filled_dict.get("one", 4)  # => 1
filled_dict.get("four", 4)  # => 4

filled_dict.setdefault("five", 5)  # filled_dict["five"] 的值为 5
filled_dict.setdefault("five", 6)  # filled_dict["five"] 的值仍然是 5


empty_set = set()
some_set = set([1, 2, 2, 3, 4])  # some_set 现在是 set([1, 2, 3, 4])

filled_set = {1, 2, 2, 3, 4}  # => {1 2 3 4}

filled_set.add(5)  # filled_set 现在是 {1, 2, 3, 4, 5}

other_set = {3, 4, 5, 6}
filled_set & other_set  # => {3, 4, 5}

filled_set | other_set  # => {1, 2, 3, 4, 5, 6}

{1, 2, 3, 4} - {2, 3, 5}  # => {1, 4}

2 in filled_set  # => True
10 in filled_set  # => False



some_var = 5

if some_var > 10:
    print "some_var is totally bigger than 10."
elif some_var < 10:    # 这个 elif 语句是不必须的
    print "some_var is smaller than 10."
else:           # 这个 else 也不是必须的
    print "some_var is indeed 10."


"""
用for循环遍历列表
输出:
    dog is a mammal
    cat is a mammal
    mouse is a mammal
"""
for animal in ["dog", "cat", "mouse"]:
    print "%s is a mammal" % animal

"""
`range(number)` 返回从0到给定数字的列表
输出:
    0
    1
    2
    3
"""
for i in range(4):
    print i

"""
while 循环
输出:
    0
    1
    2
    3
"""
x = 0
while x < 4:
    print x
    x += 1  #  x = x + 1 的简写


try:
    raise IndexError("This is an index error")
except IndexError as e:
    pass    # pass 就是什么都不做，不过通常这里会做一些恢复工作



def add(x, y):
    print "x is %s and y is %s" % (x, y)
    return x + y    # 通过 return 来返回值

add(5, 6)  # => 输出 "x is 5 and y is 6" 返回 11

add(y=6, x=5)   # 顺序是无所谓的

def varargs(*args):
    return args

varargs(1, 2, 3)  # => (1,2,3)


def keyword_args(**kwargs):
    return kwargs

keyword_args(big="foot", loch="ness")  # => {"big": "foot", "loch": "ness"}

def all_the_args(*args, **kwargs):
    print args
    print kwargs
"""
all_the_args(1, 2, a=3, b=4) prints:
    (1, 2)
    {"a": 3, "b": 4}
"""

args = (1, 2, 3, 4)
kwargs = {"a": 3, "b": 4}
all_the_args(*args)  # 等价于 foo(1, 2, 3, 4)
all_the_args(**kwargs)  # 等价于 foo(a=3, b=4)
all_the_args(*args, **kwargs)  # 等价于 foo(1, 2, 3, 4, a=3, b=4)

def create_adder(x):
    def adder(y):
        return x + y
    return adder

add_10 = create_adder(10)
add_10(3)  # => 13

(lambda x: x > 2)(3)  # => True

map(add_10, [1, 2, 3])  # => [11, 12, 13]
filter(lambda x: x > 5, [3, 4, 5, 6, 7])  # => [6, 7]

[add_10(i) for i in [1, 2, 3]]  # => [11, 12, 13]
[x for x in [3, 4, 5, 6, 7] if x > 5]  # => [6, 7]


class Human(object):

    species = "H. sapiens"

    def __init__(self, name):
        self.name = name

    def say(self, msg):
        return "%s: %s" % (self.name, msg)

    @classmethod
    def get_species(cls):
        return cls.species

    @staticmethod
    def grunt():
        return "*grunt*"


i = Human(name="Ian")
print i.say("hi")     # 输出 "Ian: hi"

j = Human("Joel")
print j.say("hello")  # 输出 "Joel: hello"

i.get_species()  # => "H. sapiens"

Human.species = "H. neanderthalensis"
i.get_species()  # => "H. neanderthalensis"
j.get_species()  # => "H. neanderthalensis"

Human.grunt()  # => "*grunt*"



import math
print math.sqrt(16)  # => 4

from math import ceil, floor
print ceil(3.7)   # => 4.0
print floor(3.7)  # => 3.0

from math import *

import math as m
math.sqrt(16) == m.sqrt(16)  # => True


import math
dir(math)
```

> Detail

https://www.fmz.com/strategy/395727

> Last Modified

2023-01-16 09:43:03
