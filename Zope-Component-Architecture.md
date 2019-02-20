
[A Comprehensive Guide to Zope Component Architecture](http://muthukadan.net/docs/zca.html#an-example)

zca 는 classic design pattern 에서 두 가지 패턴을 활용한다.

-> adapter, interface

```python
# 처리할 대상을 인자로 받음.
class Adapter(object):
  def __init__(self, adaptee):
    self.adaptee = adaptee
```

zca 의 다른 개념들을 이해하기 위해, 먼저 알아야할 두 가지 용어

-> provide, implement

callable object 는 interface 구현(implement) 할 수 있고, 제공(provide) 할 수도 있다.
- 구현은 class 를 사용하고, 제공은 구현 class 의 object 이다.
- python 에서는 class 도 객체로써 callable 함.

[how implements function works](https://blogs.gnome.org/jamesh/2005/09/08/python-class-advisors/)

```python
from zope.interface import Interface
from zope.interface import Attribute
class IHost(Interface):
  """A host object"""
  name = Attribute("""Name of host""")
  def goodmorning(guest):
    """Say good morning to guest"""
```
```python
 from zope.interface import implements
 class Host(object):
  implements(IHost)
  name = u''
  def goodmorning(self, guest):
    """Say good morning to guest"""
    return "Good morning, %s!" % guest
```