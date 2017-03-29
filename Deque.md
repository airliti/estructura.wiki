Deque or Double-Ended Queue. Related to the [[Double Linked List|Double-Linked-List]]. A variant of the normal [Queue](https://github.com/airliti/estructura/wiki/Queue). Can also be used as a Stack.

----

* [Require](#require)

* [Constructor](#constructor)

* [Operation](#operation)

* [Performance](#performance)

----

### Require

```javascript
const Deque = require('estructura/deque')
```

### Constructor

```javascript
const aDeque = new Deque()
```

Or by using the static `.from()` method. Use any `Iterable` as parameter.

```javascript
const aDeque = Deque.from(['A', 'B', 'C', 'D'])
```

### Operation

* [#.size](#size)
* [#.push](#push)
* [#.unshift](#unshift)
* [#.pop](#pop)
* [#.shift](#shift)
* [#.peek](#peek)
* [#.peekBack](#peekback)
* [#.concat](#concat)
* [#.toArray](#toarray)

#### #.size

```javascript
const aDeque = new Deque()

aDeque.size
>>> 0
```

#### #.push

`O(1)`

```javascript
const aDeque = new Deque()

aDeque.push('A')
```

#### #.unshift

`O(1)`

```javascript
const aDeque = new Deque()

aDeque.unshift('A')
```

#### #.shift

Maximum of `O(n / 2)`

<sup>The maximum of `O(n / 2)` is due to the resizing of the Array used for the Double-Ended Queue. If you have a Deque with a size of 10 by using `.push()`, if you then used the `.shift()` method 5x it will slice the Array used in half. Otherwise it will just set the first item to be shifted to `null` and return the associated value.</sup>

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.shift()
>>> A
```

#### #.pop

Maximum of `O(n / 2)`

<sup>See the #.shift method for more information about to why there is a `O(n / 2)`.</sup>

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.pop()
>>> B
```

#### #.peek

`O(1)`

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.peek()
>>> A
```

#### #.peekBack

If only 1 item is available within the Double-Ended Queue, the `.peekBack()` method will be transformed into an alias for `.peek()`.

`O(1)`

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

aDeque.peekBack()
>>> B
```

#### #.concat

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

const concatenatedDeque = aDeque.concat(['C', 'D'], ['E', 'F'])

concatednatedDeque.pop()
>>> F
```

#### #.toArray

```javascript
const aDeque = new Deque()
aDeque.push('A')
aDeque.push('B')

const toArray = aDeque.toArray()

toArray[0]
>>> A
```

### Performance

Dependent on your use case, either the Deque or the Double Linked List will be faster.