## The Algebra of Algebraic Data Types, [Part 1](http://chris-taylor.github.io/blog/2013/02/10/the-algebra-of-algebraic-data-types/)
고등학교에서 배웠던 algebra
* 숫자 (e.g. 1, 2, 3)
* 연산자 (더하기, 곱하기)
  * 연산자는 낡은 값을 가지고 새 값을 만든다.
* 변수 (숫자를 대신 함)
* 법칙 (algebra 가 따라야 하는)
  * 0 + x = x, 1 * x = x
  * 숫자와 연산의 속성 정의
=> number, operator, law

수학자들이 말하는 일반적인 algebra 는 세 개로 구성됨.
* Objects : algebra 에서 "thing"에 해당. 다루려고 하는 객체(object)들의 모임
* Operations : old things 를 new things 로 합치는 방법
* Laws : object 와 operation 의 관계

#### The algebra of Haskell types
하스켈 타입에서의 
* objects = types (e.g. Bool, Int)
* operators = 이미 존재하는 타입을 받아서, 새로운 타입을 생성. (e.g. type constructor Maybe)
  * type constructor Maybe
    * 자체가 타입은 아니고, 이걸로 타입을 만들 수 있음.
    * Maybe Bool, Maybe Int
  * Either Int Bool

##### Counting
`data Bool = False | True`

type이 갖을 수 있는 값(value)의 갯수 -> 2

하나의 값을 갖는 타입, In the computer science literature, `Unit`이라고 함.

`data Unit = Unit`

하스켈에서는 `()` 로 표현하며, unit 이라고 함.

`data () = ()`

Using this counting analogy, int 는 2^32 에 대응되며, 타입 int 가 갖을 수 있는 값의 갯수를 의미한다.
- 흔히 범위라고도 표현하지만, 갖을 수 있는 값들(1, 2, 3 .. 2^32)의 집합에서 가장 큰 수로 볼 수 있다.

##### Addition
숫자를 타입이 갖을 수 있는 값의 갯수에 대응시킬 때 3, 4, 5 에 해당하는 타입을 생각해 볼 수 있고,

7개에 해당하는 타입은 주(week)의 날(days)을 나타나는데 유용할 수 있다고 생각할 수도 있다.

더 좋은건 이미 있는 타입들로 부터 새로운 타입을 만드는 것. oeprator!

`data Add a b = AddL a | AddR b`

즉, 타입 a + b 는 tagged union 이며, a 혹은 b를 갖는다.

이것이 어떻게 더하기에 대응되는지 보기 위해, counting 을 생각해보면,

a 는 Bool, b 는 () 일 때, a 는 2, b 는 1 이다. 타입 Add Bool () 이 갖을 수 있는 값의 갯수는?

`addValues = [AddL False, AddL True, AddR ()]` -> 3

타입이론에서는 **sum type** 이라고 함. 하스켈에서는 **Either**

`data Either a b = Left a | Right b`

##### Multiplication
곱하기에 대응되는 타입

`data Mul a b = Mul a b`

타입 a x b 는 a, b 둘 다 포함하는 컨테이너.

a, b 가 둘다 Bool 일때, 가능한 값은

`mulValues = [Mul False False, Mul False True, Mul True False, Mul True True]` 4 = 2 x 2

**product type** 이라고도 하고, 하스켈에서는 pair type

`data (,) a b = (a, b)`

##### Zero

0 에 해당하는 타입

`data Void` 정의에 아무것도 없기 때문에, 값을 만들 수 없음.

#### Law in the algebra of Haskell Types

법칙은 algebra of numbers 에서 처럼, 두 object 의 equality 를 단언한다.

타입에서의 equality 는 `==` 로 비교하는 것이 아니라, 두 타입이 one-to-one correspondence 에 있다는 것을 의미한다.

a, b 두 개의 타입이 같다고 할 때, 아래와 같이 함수를 만들 수 있다.
```
from :: a -> b
to   :: b -> a
```
아래 등식을 만족한다.
```
to (from a) == a
from (to b) == b
```

예를 들어, `Bool` 과 `Add () ()` 타입이 같다고 할 때, 다음 함수로 equivalence 를 입증할 수 있다.
```
to :: Bool -> Add () ()
to False = AddL ()
to True  = AddR ()

from :: Add () () -> Bool
from (AddL _) = False
from (AddR _) = True
```
> Bool 은 두 개의 값을 갖으며, type constructor 인 Add 는 값이 하나인 타입(Unit, `()`) 두 개를 받아 possible value 가 두 개인 타입을 만든다.

두 타입간의 이런 종류의 equivalence 를 표현할 때, `===` 를 사용할 것이다.

#### Laws for sum types

두 개의 타입은 같은 수의 값을 갖는다.

`Add Void a === a`

순서와 상관 없다.

`Add a b === Add b a`

#### Laws for product types

`Mul Void a === Void`

`Mul () a === a`

`Mul a b === Mul b a`

distributive law

`Mul a (Add b c) === Add (Mul a b) (Mul a c)`

#### Function types


## The Algebra of Algebraic Data Types, [Part 2](http://chris-taylor.github.io/blog/2013/02/11/the-algebra-of-algebraic-data-types-part-ii/)

## The Algebra of Algebraic Data Types, [Part 3](http://chris-taylor.github.io/blog/2013/02/13/the-algebra-of-algebraic-data-types-part-iii/)